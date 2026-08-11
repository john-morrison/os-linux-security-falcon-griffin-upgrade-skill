# Troubleshooting

## Repository and proxy access

Start with the smallest read-only test: DNS lookup, route, and one repository metadata request. A proxy can make package access work, but `502 notresolvable` commonly means the proxy cannot resolve the repository hostname; test direct access where policy permits before persisting a proxy.

Use explicit temporary proxy options for diagnosis. Persist `proxy=http://HOST:PORT` only after proving it works and recording the original configuration. Verify `dnf repolist`, `dnf makecache`, and `dnf check`. Do not leave a source-release or migration repo enabled after a major upgrade.

## Major upgrade failures

`yum upgrade`/`dnf upgrade` does not move OL7 to OL8 or OL8 to OL9. Use supported migration tooling and resolve preupgrade inhibitors instead of forcing them. Common blockers include insufficient `/boot` space, enabled third-party repos, unsupported packages/drivers, inconsistent RPM database, and custom network/storage configuration.

After reboot, validate the booted OS rather than package availability alone: `/etc/os-release`, `uname -r`, `df -hT / /boot`, routing, SSH, cloud agent, and `dnf check`. Preserve failed-service logs before changing anything. A legacy service that fails while the underlying interface is healthy needs a focused compatibility fix, not an immediate broad rollback.

## Falcon

Use `rpm -qa | grep -i falcon`, `systemctl status falcon-sensor`, `journalctl -u falcon-sensor`, and the installed vendor diagnostic. Confirm activity, enablement, and cloud connectivity together. Reinstall or re-enroll only with an approved package and customer ID.

## GRIFFIN

Match the RPM filename to detected OS, architecture, and FIPS mode. Install with `dnf install -y /tmp/<rpm>` so package scripts run. If Griffin Doctor says a regional CA is missing, install the exact `secprod-pki-root-ca-cert-r<realm>` package it names, then restart the downloader and agent.

The downloader is a successful one-shot unit when `Result=success` and `ExecMainStatus=0`, even if `inactive (dead)`. A `NO_HOSTCLASS/fluentbit.yaml` configuration is valid. Investigate `/var/log/griffin/griffin.log`, the two systemd units, network/proxy path, and instance-principal metadata when `response 204` is absent.

`response 204` from `ociout.lumberjack` is the delivery-success signal. A control-plane/WLP warning can lag successful host delivery; retain timestamped evidence and follow the documented convergence time before escalation.
