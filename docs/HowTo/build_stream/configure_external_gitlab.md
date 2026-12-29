# Configure an External GitLab for BuildStreaM

## Overview

BuildStreaM supports two GitLab modes. You select the mode with the
`gitlab_mode` parameter in `build_stream_config.yml`.

| Mode | What BuildStreaM does | GitLab runner |
|---|---|---|
| `hosted` | Installs and manages GitLab CE on the server named by `gitlab_host`. | Omnia deploys and registers the runner. |
| `external` | Connects to a GitLab instance that you manage, through the GitLab REST API only. | Depends on `gitlab_runner_mode`. With `external` (the default), you provide a registered runner, and Omnia does not deploy or manage it. With `oim`, Omnia deploys and manages one project runner on the OIM. |

In `external` mode, BuildStreaM does not install GitLab and does not connect to
the GitLab host over SSH. BuildStreaM uses a personal access token that you
provide to create and configure a project in a group that you own. Omnia
creates the project, the CI/CD variables, the pipeline trigger, and the
pipeline files itself. You do not create the project.

### Runner placement

In `external` mode, the `gitlab_runner_mode` parameter selects where the
BuildStreaM jobs run.

| `gitlab_runner_mode` | Placement | Ownership |
|---|---|---|
| `external` (default) | A runner that you provide. | You create, secure, and remove the runner. Omnia only verifies that an eligible runner is online. |
| `oim` | The OIM. | Omnia creates one locked, protected project runner and its rootless runtime on the OIM. Omnia removes only the resources that its setup journal records. |

Use `external` when an existing runner can reach the BuildStreaM API over
verified HTTPS. Use `oim` when the jobs must run inside the OIM network. The
`oim` mode requires GitLab CE or EE 19.x.

The optional `gitlab_runner_tags` parameter restricts which runners can run the
BuildStreaM jobs. When you set it, every BuildStreaM job requires all of the
configured tags, so only a runner that carries every tag runs the jobs. This
isolates the jobs in an environment where cloud or shared runners cannot reach
the BuildStreaM API. When you omit it, the jobs have no tags, and any online
runner of the project can run them. In `hosted` mode, Omnia ignores
`gitlab_runner_tags`.

For the hosted deployment, see [BuildStreaM](index.md).

## Prerequisites

- Prepare the base domains and the OIM as described in
  [BuildStreaM](index.md#procedure), steps 1 and 2.
- A GitLab Community Edition (CE) or Enterprise Edition (EE) instance, version
  17.x or later. The OIM must reach it over HTTPS.
- A GitLab group (namespace) for the project, for example
  `infra/omnia-builds`. A personal user namespace is not accepted.
- A GitLab user that has the Owner or Maintainer role on the group and the
  right to create projects in it. Instance administrator rights are not
  required.
- A personal access token for that user with the `api` and `write_repository`
  scopes. The token can contain only letters, digits, underscores, periods, and
  hyphens, and must be 8 to 512 characters long.
- For `gitlab_runner_mode: external` (the default), a GitLab runner that is
  available to the project and whose status is online. The runner can be
  project-scoped, group-scoped, or instance-scoped. The runner must meet these
  requirements:

    - It is online and not paused.
    - When you do not set `gitlab_runner_tags`, it runs jobs that have no tags.
      When you set `gitlab_runner_tags`, it carries every configured tag. It
      can carry additional tags.
    - It runs jobs in an Alpine-based image, because the pipeline scripts run
      `apk add`.
    - It reaches the BuildStreaM API by the API hostname at `<api-hostname>:<build_stream_port>`. The API hostname is the `build_stream_host` value when it is a hostname. Otherwise, it is the OIM canonical name.
    - It trusts the certificate authority (CA) that signed the GitLab server
      certificate.

    BuildStreaM checks that at least one online runner that is available for
    the project carries every configured tag. When you do not configure tags,
    it checks only that at least one online runner is available. It does not
    check whether the runner is paused or runs jobs without tags.
- For `gitlab_runner_mode: oim`, GitLab CE or EE 19.x, and these OIM
  requirements:

    - RHEL 10.x with Podman 5, systemd user managers, and nftables.
    - Outbound access from the OIM to your GitLab and to the public registries
      that host the pinned runner, helper, and job images. Air-gapped
      acquisition of these images is not supported in this release.
    - For jobs that install packages, outbound access from the OIM runner
      network to the package repository that the pinned job image uses.
    - A default branch of the project whose protection, if it exists, allows
      only the Maintainer role to push and merge.
    - A private IPv4 range for the rootless network namespace of the runner
      account that overlaps no OIM network and contains neither the GitLab
      address nor the BuildStreaM address. The default address is
      `10.255.255.2` with the prefix length `24`. See [Deploy the runner on the OIM](#deploy-the-runner-on-the-oim).
- (Optional) A custom CA bundle on the OIM when GitLab uses a private CA. The
  file must be PEM text that contains certificates only, with a size of 1 MiB
  or less. It must be owned by root with mode `0644` or stricter. A file that
  contains a private key is rejected.

For an example that prepares a GitLab server, a group, a runner, and the CA
files, see [Prepare an External GitLab and Runner](prepare_external_gitlab.md).

## Procedure

1. Prepare the base infrastructure, if you have not done so:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --prepare-base
    ```

2. Edit the staged BuildStreaM configuration:

    ```bash title="Run on: OIM host"
    source /etc/profile.d/omnia-env.sh
    vi "$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml"
    ```

    Set the following parameters. Leave `gitlab_host` empty. When you set it in
    `external` mode, BuildStreaM ignores it and logs a warning.

    ```yaml title="File: $OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml"
    enable_build_stream: true
    build_stream_host: "<OIM_HOSTNAME_OR_ADDRESS>"
    build_stream_port: 8010
    gitlab_mode: "external"
    gitlab_external_url: "https://<GITLAB_HOST>"
    gitlab_project_namespace: "<GROUP_NAME>"
    gitlab_project_name: "omnia-catalog"
    gitlab_ca_cert_path: "/etc/pki/tls/certs/gitlab-ca.pem"
    gitlab_runner_mode: "external"
    gitlab_runner_tags:
      - "<TAG_1>"
      - "<TAG_2>"
    ```

    To deploy the runner on the OIM, set `gitlab_runner_mode` to `oim`:

    ```yaml title="File: /opt/omnia/build_stream/input/project_default/build_stream_config.yml"
    gitlab_runner_mode: "oim"
    gitlab_runner_tags:
      - "<TAG_1>"
      - "<TAG_2>"
    ```

    | Parameter | Requirement | Description |
    |---|---|---|
    | `build_stream_port` | Required | Port of the BuildStreaM API. The staged file sets `8010`. Validation fails when the key is missing and BuildStreaM is enabled. |
    | `gitlab_mode` | Required | Set to `external`. |
    | `build_stream_host` | Required | Hostname, IPv4 address, or IPv6 address (without brackets) that is assigned on the OIM. It replaces the removed `build_stream_host_ip`. |
    | `gitlab_external_url` | Required | HTTPS URL of your GitLab instance. The host is a hostname, an IPv4 address, or an IPv6 address in brackets, for example `https://[<ipv6-address>]`. An IPv6 address without brackets fails validation. A port and a path are allowed. |
    | `gitlab_project_namespace` | Required | GitLab group path in which BuildStreaM creates the project. Use letters, digits, `_`, `.`, `-`, and `/`. |
    | `gitlab_ca_cert_path` | Optional | Path to a PEM CA bundle that BuildStreaM uses for its own HTTPS calls to GitLab. When you omit it, BuildStreaM uses the system trust store. |
    | `gitlab_runner_mode` | Optional | Where the runner runs. `external` (the default for `gitlab_mode: external`) uses a runner that you provide. `oim` makes Omnia deploy and manage one project runner on the OIM, and requires GitLab CE or EE 19.x. Any other value fails validation before Omnia changes any resource. |
    | `gitlab_runner_tags` | Optional | List of up to 10 unique tags. Each tag has 1 to 64 characters, starts with a letter or a digit, and contains only letters, digits, and `.`, `_`, `:`, `+`, `/`, and `-`. Duplicates are rejected without regard to case. When you set the list, every BuildStreaM job requires all of the tags. With `oim`, the OIM runner is registered with exactly these tags and rejects untagged jobs. The default is an empty list, which keeps the jobs untagged. |
    | `gitlab_project_name` | Required | Project name. The staged file sets `omnia-catalog`. In `external` mode, validation requires a nonempty value, so keep this key in the file. |
    | `gitlab_project_visibility` | Optional | `private`, `internal`, or `public`. The default is `private`. |
    | `gitlab_default_branch` | Optional | Branch for repository and API operations. The default is `main`. |

    The CA bundle protects only the calls that BuildStreaM makes. With
    `gitlab_runner_mode: external`, configure the same CA on your runner
    yourself. With `oim`, Omnia installs it for the OIM runner.

    Use tags that are unique to your site, and that no cloud or shared runner
    carries. A runner is eligible only when it carries every configured tag.
    It can carry additional tags. If you omit `gitlab_runner_tags`, the jobs
    stay untagged. Untagged jobs do not provide isolation in an environment
    with runners that cannot reach the BuildStreaM API, and setup logs a
    warning.

3. Deploy BuildStreaM:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/build_stream/playbooks
        ansible-playbook build_stream.yml
        ```

    When prompted, enter these credentials:

    | Credential | Purpose |
    |---|---|
    | `gitlab_api_token` | The personal access token. |
    | `build_stream_auth_username` | Username that the GitLab pipelines use to register with the BuildStreaM API. |
    | `build_stream_auth_password` | Registration password. It must contain at least eight characters. |
    | `postgres_user` | PostgreSQL user for BuildStreaM. |
    | `postgres_password` | PostgreSQL password for BuildStreaM. |

    BuildStreaM does not prompt for `gitlab_root_password` or
    `gitlab_ssh_password` in `external` mode. The values are stored in an
    Ansible Vault-protected file. Do not place the token in
    `build_stream_config.yml`.

    The `validate` phase checks the configuration only. The `execute` phase
    connects to GitLab. It retries a failed connection three times, after 5, 15,
    and 45 seconds, and then checks these items:

    - The CA bundle, if you set one.
    - The GitLab version.
    - The token scopes.
    - The token user's role on the group.

    The `execute` phase then performs these actions:

    1. Creates the project, or adopts an existing project that Omnia created
       earlier.
    2. Refuses to continue when `gitlab_runner_mode` is `external` but the
       setup journal records an OIM runner that Omnia owns. No resource is
       changed. See [Clean up the external GitLab integration](#clean-up-the-external-gitlab-integration).
    3. In `oim` mode, deploys or reconciles the OIM runner. See
       [Deploy the runner on the OIM](#deploy-the-runner-on-the-oim).
    4. Checks that an online runner that is available for the project carries
       every configured tag. Without tags, it checks that an online runner is
       available. The check fails before Omnia synchronizes any pipeline file
       when no runner qualifies.
    5. Creates the `omnia-ci` project access token and the pipeline trigger.
    6. Sets the CI/CD variables.
    7. Pushes the pipeline files, the input files, and the sample catalogs. When
       you configure tags, the pipeline files carry them.

    If a step fails, BuildStreaM rolls back the resources that it created in
    that run, in reverse order. It never deletes a project that it adopted.

4. Verify the deployment as described in the next section.

### Deploy the runner on the OIM

When `gitlab_runner_mode` is `oim`, the `execute` phase deploys one
project-scoped GitLab runner on the OIM. The runner polls your GitLab over
verified HTTPS. GitLab does not need to open a connection to the OIM.

The deployment performs these actions in order:

1. Checks the private IPv4 address plan of the rootless network namespace. The
   check runs first and changes nothing. It fails when the range is not a
   private IPv4 range, overlaps a network of the OIM, or contains the address
   of your GitLab or of BuildStreaM. To move the range, set the variables
   `oim_runner_netns_address`, `oim_runner_netns_prefix`, and
   `oim_runner_netns_gateway` as extra variables on the command line.
2. Prepares the dedicated service account `omnia-gl-runner`, with no login
   shell, and the egress firewall rule for that account.
3. Pulls the pinned runner, helper, and job images. The images are pinned by
   version and digest.
4. Creates the runner record in the project, or reuses it when the setup
   journal proves that Omnia owns it. A runner with the same name that the
   journal does not record stops the setup.
5. Starts the runner as a rootless Podman Quadlet service.
6. Verifies that the runner is online within 60 seconds, that it has the
   required attributes, that the default branch protection is acceptable, and
   that a container on the runner network reaches the BuildStreaM API over
   verified HTTPS. Omnia synchronizes pipeline files only after these checks
   pass.

The runner has these properties:

- It is project-scoped, locked, and protected. It runs only pipelines on
  protected references.
- It is registered with exactly the configured tags. With a non-empty
  `gitlab_runner_tags` list, it does not accept untagged jobs.
- It runs as the service account `omnia-gl-runner` under rootless Podman. Omnia
  does not mount the root Podman socket.
- Jobs run unprivileged, with all Linux capabilities dropped, with the
  `no-new-privileges` option, and with CPU, memory, and process limits. Jobs
  have no host volumes, no devices, no cache, and no service containers.
  The runner runs one job at a time.
- Jobs use only the dedicated network `omnia_oim_runner_net`. A host firewall
  rule for the account rejects traffic to OIM-local addresses, except to the
  BuildStreaM HTTPS port and DNS.
- The runner configuration, which contains the runner authentication token, is
  in `/var/lib/omnia-gitlab-runner/config/config.toml`. The directory belongs to
  the service account. The path is not under `OMNIA_DATA_PATH`.
- Omnia does not change the CI/CD job token scope of the project. It logs a
  warning when inbound access is not limited.

The setup fails, and Omnia synchronizes no pipeline file, when any of these
conditions occurs:

- The default branch protection allows a role below Maintainer, or a specific
  user, group, or deploy key, to push or merge. Omnia does not change an
  existing protection.
- The `omnia-gl-runner` account exists on the OIM, but the setup journal does
  not record that Omnia created it. Omnia does not adopt the account.
- The `omnia-gl-runner` account has no subordinate user and group ID range in
  `/etc/subuid` and `/etc/subgid`.
- The runner does not come online within 60 seconds.
- A container on the runner network cannot reach the BuildStreaM API.

### What BuildStreaM creates in your GitLab

The `execute` phase creates or sets the following resources.

| Resource | Detail |
|---|---|
| Project | `omnia-catalog` by default, in the group that you specify. The description contains the marker `managed-by:omnia-buildstream`. The default branch is protected. |
| `omnia-ci` project access token | Scope `api`, Maintainer access level, valid for 360 days. Each run creates a new token and revokes the previous one. |
| Pipeline trigger | Description `Omnia Software Catalog Webhook`. The token is stored on the OIM in `.gitlab_trigger_token`, with mode `0600`, in the project output directory. |
| CI/CD variables | `GITLAB_API_TOKEN`, `BSM_API_URL`, `BSM_API_USERNAME`, `BSM_API_PASSWORD`, `BSM_API_CERT`, and `BSM_LOG_TAIL_LINES`. `GITLAB_API_TOKEN` and `BSM_API_PASSWORD` are masked and protected. `BSM_API_USERNAME` is protected. BuildStreaM updates existing variables and never deletes them. |
| Repository files | The pipeline files, `omnia.env`, the sample catalogs, and the Omnia input files that exist on the OIM. For the input files, see [BuildStreaM](index.md#input-contract). |
| Runner tags in the pipeline files | When `gitlab_runner_tags` is not empty, BuildStreaM adds the tags to the `default` block of each managed pipeline file that defines jobs that run on a runner: `.gitlab-ci-build.yml`, `.gitlab-ci-cadence.yml`, `.gitlab-ci-deploy.yml`, `.gitlab-ci-deploy-child-template.yml`, `.gitlab-ci-cleanup.yml`, and `.gitlab-ci-cleanup-child-template.yml`. The parent `.gitlab-ci.yml` contains only trigger jobs and does not receive tags. Before it pushes, BuildStreaM validates every file, and the setup fails when a file is not valid YAML, when a job defines its own `tags` key, or when a file lacks the tags. |
| Project runner (`oim` mode only) | One locked, protected, project-scoped runner that is registered with exactly the configured tags. BuildStreaM records its ID in the setup journal. |

In `oim` mode, BuildStreaM also creates resources on the OIM: the service
account `omnia-gl-runner`, the rootless Podman Quadlet units for the runner
network and the runner container, a host firewall rule for the account, and the
pinned container images. BuildStreaM records them in the setup journal.

!!! warning

    The project stores your Omnia input files, which include the network,
    security, storage, and PXE mapping files. The input files contain no
    secrets. The project also holds the BuildStreaM API password as a masked
    variable. Anyone with access to the project can read the input files. Keep
    `gitlab_project_visibility` at `private`, and restrict access to the project
    to the administrators of your Omnia environment.

If a project named `omnia-catalog` already exists in the group, BuildStreaM
adopts it only when its description contains the marker
`managed-by:omnia-buildstream`. Otherwise, the run fails and changes nothing in
that project.

The `omnia-ci` token expires after 360 days. To replace it before it expires,
run the `execute` phase again. BuildStreaM also logs a warning when your
personal access token expires in less than 30 days.

## Verification

1. On the OIM, check the status file:

    ```bash title="Run on: OIM host"
    source /etc/profile.d/omnia-env.sh
    cat "$OMNIA_DATA_PATH/build_stream/output/$OMNIA_PROJECT_NAME/build_stream_status.yml"
    ```

    The file contains `gitlab_mode: "external"`, and `gitlab_url` has the value
    of `gitlab_external_url`. The `gitlab_host` field is empty.

2. Review the summary that the `execute` phase prints. It reports the GitLab
   URL, the project path, the project ID, whether the project was created or
   adopted, the runner status, the CA trust source, and the setup journal path.

3. Open the project in your browser:

    ```text
    <gitlab_external_url>/<gitlab_project_namespace>/<gitlab_project_name>
    ```

4. Confirm that the project contains `catalog_rhel.json`,
   `cadence_catalog_rhel.json`, `omnia.env`, the `input/` directory, and the
   pipeline files that [BuildStreaM](index.md#verification) lists.

5. In the project, open **Settings** > **CI/CD**, and confirm the following:

    - The six CI/CD variables exist.
    - Your runner is listed and online.
    - When you configured `gitlab_runner_tags`, the runner carries every
      configured tag. In `oim` mode, the project has one online runner that is
      locked and protected.

6. When you configured `gitlab_runner_tags`, open a managed pipeline file, such
   as `.gitlab-ci-build.yml`, and confirm that its `default` block contains the
   same tags.

7. After a pipeline runs, confirm that its jobs, including the jobs of the
   generated child pipelines, ran on the expected runner, and that the jobs
   reached `BSM_API_URL` over verified HTTPS.

Do not print the personal access token, the runner authentication token, the
CI/CD variables, the runner configuration, or complete API responses when you
collect this evidence.

BuildStreaM records the ID of every resource that it creates in the setup
journal. The journal is on the OIM at the following path, with mode `0600`:

```text
$OMNIA_DATA_PATH/build_stream/output/$OMNIA_PROJECT_NAME/external_gitlab_journal.json
```

The journal never contains secret values. Do not edit or delete it. The cleanup
depends on it.

## Next steps

- [Prepare an External GitLab and Runner](prepare_external_gitlab.md) for an
  example of the GitLab-side preparation.
- [Execute Build Pipeline](execute_build_pipeline.md) to build images.
- [BuildStreaM configuration](../../Reference/Configuration/build_stream_config.md)
  for every parameter.
- [Clean up the external GitLab integration](#clean-up-the-external-gitlab-integration) when you no longer need the integration.

### Clean up the external GitLab integration

Use the cleanup to remove the Omnia integration from your GitLab. BuildStreaM
runs the GitLab cleanup that matches `gitlab_mode`. The `gitlab_mode` value must
be set explicitly. When it is missing or invalid, the cleanup fails and removes
nothing.

!!! danger

    If the setup journal shows that BuildStreaM created the project, the
    cleanup permanently deletes only that project, together with its repository
    files, the Omnia CI/CD variables, the `omnia-ci` token, the trigger, and the
    branch protection. The cleanup does not delete the group. Back up anything
    that you need from the project before you continue.

The cleanup deletes only the project that Omnia deployed inside the group. It
never deletes or changes the group, the namespace, or your runner. A project
that BuildStreaM adopted is kept, and the cleanup removes only the resources
that the journal records as created.

In `oim` mode, the same cleanup also removes the OIM runner that the journal
records. The cleanup removes the local runner service, network, firewall rule,
and account state on the OIM first, and then deletes the runner record that
Omnia created in GitLab. It keeps the project and every runner that Omnia does
not own. The cleanup keeps the setup journal until both removals finish, so you
can run the cleanup again after an interruption. Do not delete the journal by
hand first.

To change `gitlab_runner_mode` from `oim` to `external`, run the cleanup first,
confirm that the OIM runner is gone, and then run the deployment again with
`gitlab_runner_mode: "external"`. The setup refuses to continue, and changes
nothing, while the journal records an OIM runner that Omnia owns.

Run only one of the following commands. The `--tags` values are mutually
exclusive.

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run build_stream --tags cleanup_external_gitlab
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/build_stream/playbooks
    ansible-playbook build_stream.yml --tags cleanup_external_gitlab
    ```

The `cleanup` tag runs this cleanup first, and then removes BuildStreaM. For the
complete BuildStreaM cleanup, see [Clean up the OIM](../../Operations/oim_cleanup.md).
To clean up only BuildStreaM, use `cleanup_build_stream`. Run
`cleanup_external_gitlab` first, because `cleanup_build_stream` deletes the
credentials that the GitLab cleanup needs.

The cleanup behaves as follows:

| Condition | Result |
|---|---|
| The setup journal does not exist. | BuildStreaM reports that no Omnia ownership state remains and stops before it calls GitLab. |
| The journal is readable, has `schema_version` 1, and lists resources. | The cleanup removes the BuildStreaM client credentials from the credential file first. It then removes only what the journal records as created. |
| The journal records the project as created. | The cleanup permanently deletes the project. If the token cannot delete the project, the cleanup removes the Omnia resources one by one and reports the project as preserved. |
| The journal records the project as adopted. | The cleanup keeps the project. It removes the variables, files, and branch protection that the journal records as created, the `omnia-ci` tokens, and the Omnia trigger. A trigger that existed before Omnia is kept. |
| The journal exists but is unreadable, malformed, or has an unsupported version. | The cleanup deletes nothing in GitLab. A warning lists the CI/CD variables to review and remove by hand if you want them removed: `GITLAB_API_TOKEN`, `BSM_API_URL`, `BSM_API_USERNAME`, `BSM_API_PASSWORD`, `BSM_API_CERT`, `BSM_LOG_TAIL_LINES`, `BSM_CLIENT_ID`, and `BSM_CLIENT_SECRET`. |
| A GitLab call fails, or GitLab is unreachable. | BuildStreaM keeps the journal and the trigger token file. Correct the cause and run the cleanup again. |
| The remote cleanup completes. | BuildStreaM removes the journal, the lock file, and the trigger token file from the OIM. |

By default, the cleanup also clears `gitlab_api_token` and `gitlab_project_id`
in the credential file. To keep the credential file, add
`-e cleanup_credentials=false`. To make the cleanup fail when the BuildStreaM
credentials are unavailable, add `-e gitlab_cleanup_strict=true`. The cleanup
summary states whether the project was deleted or preserved.

## Troubleshooting

- **Validation reports `gitlab_mode must be 'hosted' or 'external'`:** Set
  `gitlab_mode` explicitly in `build_stream_config.yml`.
- **Validation reports that `gitlab_external_url` or `gitlab_project_namespace`
  is required or invalid:** Provide an HTTPS URL, for example
  `https://gitlab.example.com`, and a group path such as `infra/omnia-builds`.
- **Validation reports that `gitlab_external_url`, `gitlab_project_namespace`,
  or `gitlab_project_name` contains invalid characters or template syntax:**
  The message also appears when `gitlab_project_name` is missing or empty. Set
  `gitlab_project_name` to a nonempty value, for example `omnia-catalog`.
- **The CA certificate is rejected:** Confirm that the file exists, contains
  PEM certificates and no private key, is 1 MiB or smaller, is owned by root,
  and has mode `0644` or stricter.
- **GitLab is not reachable:** Verify that the OIM reaches the URL over HTTPS.
  BuildStreaM retries three times before it fails. Review the error detail
  that the failure reports.
- **The GitLab version is not supported:** Use GitLab 17.x or later. For
  `gitlab_runner_mode: oim`, use GitLab CE or EE 19.x, or select
  `gitlab_runner_mode: external`.
- **Validation reports an invalid `gitlab_runner_mode` or `gitlab_runner_tags`:**
  Use `external` or `oim` for `gitlab_runner_mode`. Provide at most 10 unique
  tags, each with 1 to 64 characters, that start with a letter or a digit and
  contain only letters, digits, and `.`, `_`, `:`, `+`, `/`, and `-`. The
  message names the position of the invalid entry. Omnia changes no GitLab or
  OIM resource when validation fails.
- **A warning reports that `gitlab_runner_tags` is empty:** The jobs are
  untagged, and any online runner of the project can run them. Configure tags
  that are unique to your site when the project can use runners that cannot
  reach the BuildStreaM API.
- **A warning reports extra scopes on `gitlab_api_token`:** Create a token with
  exactly the `api` and `write_repository` scopes.
- **The token is missing scopes:** Create the token again with the `api` and
  `write_repository` scopes, and enter it with the credentials step.
- **The token user needs the Owner or Maintainer role:** Grant the user the
  Owner or Maintainer role on the group, and confirm that the group exists and
  is visible to the user.
- **A project with the same name already exists:** The project is not managed
  by Omnia. Change `gitlab_project_name` or `gitlab_project_namespace`. You
  can also add the marker `managed-by:omnia-buildstream` to the project
  description if Omnia must adopt the project.
- **No online runner is found:** Provide a runner that is available to the
  project and whose status is online. A project, group, or instance runner is
  accepted. When you configured `gitlab_runner_tags`, confirm that one online
  runner carries every configured tag. A runner that carries only some of the
  tags does not qualify, and tags are compared exactly. The setup stops before
  it synchronizes any pipeline file.
- **The GitLab API reports a redirect, an authorization error, or a TLS error
  while Omnia checks the runners:** Verify the URL, the certificate subject
  alternative name, the CA file, and the token. Omnia does not follow redirects
  and does not treat such a response as proof that a runner exists.
- **The OIM runner is offline:** Check that the OIM reaches your GitLab over
  HTTPS and the registries for the pinned images. Check the rootless user
  service `omnia-oim-runner.service` of the `omnia-gl-runner` account.
  Do not print the runner configuration, because it contains the runner
  authentication token.
- **The address-plan check of the OIM runner fails:** Set
  `oim_runner_netns_address`, `oim_runner_netns_prefix`, and
  `oim_runner_netns_gateway` to a private IPv4 range that overlaps no OIM
  network and contains neither the GitLab address nor the BuildStreaM address.
- **The OIM runner reports that a container cannot reach the BuildStreaM API:**
  Verify the BuildStreaM service, its certificate, and the firewall rule
  `omnia_oim_runner`.
- **The setup reports a weak branch protection:** The default branch is
  protected, but its push or merge rule allows a role below Maintainer. Tighten
  the protection in GitLab. Omnia does not change an existing protection.
- **The setup reports an account or runner that Omnia does not own:** The OIM
  has an `omnia-gl-runner` account, or the project has a runner named
  `Omnia OIM Runner`, that the setup journal does not record. Omnia does not
  adopt or change it. Remove or rename it, and run the setup again.
- **The setup reports that `gitlab_runner_mode` is `external` but an OIM runner
  exists:** Run the cleanup, and then run the setup again.
- **The setup stopped in the middle:** Run the setup again. Omnia removes only
  the resources that the failed run created, and the journal keeps unrelated
  resources safe.
- **Cleanup reports that the journal is unreliable:** Review the listed CI/CD
  variables in the project and remove the Omnia variables by hand.
