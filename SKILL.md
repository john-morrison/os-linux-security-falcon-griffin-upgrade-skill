---
name: ol-linux-security-upgrade
description: Assess, upgrade, remediate, and validate Oracle Linux OCI compute hosts, including an OL7-to-OL8/OL9 major-version migration, repository and proxy troubleshooting, CrowdStrike Falcon sensor health, and OCI SIEM GRIFFIN deployment. Use when a user asks to upgrade Oracle Linux, repair yum/dnf repository access, configure a corporate HTTP/HTTPS proxy, verify or repair Falcon, install or validate GRIFFIN, or collect post-change evidence over SSH.
---

# Oracle Linux Security Upgrade

Use a checkpointed, evidence-first workflow. Treat OS upgrades, reboots, and security-agent changes as production changes: state the planned impact, obtain authorization if it was not explicitly given, and preserve remote access before proceeding.

## Inputs and scope

Collect the target host or SSH alias, SSH user and key path (never key contents), OCI region/realm if known, requested target OS, maintenance/reboot approval, and whether a proxy is permitted. Prefer `opc` with `sudo -n`; verify that before any mutation.

Create a unique workspace output directory per host and change date. Capture a read-only baseline before the change and after every reboot or remediation: OS/architecture, boot mode, root and boot free space, enabled repos, package-manager health, network/routes, cloud agent, Falcon, and GRIFFIN. Read `references/troubleshooting.md` only when a preflight check or validation fails.

## Workflow

### 1. Preflight and change gate

1. Confirm connectivity and `sudo -n true`.
2. Record OS release, architecture, kernel, FIPS/SELinux, storage, enabled repos, `yum check`/`dnf check`, OCI agent, routes, third-party packages, Falcon, and GRIFFIN.
3. Ensure OCI serial console or another recovery path is available for a major upgrade.
4. Stop if the host is unsupported, storage is inadequate, package-manager consistency is broken, a required repository is unavailable, or a reboot is not authorized.
5. Never treat `yum upgrade` / `dnf upgrade` as an OS-major-version migration. It updates packages only within the installed major release.

### 2. Repository and proxy remediation

Diagnose repository access before changing repo files. Check DNS, routing, configured proxy, and a single repository metadata request. Use an approved corporate proxy only when it demonstrably fixes the connection and does not bypass policy.

For temporary tests, pass proxy options to the command. For persisted configuration, add `proxy=http://HOST:PORT` to the appropriate YUM/DNF configuration only with authorization, retain a backup, and verify `dnf repolist`, `dnf makecache`, and `dnf check`. Remove temporary settings when they should not remain.

### 3. Oracle Linux major upgrade

Use the Oracle-supported migration mechanism for the exact source/target pairing (normally Leapp for OL7 to OL8, and the separately supported path for OL8 to OL9). Read current official/internal migration instructions before changing repositories or running preupgrade.

1. Update the source OS to its supported latest minor level and resolve package-manager errors.
2. Install/configure supported migration tooling and repositories only for the intended target. Disable stale migration repositories afterward.
3. Run preupgrade. Resolve every inhibitor deliberately; never override one blindly.
4. Preserve compatible OCI, network, storage, kernel, Falcon, and WLP dependencies. Obtain approval for any removal/replacement.
5. Run migration, reboot only when directed, reconnect, and validate `/etc/os-release`, kernel, boot entry, mounts, network, cloud agent, and package-manager health.
6. Do not claim completion until the migrated host is reachable, clean, and booted into the intended OS major version.

### 4. Falcon validation and repair

Identify the installed Falcon package and service (`falcon-sensor` is common). Validate activity and enablement, inspect recent journal output, and run the vendor-supported local diagnostic when present. Confirm cloud connectivity through the approved network path.

A local BPF initialization warning alone is not proof of failure; correlate service state, sensor logs, and cloud-connectivity status. Do not remove, reinstall, or re-enroll Falcon without explicit approval plus the organization-provided package/CID.

#### SiebelDev tenancy installation

For a requested Falcon installation in the SiebelDev tenancy, first read the current Confluence procedure: `https://confluence.oraclecorp.com/confluence/display/ISJB/SiebelDev+Tenancy+CrowdStrike+installation+steps`. Treat its RPM locations and CID as controlled, changeable inputs; do not copy the CID, PAR URL, or other sensitive values into evidence or summaries.

1. Detect `VERSION_ID` and `uname -m`; download only the page's matching Falcon RPM. Before installation, verify its RPM name, version, and architecture with `rpm -qp`. The documented Intel path uses `dnf install -y --nogpgcheck` because the signing key might not be installed; use this exception only for the exact approved RPM retrieved from the current page.
2. Check for ClamAV. The page includes a ClamAV removal command, but do not remove ClamAV unless the user explicitly authorizes that separate destructive change.
3. Install the matching package, configure the current approved CID with `falconctl -s -f --cid=<CID>`, then enable and start `falcon-sensor`. Verify the CID without printing it in evidence.
4. If a proxy is required, first prove the supplied proxy path with a temporary HTTPS `curl` request. Configure Falcon only with the user-approved proxy host and port using `falconctl -s --aph=<host> --app=<port> --apd=false`, then restart the sensor. For a private VM using a local Squid proxy, use the reachable local proxy address rather than an unresolvable corporate hostname.
5. Treat Falcon as host-side validated only when the package is installed, `falcon-sensor` is active and enabled, the CID is present, and logs show `CLOUDPROTO_ESTABLISHED` or `ConnectToCloud successful`. If the service is healthy but the logs show a proxy `403`, DNS failure, or connection failure, preserve the endpoint/proxy evidence and request the required DNS, route, or proxy-ACL remediation; do not invent an allowlist or change network policy.

### 5. GRIFFIN deployment and validation

Invoke `$deploy-griffin` for all GRIFFIN installation/remediation work; read that skill completely. Select the RPM matching detected OL major version, architecture, and FIPS state from current release notes. Do not reuse an EL7 RPM on OL8/OL9.

Let `griffin_doctor.sh` determine the required regional `secprod-pki-root-ca-cert-r<realm>` package. Do not infer the realm solely from a region name; download exactly the package Doctor requests. Run the deploy-griffin helper with a per-host output directory.

Treat GRIFFIN as host-side validated only when all are true:

- `griffin` is active and enabled.
- `griffin_config_downloader.timer` is active and enabled.
- The one-shot downloader result is `success/0` (its inactive state is normal).
- A config exists under `/etc/griffin/conf.d` (`NO_HOSTCLASS` is acceptable).
- `/var/log/griffin/griffin.log` contains a fresh Lumberjack `response 204`.

If Doctor still reports a WLP control-plane health warning after a fresh `response 204`, preserve evidence and allow the documented convergence window before escalating. Do not use a telemetry `200` or metric `404` as a substitute for the Lumberjack `204`.

### 6. Final validation and handoff

Collect final evidence and report OS version/kernel, reboot result, repository/package-manager health, OCI agent/network state, Falcon state/connectivity, GRIFFIN package and regional CA, service/timer/downloader status, config path, and latest `response 204`.

Link evidence files. Clearly separate completed host-side validation from control-plane findings that may take time to converge. Never include key contents, credentials, or full sensitive identifiers in the summary.
