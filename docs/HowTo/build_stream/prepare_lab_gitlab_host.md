# Prepare a Lab GitLab Host for BuildStreaM

## Overview

The `prepare_external_gitlab_rhel.sh` script prepares or audits a dedicated
Red Hat Enterprise Linux (RHEL) 10 host that runs GitLab 19.x for BuildStreaM
engineering and test. It installs GitLab, configures HTTPS, restricts network
access, and creates the group, automation account, and access token that
BuildStreaM needs in `external` mode.

!!! warning

    The script is internal laboratory tooling. No Omnia playbook calls it, and
    it is not a supported customer installation path. For a customer
    environment, see
    [Prepare an External GitLab and Runner](prepare_external_gitlab.md).

The script is in the Omnia source repository at
`test/build_stream/tools/prepare_external_gitlab_rhel.sh`. It supports two
actions:

| Action | Result |
|---|---|
| `install` | Checks the host, installs and configures GitLab, restricts HTTPS access, creates the group, automation account, and token, and then audits the result. |
| `check` | Audits the host, the GitLab configuration, and the group, account, and token without changing them. |

## Prerequisites

- A dedicated RHEL 10.x host. The script stops on any other operating system.
- Root access on the host.
- SELinux in enforcing mode.
- A synchronized system clock. Enable `chronyd` and wait for synchronization.
- At least four CPUs, 8 GiB of memory, and 20 GiB of free space under `/var`.
- An active `firewalld` service.
- Outbound HTTPS access from the host to `packages.gitlab.com`.
- A fully qualified domain name (FQDN) or IPv4 address for the GitLab URL.
- The network, in CIDR notation, that is allowed to reach GitLab over HTTPS.
  The OIM must be in this network.
- For `GITLAB_PREP_TLS_MODE=provided`, a server certificate, a private key, and
  the certificate authority (CA) certificate that signs the server certificate.
  See [Provide your own certificates](#provide-your-own-certificates).

## Configure the script

The script accepts no command-line arguments. Set the following environment
variables before you run it. The script validates every value before it changes
anything.

| Variable | Required | Description |
|---|---|---|
| `GITLAB_PREP_ACTION` | Yes | `install` or `check`. |
| `GITLAB_PREP_VERSION` | Yes | Pinned GitLab package version in the form `19.x.y`, for example `19.6.1`. The script refuses any other major version. |
| `GITLAB_PREP_URL` | Yes | GitLab URL in the form `https://<fqdn>[:port]`. The port defaults to 443. |
| `GITLAB_PREP_SOURCE_CIDR` | Yes | The one IPv4 or IPv6 network that can reach GitLab over HTTPS. The script refuses an unrestricted network. |
| `GITLAB_PREP_TLS_MODE` | Yes | `provided` to use your certificate files, or `lab` to generate a laboratory-only CA and server certificate. |
| `GITLAB_PREP_EDITION` | No | `ce` or `ee`. The default is `ce`. |
| `GITLAB_PREP_CERT` | In `provided` mode | Path to the server certificate in PEM format. |
| `GITLAB_PREP_KEY` | In `provided` mode | Path to the private key in PEM format. |
| `GITLAB_PREP_CA` | In `provided` mode | Path to the CA certificate that signs the server certificate. |
| `GITLAB_PREP_LAB_OVERRIDE` | No | `1` relaxes the SELinux and firewall checks. Allowed only with `GITLAB_PREP_TLS_MODE=lab`. The default is `0`. |
| `GITLAB_PREP_GROUP` | No | Top-level GitLab group for BuildStreaM. The default is `omnia`. |
| `GITLAB_PREP_AUTOMATION_USER` | No | Name of the non-administrator automation account. The default is `omnia-automation`. |
| `GITLAB_PREP_AUTOMATION_EMAIL` | No | Email address of the automation account. The default is `<user>@omnia-lab.invalid`. |
| `GITLAB_PREP_TOKEN_DAYS` | No | Lifetime of the access token in days, from 1 to 365. The default is 30. |
| `GITLAB_PREP_TOKEN_FILE` | No | File name directly under `/root` that receives a new token. The default is `/root/omnia-gitlab-api-token`. The file must not exist. |
| `GITLAB_PREP_ROTATE_TOKEN` | No | `1` issues a new token and revokes the previous one. The default is `0`. |

### Provide your own certificates

In `provided` mode, each of the certificate, key, and CA files must meet the
following conditions:

- The file is a regular file, not a symbolic link.
- Root owns the file.
- The file is under `/etc/pki/tls/certs`, `/etc/pki/tls/private`, or
  `/etc/gitlab/ssl`.
- The mode of the certificate and CA files is `0644` or stricter, and the mode
  of the key file is `0600` or stricter.

The script copies the certificate and key to `/etc/gitlab/ssl/<host>.crt` and
`/etc/gitlab/ssl/<host>.key`. The Subject Alternative Name (SAN) of the
certificate must contain the host name or IP address of
`GITLAB_PREP_URL`.

## Prepare the host

1. Log in to the GitLab host as root.

2. Copy `prepare_external_gitlab_rhel.sh` to the host and make it executable.

    ```bash title="Run on: GitLab host"
    chmod 0755 prepare_external_gitlab_rhel.sh
    ```

3. To install and configure GitLab, set the variables and run the script with
   the `install` action.

    ```bash title="Run on: GitLab host"
    GITLAB_PREP_ACTION=install \
    GITLAB_PREP_VERSION=<19.x.y> \
    GITLAB_PREP_URL=https://<gitlab-fqdn> \
    GITLAB_PREP_SOURCE_CIDR=<oim-network-cidr> \
    GITLAB_PREP_TLS_MODE=lab \
    ./prepare_external_gitlab_rhel.sh
    ```

    The script performs the following actions in order:

    1. Checks the host prerequisites. If any check fails, the script stops
       before it changes anything.
    2. Configures the GitLab package repository with GPG verification and
       installs the pinned GitLab package.
    3. Creates the laboratory CA and server certificate in `lab` mode, or
       installs your files in `provided` mode.
    4. Writes a managed block to `/etc/gitlab/gitlab.rb` and runs
       `gitlab-ctl reconfigure`. The block enables HTTPS with TLS 1.2 and
       TLS 1.3, sets the HTTP Strict Transport Security (HSTS) header, and
       disables Let's Encrypt.
    5. Removes the general `https` firewall service and port rules, and adds
       one rule that accepts the port of `GITLAB_PREP_URL` only from
       `GITLAB_PREP_SOURCE_CIDR`.
    6. Audits the result.
    7. Creates the private group, the automation account, and the access token.

    The automation account is not an administrator. It is the Owner of the
    group. The token is named `omnia-build-stream`, has exactly the `api` and
    `write_repository` scopes, and has an expiry date.

4. To audit an existing host without changing it, run the script with the
   `check` action and the same variables.

    ```bash title="Run on: GitLab host"
    GITLAB_PREP_ACTION=check \
    GITLAB_PREP_VERSION=<19.x.y> \
    GITLAB_PREP_URL=https://<gitlab-fqdn> \
    GITLAB_PREP_SOURCE_CIDR=<oim-network-cidr> \
    GITLAB_PREP_TLS_MODE=lab \
    ./prepare_external_gitlab_rhel.sh
    ```

## Verify the result

The script prints one `PASS` or `FAIL` line for each check. A `FAIL` line
includes the reason. The script stops with an error when any check fails.

The audit covers the following checks:

- RHEL 10.x, SELinux enforcing, clock synchronization, CPUs, memory, and free
  space.
- The installed GitLab package version.
- The managed settings in `/etc/gitlab/gitlab.rb`.
- The private key owned by root with mode `0600`.
- HTTPS restricted to `GITLAB_PREP_SOURCE_CIDR`.
- The GitLab health endpoint over verified TLS, and the HSTS header.
- Refusal of TLS 1.0.
- The automation account, the private group, the Owner role, and an active
  token with the `api` and `write_repository` scopes and an expiry date.

When all checks pass, the script prints the values for
`build_stream_config.yml`:

| Output value | Use |
|---|---|
| `gitlab_external_url` | Set `gitlab_external_url` to this value. |
| `gitlab_project_namespace` | Set `gitlab_project_namespace` to the group name. |
| `gitlab_ca_cert_path` | Copy the CA certificate that the script names to the OIM, owned by root with mode `0644`, and set `gitlab_ca_cert_path` to its path. |
| `gitlab_api_token` | Enter the token at the hidden `gitlab_api_token` prompt of the BuildStreaM credential step. |

After you enter the token, delete the token file from the GitLab host. The
script never prints the token value. It writes a new token only to
`GITLAB_PREP_TOKEN_FILE`, owned by root with mode `0600`.

For the next steps, see
[Configure an External GitLab for BuildStreaM](configure_external_gitlab.md).
With `gitlab_runner_mode: oim`, the OIM needs HTTPS access to this host from
`GITLAB_PREP_SOURCE_CIDR` and outbound access to the Alpine package repository.

## Rerun and rotate the token

The install steps are idempotent. You can run the `install` action again.

GitLab cannot show a token value again. When an active `omnia-build-stream`
token exists, the script keeps it and does not write a token file. To issue a
new token and revoke the previous one, set `GITLAB_PREP_ROTATE_TOKEN=1`. Delete
the earlier token file first, because the script refuses to overwrite it.

## Troubleshooting

- **The script reports that `GITLAB_PREP_VERSION` must be a pinned GitLab 19.x.y
  version:** Set a version that starts with `19.`. The script refuses other
  major versions.
- **The script reports that the token file already exists:** Import the token
  into the credential vault, delete the file, and run the script again.
- **A host prerequisite fails:** The `install` action stops before it changes
  anything. Correct the reported item and run the script again.
- **The health check over TLS fails:** Confirm that the CA file that the script
  uses signs the server certificate and that the SAN contains the host name or
  IP address of `GITLAB_PREP_URL`. The script retries the health check for
  about three minutes after an installation.
- **The script reports that firewalld must be active:** Start `firewalld`.
  Alternatively, in `lab` TLS mode only, set `GITLAB_PREP_LAB_OVERRIDE=1`. The
  override leaves HTTPS unrestricted by source.
