..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

===========================================================
Migrate Bumblebee Guacamole to Docker with Puppet/OpenVOX
===========================================================

The Bumblebee Guacamole gateway servers currently run a custom cloud image,
built with Packer and Ansible in nectar-images, which compiles guacd from
source and deploys the Guacamole web application to Tomcat 9 on Ubuntu 22.04
(Jammy), now approaching end of life. Instead of rebuilding the custom image
on a newer release, this spec proposes changing the architecture: boot the
servers from the stock NeCTAR Ubuntu 26.04 base image and run the upstream
Apache Guacamole Docker images, configuration managed like the rest of our
infrastructure, using Puppet/OpenVOX for production and rctest, and Ansible
for per-developer bumblebee-dev environments. The custom image and its build
pipeline retire after cutover.

Problem description or motivation
=================================

The current Bumblebee Guacamole deployment has several problems:

* The image is built on Ubuntu 22.04 (Jammy), which is approaching end of
  life and must be replaced.

* The build compiles guacamole-server 1.6.0 from source and performs a
  Jakarta EE migration of the upstream WAR for newer Tomcat releases. Each
  OS upgrade means revalidating build dependencies, Tomcat versions and
  FreeRDP library changes (the Ansible role already needs separate variable
  files per Ubuntu release).

* Every Guacamole or OS update requires a full Packer image rebuild, image
  promotion and stack redeployment, which is a heavier pipeline than the
  change usually warrants.

* The deployment method is unlike the rest of our infrastructure. Other
  standalone services (Keycloak, Warre, Aardvark) run upstream or kolla
  container images on Puppet-managed VMs, so Guacamole is an outlier that
  carries its own tooling.

Apache Guacamole publishes official Docker images (guacamole/guacamole and
guacamole/guacd) which, as of 1.6.0, accept any guacamole.properties setting
as an environment variable. This covers our entire current configuration
surface (OpenID Connect, MySQL JDBC, extension priority) with no source
builds and no WAR migration.

Use Cases
----------

* Operators: upgrade Guacamole by bumping an image tag in hiera rather than
  rebuilding and promoting a cloud image. OS upgrades become a base image
  swap, with configuration management reapplying the service.

* Operators: manage the Guacamole servers with the same Puppet/OpenVOX
  tooling, node classification and secrets handling (eyaml) used for other
  core services.

* Developers: bring up a bumblebee-dev environment with one fewer VM and no
  Octavia load balancer, reducing cost and setup time, while still
  exercising the same container images used in production.

* End users: no visible change. The service keeps the same public
  endpoints, OpenID Connect login flow and database.

This migration is also deliberately our first Ubuntu 26.04 service and will
act as a pilot for OpenVOX agent readiness on 26.04 and for our base Puppet
modules on that release.

Project Priority
-----------------

Required maintenance: the current image base (Ubuntu 22.04) is approaching
end of life, so the service must move to a newer release regardless. This
spec chooses the replacement architecture.

Proposed change
===============

Overview
--------

Run the upstream images guacamole/guacamole:1.6.0 and guacamole/guacd:1.6.0
(matching the currently deployed version) on VMs booted from the stock
NeCTAR Ubuntu 26.04 base image. Images are pulled through the
registry.rc.nectar.org.au pull-through cache; Docker Hub is the only
official source for these images. If we later need to customise the image,
we would self-host it in our registry.

All deployment methods share one configuration contract, the environment
variables consumed by the official image: WEBAPP_CONTEXT, GUACD_HOSTNAME,
GUACD_PORT, OPENID_AUTHORIZATION_ENDPOINT, OPENID_JWKS_ENDPOINT,
OPENID_ISSUER, OPENID_CLIENT_ID, OPENID_REDIRECT_URI,
OPENID_USERNAME_CLAIM_TYPE, OPENID_SCOPE, OPENID_ALLOWED_CLOCK_SKEW,
MYSQL_HOSTNAME, MYSQL_PORT, MYSQL_DATABASE, MYSQL_USERNAME, MYSQL_PASSWORD,
EXTENSION_PRIORITY, and MYSQL_SSL_MODE where Trove databases are used.
Production uses WEBAPP_CONTEXT=ROOT so the application serves at /, keeping
the existing Octavia health monitor path valid.

The work is phased. Phase 1 is a proof of concept in bumblebee-dev that
de-risks both Docker and Ubuntu 26.04 before any Puppet work starts.

Phase 1: bumblebee-dev proof of concept
---------------------------------------

A fresh development environment becomes a single Ubuntu 26.04 VM running
Bumblebee (Django behind nginx) plus the two Guacamole containers, deployed
by Ansible. This collapses the current two-VM development layout. The
historical split (a separate Guacamole VM behind an Octavia load balancer)
existed because native Tomcat with TLS at the load balancer did not compose
with nginx and Django on one box; with Guacamole containerised on a local
port that constraint is gone, and group_vars in bumblebee-dev already
carries an nginx /guacamole/ proxy block and matching OpenID redirect URI
from an earlier combined layout.

* Rewrite the existing (stale, unreferenced) bumblebee-dev roles/guacamole
  in place: install Docker CE, create the guacd shared drive directory
  (owned by uid/gid 1000, the container guacd user), and run the two
  containers with host networking and a restart policy. The guacd shared
  drive volume maps the same path inside and outside the container so
  existing Bumblebee drive-path connection values keep working. The web
  container uses the default /guacamole context behind the nginx path
  proxy, per the upstream reverse proxy documentation.

* Simplify the Keycloak client setup from one Guacamole client per
  availability zone to a single client with the /guacamole/ redirect URI.

* Retire the separate development Guacamole stack (VM, Octavia load
  balancer, floating IP and DNS record) and update the README deploy flow.

Phase 2: Puppet/OpenVOX for rctest and production
-------------------------------------------------

* New profile::core::guacamole in puppet-profile, modelled on
  profile::core::keycloak: include docker, docker::run resources for guacd
  and guacamole with host networking, the environment contract above
  resolved from hiera (secrets via eyaml), a firewall rule for port 8080,
  and syslog facility drop-ins on both containers so their output lands in
  host syslog and is forwarded by the base role's rsyslog client. A sites
  hash keyed by availability zone supplies the per-AZ OpenID client id and
  redirect URI that Heat currently injects.

* New thin role::core::guacamole in puppet-role (network, firewall and the
  profile). Nodes also include role::core::production, as monitoring
  instances do.

* Site wiring in puppet-site-nectar and puppet-site-rctest: nodegroup and
  hardwaregroup entries for the vds-guacamole certname pattern, a node
  definition file, and a data/nodegroups/guacamole.yaml with the OpenVOX
  agent packaging keys (apt.voxpupuli.org, openvox-agent) and service
  configuration. The rctest domain is now rctest.nectar.org.au; any stale
  test.rc.nectar.org.au references encountered will be fixed rather than
  propagated.

* k8s-infra NetworkPolicy allowlists: add the Bumblebee project's floating
  IP egress addresses (already known, since the Heat network layer is
  staged and deployed) as /32 entries to both the puppet and log
  NetworkPolicies in prod-artm and test-artm, so the agents can reach the
  OpenVOX server and logs can reach the central syslog server.

* Heat changes in bumblebee-setup: the per-server cloud-config moves from
  the parent stack into stack_guacamole_server.yaml so each server gets an
  fqdn (certname) matching the Designate record Heat already creates. The
  cloud-config becomes an OpenVOX bootstrap (voxpupuli apt source,
  openvox-agent package, puppet configuration and CA certificate), and the
  guacamole.properties write and Tomcat/guacd restart commands are deleted.
  This will be our first OpenVOX cloud-init bootstrap; existing leadnode
  examples still reference the old Puppetlabs repositories. Certificate
  signing remains manual and will be documented in the bumblebee-setup
  README.

* Rollout uses the existing per-AZ blue/green machinery: deploy the new
  style stack as the inactive colour, verify it directly and via the load
  balancer, then fail over. The old image-based stack remains available for
  immediate rollback since the database and Keycloak clients are shared
  within each AZ.

Phase 3: automatic SSL certificates for the Octavia listeners
-------------------------------------------------------------

The Guacamole load balancer listeners are TERMINATED_HTTPS with the
certificate in Barbican, referenced by the Heat stacks as a plain
``secret`` parameter in the environment files. Barbican secrets are
immutable, so every renewal today is manual: pull the DigiCert wildcard
from pass, run cert-to-barbican.sh to create a new certificate container,
paste the new href into the Heat environment file and update each stack.

Most of the automation already exists in-house and will be reused:

* acme.sh has a Designate DNS-01 solver (dns_openstack) and a Barbican
  deploy hook (deploy/openstack.sh) that stores the issued certificate as
  a PKCS12 secret. Both were written for Nectar and the same flow already
  issues the bumblebee-dev wildcard. Octavia accepts a PKCS12 secret
  directly as the listener TLS reference, so the legacy certificate
  container format used by cert-to-barbican.sh is no longer needed.

* DigiCert issuance is already automated elsewhere in our infrastructure:
  the Kubernetes cert-manager digicert ClusterIssuer uses DigiCert ONE's
  ACME endpoint with external account binding. acme.sh supports the same
  EAB mechanism, so automating renewal does not force a change of
  certificate authority (though Let's Encrypt remains an option).

The missing piece, which no current tooling provides, is repointing the
listener at the new secret. Rather than calling the Octavia API directly
(which would leave the Heat stacks drifted and a later stack update would
silently roll the certificate back), the renewal job will run::

  openstack stack update <stack> --existing --parameter secret=<new href>

so Heat itself updates the listener and the stored stack parameters stay
consistent. The job then prunes superseded Barbican secrets and the
environment files in git are updated to match (a stale git value is
harmless in the interim because ``--existing`` reuses stored parameters,
but the repositories should not hold dead hrefs).

Proposed shape: a small renewal script (acme.sh issue plus deploy hook
plus the stack updates across the per-AZ Guacamole stacks) run on a
schedule from a Puppet-managed timer, authenticated with an application
credential scoped to the Bumblebee project. The exact placement (one of
the Guacamole servers versus an operations host) is an implementation
detail to settle during this phase.

Alternatives considered for this phase:

* Terminate TLS on the backend servers (nginx in front of the containers,
  certificates via the same DNS-01 flow) and switch the listeners to TCP
  passthrough with PROXY protocol. Removes Barbican and Heat from the
  loop, but changes the load balancer topology, health monitoring and
  client IP handling for a service that is otherwise unchanged.

* Issue certificates with cert-manager in Kubernetes and sync them into
  Barbican with a small controller or CronJob. Reuses the existing
  ClusterIssuers but adds cross-project credential plumbing that the
  future Kubernetes migration would make redundant anyway.

* Keep the manual process until the service moves to Kubernetes, where
  cert-manager handles this natively. Rejected as the interim is likely
  to span multiple renewal cycles.

Phase 1 note: with the development environment combined onto a single VM
(no Octavia load balancer), dev TLS moves to nginx on the instance using
the same acme.sh DNS-01 issuance directly, with no Barbican involvement.

Phase 4: monitoring (deferred, separate spec or follow-up)
----------------------------------------------------------

Neither Nagios NRPE nor a scraping Prometheus can reach servers on the
private network behind the load balancers. External checks against the
public endpoints remain in place. A push-based approach will be explored
separately: the central Prometheus already enables the remote write
receiver, so an agent on each VM (Prometheus agent mode or Grafana Alloy)
scraping the local node_exporter and Docker metrics could remote write via
the same egress path, with alerting moving to Alertmanager rules. The same
pattern would carry to a future Kubernetes deployment. NRPE-based host
checks will be suppressed for this nodegroup in the meantime.

Phase 5: cleanup
----------------

After production cutover, retire the bumblebee-guacamole Packer vars,
playbook, Ansible vars and Vagrant machine from nectar-images, and
deprecate the old Glance images. The shared native guacamole Ansible role
stays, as the RStudio and AI-Ready images still use it with PAM
authentication.

Future direction
----------------

We expect to eventually consolidate this service to a single availability
zone running on Kubernetes. The proposed deployment contract (upstream
images plus environment variable configuration) translates directly to a
Kubernetes Deployment, so this migration is a step toward that goal and
avoids investing further in image-build tooling.

Alternatives
------------

* Rebuild the custom image on Ubuntu 26.04, keeping the native install.
  This keeps the source build, the Jakarta WAR migration and the per
  release variable maintenance, and requires new role variables for each
  Ubuntu release (Tomcat and FreeRDP package changes). It preserves the
  outlier build pipeline that this spec aims to retire.

* Build a custom image that contains the Docker containers (a new
  guacamole-docker Ansible role in nectar-images). This was the original
  plan, but it retains the Packer build and image promotion pipeline for
  little benefit once configuration management can deploy the containers
  onto a stock base image.

* Deploy on Kubernetes now. This is the expected end state, but it is a
  larger change involving load balancer, network and DNS rework across all
  availability zones, and is better done as its own piece of work once the
  service is consolidated to a single AZ.

Security impact
---------------

* The Guacamole servers' floating IP egress addresses are added to the
  k8s-infra NetworkPolicy allowlists for the OpenVOX and log services, as
  /32 entries consistent with existing single-instance entries.

* Boot-time dependencies move from a baked image to network services: the
  OpenVOX server, apt.voxpupuli.org and the container registry must be
  reachable at boot via the management router SNAT.

* guacd binds port 4822 with host networking; the default-deny host
  firewall keeps it unreachable from outside, with only port 8080 opened
  for the load balancer.

* The container guacd runs as uid 1000, which maps to the default user on
  the host; the shared drive directory is owned accordingly.

* Automatic certificate signing is out of scope; signing remains manual. A
  policy-based autosign for the Bumblebee domain could follow with its own
  security review.

* The certificate renewal job (Phase 3) holds an application credential
  scoped to the Bumblebee project (Designate zone access, Barbican and
  Heat stack update) plus an ACME account key, and DigiCert EAB
  credentials if that CA is chosen. These are stored via the usual
  secrets handling (eyaml or pass) and the credential is restricted to
  the minimum required roles.

Notification impact
-------------------

Core services operators should be informed of the per-AZ failovers during
production rollout. Active VDI sessions on the old colour are disrupted at
failover, so cutovers will be scheduled in quiet hours per existing
practice. No end user facing functional change.

Deployer impact
---------------

* Guacamole configuration moves from Heat stack parameters (written into
  guacamole.properties by cloud-init) to hiera in the site repositories,
  with secrets in eyaml. The OpenID client ids and redirect URIs currently
  supplied as stack parameters must be copied into hiera from the live
  stacks or Keycloak.

* New Guacamole servers require a manual certificate sign on the OpenVOX CA
  after stack create or scale-out; the agent retries until signed.

* bumblebee-dev environments change to a single VM flow; the README will be
  updated.

* Verification of central log delivery is an explicit rollout step: test
  messages and container log lines must be confirmed on the central syslog
  server in rctest and per production AZ, since the forwarding path (SNAT
  egress plus NetworkPolicy) is new.

* Once Phase 3 lands, the manual certificate workflow (pass,
  cert-to-barbican.sh, Heat environment file edit, stack update per AZ)
  is replaced by a scheduled renewal job. Operators keep the Heat
  environment files in git aligned with the current Barbican href, and
  the bumblebee-setup README is updated to describe the automated flow
  and the manual fallback.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  andy.botting@ardc.edu.au

Work Items
----------

#. Phase 1: rewrite bumblebee-dev roles/guacamole for Docker on a combined
   Ubuntu 26.04 VM, simplify the Keycloak client setup, retire the separate
   development Guacamole stack, and verify a fresh environment end to end
   (containers, nginx proxy, OIDC login, desktop session, shared drive,
   reboot). Record Ubuntu 26.04 issues found.

#. Phase 2a: profile::core::guacamole, role::core::guacamole, and site
   wiring in puppet-site-rctest and puppet-site-nectar.

#. Phase 2b: k8s-infra NetworkPolicy entries (puppet and log, test and
   prod) for the known egress addresses.

#. Phase 2c: bumblebee-setup Heat changes (per-server OpenVOX cloud-config,
   stock 26.04 image, removal of Guacamole configuration parameters) and
   README updates for certificate signing.

#. Phase 2d: rctest deployment and verification, including end to end log
   delivery confirmation.

#. Phase 2e: production rollout per AZ via blue/green failover.

#. Phase 3: automate certificate renewal for the Octavia listeners:
   extend the acme.sh Barbican deploy flow with per-stack
   ``openstack stack update --existing`` repointing, choose the CA
   (DigiCert ACME with EAB, or Let's Encrypt), decide where the renewal
   timer runs, and update cert-to-barbican.sh usage and the
   bumblebee-setup README accordingly.

#. Phase 4: explore push-based monitoring (separate follow-up).

#. Phase 5: retire the bumblebee-guacamole image build from nectar-images
   and deprecate the old Glance images.

Dependencies
============

* OpenVOX agent packages for Ubuntu 26.04 on apt.voxpupuli.org, and Docker
  CE packages for 26.04 (checked early; this service is the 26.04 pilot).

* The NeCTAR Ubuntu 26.04 base image (already built in nectar-images).

* Harbor pull-through cache project path for Docker Hub, to set image
  references.

Documentation Impact
====================

bumblebee-setup and bumblebee-dev READMEs are updated as part of the work
(deploy flow, certificate signing). Internal operational documentation for
the Guacamole service should note the new deployment method. No end user
documentation changes.

Change Management
=================

Production cutover is per availability zone using the existing blue/green
failover process, scheduled in quiet hours, with the old image-based stack
retained for immediate rollback until the new deployment is proven.

References
==========

#. https://guacamole.apache.org/doc/1.6.0/gug/guacamole-docker.html

#. https://guacamole.apache.org/doc/1.6.0/gug/openid-auth.html

#. https://guacamole.apache.org/doc/1.6.0/gug/reverse-proxy.html

#. https://hub.docker.com/r/guacamole/guacamole

#. https://voxpupuli.org/openvox/

#. https://docs.openstack.org/octavia/latest/user/guides/basic-cookbook.html

#. https://github.com/acmesh-official/acme.sh (dns_openstack solver and
   the OpenStack Barbican deploy hook)
