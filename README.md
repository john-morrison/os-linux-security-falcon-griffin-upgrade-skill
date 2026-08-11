# Oracle Linux Falcon and GRIFFIN Upgrade Skill

Codex skill for safely assessing, remediating, and validating Oracle Linux OCI compute hosts. It covers Oracle Linux major-upgrade guardrails, repository and proxy diagnosis, CrowdStrike Falcon deployment, and OCI SIEM GRIFFIN deployment.

## Contents

- `SKILL.md` — the operational instructions Codex follows.
- `references/troubleshooting.md` — targeted diagnosis guidance for repository, proxy, Falcon, and GRIFFIN failures.
- `agents/openai.yaml` — UI metadata for the skill.

## Install

Clone this repository into Codex's skills directory so the folder name matches the skill name:

```bash
git clone https://github.com/john-morrison/os-linux-security-falcon-griffin-upgrade-skill.git \
  ~/.codex/skills/ol-linux-security-upgrade
```

Restart or refresh Codex after installation so it discovers the skill.

## Use

Invoke the skill for an Oracle Linux OCI host:

```text
Use $ol-linux-security-upgrade to assess <host> and install or validate Falcon and GRIFFIN.
```

Provide the target hostname or SSH alias, SSH user, private-key path, target OS if an upgrade is requested, and explicit authorization for any package installation, reboot, agent enrollment, proxy persistence, or removal of existing software.

## Operating model

The skill uses a checkpointed, evidence-first process:

1. Confirm SSH connectivity and passwordless `sudo`.
2. Record OS, architecture, FIPS mode, storage, networking, repositories, package-manager health, cloud agent, and current Falcon/GRIFFIN state.
3. Stop before a material change if the host is unsupported, storage is insufficient, package management is unhealthy, required repositories are unavailable, or a required reboot has not been authorized.
4. Install only packages that match the detected Oracle Linux major version, architecture, and FIPS mode.
5. Verify agent health from service state and actual delivery/connectivity signals, not service state alone.

The skill does not treat `yum upgrade` or `dnf upgrade` as an Oracle Linux major-version migration. Use the supported migration path for the precise source and target release.

## Falcon

For the SiebelDev tenancy, the skill reads the current internal Confluence procedure before selecting a Falcon package or CID:

`https://confluence.oraclecorp.com/confluence/display/ISJB/SiebelDev+Tenancy+CrowdStrike+installation+steps`

Key safeguards:

- Detect the host OS version and architecture before choosing the RPM.
- Verify the downloaded RPM metadata before installation.
- Use the documented `--nogpgcheck` exception only for the exact approved internal RPM.
- Treat the CID and Object Storage PAR URLs as controlled inputs; do not store them in evidence or summaries.
- Do not remove ClamAV merely because the Confluence procedure includes a removal command. Removal requires explicit authorization.
- When a proxy is needed, test the requested proxy with an HTTPS request before persisting it in Falcon.
- For private VMs, prefer a reachable local Squid proxy over an unresolvable corporate hostname.

Falcon is host-side validated only when:

- `falcon-sensor` is installed, active, and enabled.
- The approved CID is present.
- The sensor is not in reduced-functionality mode unless that state is expected.
- The logs show `CLOUDPROTO_ESTABLISHED` or `ConnectToCloud successful`.

Proxy `403` responses, DNS failures, and connection failures are network or policy findings. Preserve the evidence and request the DNS, route, or proxy-ACL change; do not guess an allowlist or alter network policy without authorization.

## GRIFFIN

The skill delegates GRIFFIN deployment work to the companion `deploy-griffin` skill. The deployment selects the release-notes-approved RPM, then uses `griffin_doctor.sh` to identify the exact regional `secprod-pki-root-ca-cert-r<realm>` package. Do not infer the regional PKI package from a region name.

GRIFFIN is host-side validated only when all of the following are true:

- `griffin` is active and enabled.
- `griffin_config_downloader.timer` is active and enabled.
- The one-shot downloader result is `success` with exit status `0`.
- A configuration exists under `/etc/griffin/conf.d`; `NO_HOSTCLASS` is valid.
- `/var/log/griffin/griffin.log` contains a fresh Lumberjack `response 204`.

A WLP control-plane warning can lag successful host-side delivery. Record the evidence and allow the documented convergence period before escalating.

## Evidence and security

Use one output directory per host and change date. Capture package versions, service/timer state, downloader status, configuration path, and delivery/connectivity evidence. Never place private-key contents, CIDs, signed URLs, credentials, or full sensitive identifiers in the repository, evidence, or handoff summary.

## Validation

Validate the skill before publishing:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

The validator requires the `PyYAML` Python package.
