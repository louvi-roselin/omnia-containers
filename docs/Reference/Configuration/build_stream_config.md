# build_stream_config.yml

The consolidated BuildStreaM configuration controls the BuildStreaM Manager
(BSM) API and the GitLab integration. The GitLab integration is either a
GitLab that Omnia deploys (`hosted`) or a GitLab that you manage (`external`).
The file replaces the former separate BuildStreaM and GitLab configuration
files.

## Location

```text
$OMNIA_DATA_PATH/build_stream/input/project_default/build_stream_config.yml
```

The current entry playbook fixes the project directory to `project_default`.

## Configuration parameters

| Parameter | Type | Requirement | Default |
|---|---|---|---|
| `enable_build_stream` | boolean | Required | None |
| `build_stream_host` | string: hostname, IPv4 address, or IPv6 address | Required when enabled | Empty |
| `build_stream_port` | integer | Required when enabled | `8010` |
| `gitlab_mode` | string: `hosted` or `external` | Required when BuildStreaM is enabled | — |
| `gitlab_host` | string: hostname or IPv4 address | Required when `gitlab_mode` is `hosted`. BuildStreaM ignores it, with a warning, when the mode is `external`. | Empty |
| `gitlab_external_url` | string (HTTPS URL) | Required when `gitlab_mode` is `external` | Empty |
| `gitlab_project_namespace` | string (GitLab group path) | Required when `gitlab_mode` is `external` | Empty |
| `gitlab_ca_cert_path` | string (file path) | Optional, `external` mode only | Empty |
| `gitlab_project_name` | string | Optional | `omnia-catalog` |
| `gitlab_project_visibility` | string | Optional: `private`, `internal`, or `public` | `private` |
| `gitlab_default_branch` | string | Optional | `main` |
| `gitlab_https_port` | integer | Optional | `443` |
| `gitlab_host_key_fingerprint` | string (`SHA256:` and 43 base64 characters) | Optional, `hosted` mode only | Empty |
| `gitlab_min_storage_gb` | integer | Optional | `20` |
| `gitlab_min_memory_gb` | integer | Optional | `4` |
| `gitlab_min_cpu_cores` | integer | Optional | `2` |
| `gitlab_puma_workers` | integer | Optional | `2` |
| `gitlab_sidekiq_concurrency` | integer | Optional | `10` |
| `cadence.enabled` | boolean | Optional | `false` |
| `cadence.interval_seconds` | integer | Optional; minimum `86400` (1 day) | `604800` (7 days) |
| `cadence.gitlab_repo_path` | string | Required and nonempty when cadence is enabled | Empty |
| `cadence.playbook_name` | string | Optional; retain the allow-listed `repo_sync.yml` value | `repo_sync.yml` |
| `cadence.sync_timeout_seconds` | integer | Optional; minimum `60` | `3600` |
| `cadence.sync_poll_interval_seconds` | integer | Optional; `1` through `300` | `10` |
| `log_tail_lines_default` | integer | Optional; `1` through `log_tail_lines_max` | `50` |
| `log_tail_lines_max` | integer | Optional; `1` through `10000` | `10000` |
| `max_log_response_bytes` | integer | Optional; `1024` through `52428800` (50 MiB) | `10485760` (10 MiB) |
| `log_query_rate_limit` | integer | Optional; minimum `1` | `60` |
| `log_query_max_concurrent` | integer | Optional; minimum `1` | `5` |
| `log_ci_preview_lines` | integer | Optional; `1` through `log_tail_lines_max` | `50` |
| `redaction.additional_secret_key_names` | list of strings | Optional; up to 50 names | Empty list |
| `redaction.additional_secret_patterns` | list of objects | Optional; up to 50 entries | Empty list |

Ports must be from 1 through 65535. Resource minimums and worker counts must be
positive integers. Unknown fields are rejected.

`PIPELINE_TYPE` is a GitLab pipeline variable, not a field in this YAML file.
The supported values are `build`, `deploy`, `cadence`, and `cleanup`.

BuildStreaM uses the same image-group identifier across all pipeline stages.
The identifier combines the catalog identifier and version in the format
`<catalog.identifier>-v<catalog.version>`.

The cadence settings control the periodic watcher operation. They do not
belong in either catalog JSON file. `gitlab_repo_path` must identify a writable
local clone of the managed GitLab project on the OIM. The watcher reads this
configuration when `playbook-watcher.service` starts.

### GitLab mode settings

`gitlab_mode` selects how BuildStreaM uses GitLab. Existing deployments must
add `gitlab_mode: "hosted"` to this file. Without it, validation fails with the
message `gitlab_mode must be 'hosted' or 'external'.`

| Parameter | Description |
|---|---|
| `gitlab_mode` | `hosted`: Omnia installs GitLab CE and a runner on `gitlab_host`. `external`: Omnia connects to your GitLab through its REST API and does not install GitLab or a runner. |
| `gitlab_host` | Hostname or IPv4 address of the server on which Omnia installs GitLab. Required for `hosted`. The OIM must be able to reach it. Omnia refuses an IPv6 address in `hosted` mode. For more information, see [Host address settings](#host-address-settings). |
| `gitlab_external_url` | HTTPS URL of your GitLab instance, for example `https://gitlab.example.com`. The host part is a hostname, an IPv4 address, or an IPv6 address in brackets, for example `https://[<ipv6-address>]`. The URL can include a port and a path. The instance must run GitLab 17.x or later. |
| `gitlab_project_namespace` | GitLab group path in which BuildStreaM creates the project, for example `infra/omnia-builds`. The group must exist. The token user needs the Owner or Maintainer role on it and the right to create projects in it. |
| `gitlab_host_key_fingerprint` | `hosted` mode only. SHA-256 fingerprint of the SSH host key of the GitLab host. When you set it, Omnia refuses a host whose key does not match, and it also compares the value with a key for the host that is already in `known_hosts`. When you leave it empty, Omnia trusts the key on first contact and prints the fingerprint as a warning. |
| `gitlab_ca_cert_path` | Path to a PEM bundle of CA certificates that BuildStreaM uses for its own HTTPS calls to your GitLab. The file must exist, contain certificates and no private key, be 1 MiB or smaller, and be owned by root with mode `0644` or stricter. When you omit it, BuildStreaM uses the system trust store. Configure the same CA on your runner yourself. |

In `hosted` mode, BuildStreaM ignores `gitlab_external_url` and
`gitlab_project_namespace` and logs a warning. In `external` mode, the personal
access token is not a parameter of this file. You store it as
`gitlab_api_token` in the encrypted credential file. For the procedure, see
[Configure an External GitLab for BuildStreaM](../../HowTo/build_stream/configure_external_gitlab.md).

### Host address settings

`build_stream_host` and `gitlab_host` follow one rule for the form of the value.
The JSON schema, the playbook checks, and the scheduling service apply the rule
and return the same message. Write an IPv6 address without brackets and without a
zone index (a value that contains `%`, such as `fd00::1%eth0`, is invalid).

| Form | `build_stream_host` | `gitlab_host` in `hosted` mode | Example |
|---|---|---|---|
| Hostname (RFC 1123) | Accepted | Accepted | `<hostname>` |
| IPv4 address | Accepted | Accepted | `<ipv4-address>` |
| IPv6 address | Accepted | Refused | `<ipv6-address>` |

BuildStreaM rejects a value that is bracketed, link-local, loopback, an
IPv4-mapped address, or a hostname that contains an underscore. It also rejects a
value that contains template syntax.

#### build_stream_host

`build_stream_host` replaces `build_stream_host_ip`, which is removed and no
longer read. A file that still sets `build_stream_host_ip` fails validation before
any change. The message names both fields and the value to move. Move the value to
`build_stream_host`, remove `build_stream_host_ip`, and run BuildStreaM again.

Every address that `build_stream_host` names must be assigned to an interface of
the OIM. For a hostname, each address that it resolves to on the OIM must be an
OIM address. An address can be outside the admin network, for example a public
address. Validation fails before any change when the value does not resolve,
names an address that is not on the OIM, or is not an accepted form.

The value controls the following behavior:

- **Listener:** The API listens on every address that `build_stream_host` names.
  When `SYSTEM_ADMIN_NIC_IPV6` is set in `omnia.env`, the API also listens on the
  OIM IPv6 address. The API does not listen on any other address. If the API
  cannot listen on a bound address, deployment fails and names the address and
  port.
- **Certificate:** A new API certificate names the OIM canonical name,
  `localhost`, `127.0.0.1`, the OIM admin IPv4 address, the OIM admin IPv6 address
  when you set it, the `build_stream_host` hostname when the value is a hostname,
  and every address that the API listens on.
- **API hostname:** Pipelines and `bsm_api_url` use the API hostname. The API
  hostname is the `build_stream_host` value when it is a hostname. Otherwise, it is
  the OIM canonical name from `SYSTEM_OIM_HOSTNAME`, which Omnia derives from `SYSTEM_HOSTNAME` and `SYSTEM_DOMAIN_NAME` in `omnia.env`. An address in
  `build_stream_host` selects what the API listens on and what the certificate
  names. It is never used in a URL.

The API hostname must resolve on the OIM to at least one address that the API
listens on. If you set an address in `build_stream_host` and
`SYSTEM_OIM_HOSTNAME` is not set, the run stops before any change and names
`SYSTEM_OIM_HOSTNAME`.

If an installed API certificate does not name every required identity, BuildStreaM
does not replace it. The run stops before any change. To replace the certificate,
remove `bs_cert.pem` and `bs_key.pem` from `$OMNIA_DATA_PATH/build_stream/ssl/` on
the OIM and run BuildStreaM again. For more information, see
[BuildStreaM Issues](../../Troubleshooting/build_stream/build_stream.md#installed-api-certificate-stops-the-run).

#### gitlab_host

In `hosted` mode, use a hostname or an IPv4 address. Omnia refuses an IPv6
address before any change. GitLab Omnibus writes the bracketed host of its
`external_url` into `gitlab.yml` without quotes. The YAML parser reads that value
as a list, and `gitlab-ctl reconfigure` fails. Omnia cannot correct this
behavior. To serve GitLab over IPv6, set `gitlab_host` to a hostname that has an
AAAA record for the GitLab host.

When the GitLab host has a usable IPv6 address (not loopback or link-local),
Omnia configures the nginx service of GitLab to listen on `[::]` and gives the
GitLab runner network an IPv6 subnet. Omnia recreates the runner network once when
its IPv6 setting changes. A literal `gitlab_host` that is not assigned on the
GitLab host fails before any change.

BuildStreaM compares the resolved addresses of `build_stream_host` and
`gitlab_host`, not the text of the values. If the two values resolve to a common
address, BuildStreaM reports a warning that GitLab and BuildStreaM should run on
separate hosts for production.

#### gitlab_external_url

In `external` mode, the host part of `gitlab_external_url` is a hostname, an IPv4
address, or an IPv6 address in brackets. BuildStreaM rejects an IPv6 address
without brackets and reports `IPv6 literals must be bracketed`. If you use a
bracketed IPv6 address, the GitLab certificate must name that address.

### Pipeline log observability settings

The `log_*` and `max_log_response_bytes` parameters control how BuildStreaM
returns the execution logs of pipeline stages that run an Ansible playbook.
You retrieve these logs through the BSM API request
`GET /api/v1/jobs/{job_id}/logs?stage=<stage>&tail_lines=<n>`. Stages that do
not run a playbook, such as `parse-catalog`, have no execution log. BuildStreaM
redacts secrets when it writes a log and again when it serves the log. For the
procedure, see
[View Stage Execution Logs](../../HowTo/build_stream/execute_build_pipeline.md#view-stage-execution-logs).

All of these parameters are optional. Omit a parameter to keep its default.

| Parameter | Description |
|---|---|
| `log_tail_lines_default` | Number of lines returned for a stage log when the API request omits `tail_lines`. |
| `log_tail_lines_max` | Largest `tail_lines` value that the API accepts. A request for more lines returns an error. |
| `max_log_response_bytes` | Maximum number of log bytes returned for one stage, for a tail request or for `full=true`. When the log is larger, BuildStreaM drops the oldest content first and flags the response as `truncated`. |
| `log_query_rate_limit` | Number of log query requests allowed for each API client each minute. Requests above the limit receive HTTP `429`. |
| `log_query_max_concurrent` | Number of log query requests served at the same time across all clients. Requests above the limit receive HTTP `503` with a `Retry-After` header. |
| `log_ci_preview_lines` | Number of execution-log lines that the GitLab CI job console previews when a playbook stage finishes or fails. Omnia pushes this value to the GitLab project as the CI/CD variable `BSM_LOG_TAIL_LINES` each time you run the `build_stream` playbook. |

The `omnia_build_stream` container reads these values when it starts. After you
change them, re-run the `build_stream` playbook or restart the container.

### Redaction settings

The `redaction` section adds your own secret key names and secret patterns to
the redaction of execution logs. The section is optional. BuildStreaM always
applies its built-in rules, which cover GitLab tokens, JSON Web Tokens (JWTs),
`Bearer` values, passwords in URLs, the values of the standard secret key names,
and IP and email addresses. Your entries add to the built-in rules. They cannot
remove or weaken them.

| Parameter | Description |
|---|---|
| `redaction.additional_secret_key_names` | Up to 50 names. BuildStreaM redacts the value in lines of the form `name = value` and `name: value`, and ignores case. A name starts with a letter and has at most 40 letters, digits, underscores, periods, or hyphens. BuildStreaM ignores duplicate names. |
| `redaction.additional_secret_patterns` | Up to 50 entries. Each entry has an `id`, a `pattern`, and an optional `description`. BuildStreaM replaces each match with `***REDACTED***`. |

For each pattern entry, follow these rules:

- The `id` uses lowercase letters, digits, and hyphens. It starts with a letter
  and has 2 to 41 characters. It must not reuse the `id` of a built-in or
  baseline rule, and it must be unique.
- The `pattern` has at most 256 characters and must compile as a regular
  expression.
- The `pattern` must not use an unbounded quantifier (`*`, `+`, or `{n,}`) or a
  group reference.
- The `pattern` must not use a quantified group that contains a quantifier or
  an alternation. Write `[ab]{1,9}` instead of `(?:a|b){1,9}`.
- The `pattern` must not allow more than 4,096 match paths. The count is the
  product of the quantifier ranges. For example, `\d{1,100}\d{1,100}` allows
  10,000.
- The `pattern` must not match an empty string or the text `***REDACTED***`.
- The `description` has at most 200 characters.

Configuration validation rejects an unsafe entry and names its `id`. If an
invalid entry reaches a running service, the service skips it and the built-in
rules still apply. After you change the section, restart
`omnia_build_stream.service` and `playbook-watcher.service`.

## Usage example

The following example uses a GitLab that Omnia deploys.

```yaml title="File: /opt/omnia/build_stream/input/project_default/build_stream_config.yml"
enable_build_stream: true
build_stream_host: "<oim-hostname-or-address>"
build_stream_port: 8010
gitlab_mode: "hosted"
gitlab_host: "<gitlab-hostname-or-ipv4-address>"
gitlab_project_name: "omnia-catalog"
gitlab_project_visibility: "private"
gitlab_default_branch: "main"
gitlab_https_port: 443
gitlab_min_storage_gb: 20
gitlab_min_memory_gb: 4
gitlab_min_cpu_cores: 2
gitlab_puma_workers: 2
gitlab_sidekiq_concurrency: 10

cadence:
  enabled: false
  interval_seconds: 604800
  gitlab_repo_path: ""
  playbook_name: "repo_sync.yml"
  sync_timeout_seconds: 3600
  sync_poll_interval_seconds: 10

log_tail_lines_default: 50
log_tail_lines_max: 10000
max_log_response_bytes: 10485760
log_query_rate_limit: 60
log_query_max_concurrent: 5
log_ci_preview_lines: 50

redaction:
  additional_secret_key_names: []
  additional_secret_patterns: []
```

The following example uses a GitLab that you manage. It sets only the
parameters that `external` mode needs, and it adds one redaction entry.

```yaml title="File: /opt/omnia/build_stream/input/project_default/build_stream_config.yml"
enable_build_stream: true
build_stream_host: "<oim-hostname-or-address>"
build_stream_port: 8010
gitlab_mode: "external"
gitlab_external_url: "https://gitlab.example.com"
gitlab_project_namespace: "infra/omnia-builds"
gitlab_ca_cert_path: "/etc/pki/tls/certs/gitlab-ca.pem"

redaction:
  additional_secret_key_names: ["vault_pass"]
  additional_secret_patterns:
    - id: acme-token
      description: ACME API token
      pattern: "acme-[A-Za-z0-9]{16}"
```

## Related configuration

- [Main environment](omnia_env.md)
- [BuildStreaM contract](../domain_contracts/build_stream_contract.md)
- [BuildStreaM](../../HowTo/build_stream/index.md)
- [Configure an External GitLab for BuildStreaM](../../HowTo/build_stream/configure_external_gitlab.md)
- [Automate Build and Deployment with Cadence](../../HowTo/build_stream/execute_cadence_pipeline.md)
