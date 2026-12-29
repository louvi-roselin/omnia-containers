# BuildStreaM Issues

Issues related to BuildStreaM pipeline execution, GitLab integration, catalog validation, and image deployment.

## Health Check Stage Failing

???+ note "Symptom"

    Health Check stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - GitLab target IP and host IP of the BuildStreaM API server are not reachable from each other
    - BuildStreaM containers are not running properly

??? note "Resolution"

    1. Ensure the GitLab target IP and BuildStreaM API server are in the same subnet.

    2. Verify that the `omnia_build_stream` container and the `omnia_postgres` and `playbook-watcher` services are running on the OIM node:

        ```bash title="Run on: OIM host"
        systemctl status omnia_build_stream.service
        systemctl status omnia_postgres.service
        systemctl status playbook-watcher.service
        ```

    3. If there are failures in any of the containers, capture and verify the logs from journalctl:

        ```bash title="Run on: OIM host"
        journalctl -u omnia_build_stream --no-pager
        journalctl -u omnia_postgres --no-pager
        ```

## API Registration Stage Failing

???+ note "Symptom"

    API-Registration stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Maximum client limit reached for BuildStreaM API server registration
    - Other API registration errors

!!! note

    Currently, only one client can be registered with the BuildStreaM API server.

??? note "Resolution"

    1. If you encounter the `max_clients_limit_reached` error:
        - Either run the pipeline from the already registered client
        - Or run the GitLab cleanup for your mode, `cleanup_hosted_gitlab` or `cleanup_external_gitlab`, and reconfigure GitLab using the playbook

    2. For other non-successful API responses, check the authentication log
       on the OIM at
       `<OMNIA_DATA_PATH>/log/build_stream/events.log`.

       `OMNIA_DATA_PATH` is configurable and defaults to `/opt/omnia`. With
       the default value, the log is located at
       `/opt/omnia/log/build_stream/events.log`.

## Token Generation Stage Failing

???+ note "Symptom"

    Token-Generation stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Token generation failed due to authentication issues
    - Token generation failed due to network issues

??? note "Resolution"

    On the OIM, check the authentication log at
    `<OMNIA_DATA_PATH>/log/build_stream/events.log`.

## Parse Catalog Stage Failing

???+ note "Symptom"

    Parse-Catalog stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Invalid JSON schema format
    - The `catalog_rhel.json` structure does not match the expected catalog schema

??? note "Resolution"

    - Ensure the JSON is aligned with the schema as shown in the reference examples available at:
        - [https://github.com/dell/omnia/tree/pub/build_stream/examples/catalog](https://github.com/dell/omnia/tree/pub/build_stream/examples/catalog)
    - If the issue persists, check the job-specific log on the OIM at
      `<OMNIA_DATA_PATH>/log/build_stream/<job-id>/<job-id>.log`.

## Create Local Repo Stage Failing

???+ note "Symptom"

    Create-Local-Repo stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - Catalog, `repo_manager_config.yml`, or
      `repo_manager_endpoint_config.yml` configuration issues

??? note "Resolution"

    1. If there are issues with playbook execution, the log path is available from the API response. Check the logs at the path specified in the `log_file_path` field.

        **Example API response format**:

        ```json title="Example API response format"
        {
            "stage_name": "create-local-repository",
            "stage_state": "FAILED",
            "started_at": "2026-03-11T10:07:58.906785+00:00Z",
            "ended_at": "2026-03-11T10:49:20.639894+00:00Z",
            "error_code": "PLAYBOOK_EXECUTION_FAILED",
            "error_summary": "Playbook exited with code 2",
            "log_file_path": "/var/log/omnia/repo_manager/<job-id>/repo_manager.yml_20260311_171630.log"
        }
        ```

    2. Verify the selected catalog and the project-scoped
       `repo_manager_config.yml` and `repo_manager_endpoint_config.yml`
       settings.

    3. After fixing the configuration issues, re-run the pipeline.

## Build Images Stage Failing

???+ note "Symptom"

    Build Images stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - Catalog does not have predefined functional groups

??? note "Resolution"

    1. Ensure the catalog has the predefined functional groups. For the supported functional groups, see the [BuildStreaM deployment guide](../../GetStarted/buildstream_deployment.md).

    2. If changes are required in the catalog, make the necessary modifications to the catalog.

    3. After fixing catalog issues, re-run the pipeline.

## Deploy Images Stage Failing

???+ note "Symptom"

    Deploy Images stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - The functional groups listed in the PXE mapping file do not adhere to functional groups in the `catalog_rhel.json`

??? note "Resolution"

    1. Check the log path from the API response for detailed error information.

    2. Ensure the functional groups listed in the PXE mapping file matches the functional groups defined in the `catalog_rhel.json`.

    3. After making necessary modifications to the PXE mapping, re-run the pipeline manually.

## Stage Log Query Fails or Returns an Incomplete Log

???+ note "Symptom"

    A request to `GET /api/v1/jobs/{job_id}/logs` returns an error, HTTP `404`, `409`, `422`, `429`, or `503`, returns a response flagged as `truncated`, or no execution log is available for a stage.

??? note "Cause"

    - Error for `tail_lines`: The requested `tail_lines` value is above `log_tail_lines_max`, which is `10000` by default.
    - HTTP `404`: The job, the stage, or the stage log does not exist for your API client.
    - HTTP `409`: The log path that BuildStreaM stored for the stage violates the log location policy. The error code is `LOG_PATH_VIOLATION`.
    - HTTP `422`: The stage log is not readable text. The error code is `LOG_CONTENT_UNREADABLE`.
    - HTTP `429`: The API client sent more than `log_query_rate_limit` log query requests in one minute.
    - HTTP `503` with a `Retry-After` header: The number of log queries served at the same time across all clients reached `log_query_max_concurrent`.
    - `truncated` response: The log is larger than `max_log_response_bytes`. BuildStreaM drops the oldest content first.
    - No log for a stage: The stage does not run an Ansible playbook. Stages such as `parse-catalog` have no execution log.

??? note "Resolution"

    1. For HTTP `404`, confirm the job identifier and the stage name. Request the job details with `GET /api/v1/jobs/{job_id}`. A stage with `has_log` set to `true` has a log that you can request. For HTTP `409` or HTTP `422`, BuildStreaM does not return the log. Read the log file on the OIM at the `log_file_path` that the job details report.

    2. For HTTP `429` or HTTP `503`, wait for the interval in the `Retry-After` header, if present, and then retry. Reduce how often your automation requests logs.

    3. For an error about `tail_lines` or a `truncated` response, request fewer lines with `tail_lines`. The value must be from `1` through `log_tail_lines_max`.

    4. To change a limit, edit the parameter in
       `$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml`.
       Then re-run the `build_stream` playbook or restart the `omnia_build_stream` container. The container reads these values only when it starts. See [Pipeline log observability settings](../../Reference/Configuration/build_stream_config.md#pipeline-log-observability-settings).

    5. For a stage that has no execution log, review the GitLab job console output of that stage.

## Retry Button Not Displayed

???+ note "Symptom"

    The Retry button is not displayed for failed pipeline stages, including deploy, restart, and validate operations.

??? note "Cause"

    The Retry button may not appear in certain failed pipeline stages due to GitLab issues.

??? note "Resolution"

    1. Initiate a restart from the parent pipeline to resolve this issue.

    2. This action restarts the entire pipeline from the beginning, allowing all stages to execute again.

## Parse Catalog Reports an Unsupported Schema Version

???+ note "Symptom"

    The **Parse Catalog** stage fails with an unsupported catalog schema
    version.

??? note "Cause"

    The value of `schema_version` is not supported by the installed
    BuildStreaM release.

??? note "Resolution"

    1. Compare the catalog with a sample under `src/main/samples/` from the
       same Omnia release.
    2. For a new Omnia 2.3 catalog, set `schema_version` to `2`.
    3. Validate the complete catalog and commit a new revision.

## Parse Catalog Reports a Duplicate Image Group

???+ note "Symptom"

    The **Parse Catalog** stage fails with a duplicate image-group error.

??? note "Cause"

    The composite catalog revision
    `<identifier>-v<version>` has already been used by another image group.

??? note "Resolution"

    1. Keep `identifier` and increment `version` when creating another
       revision of the same catalog family.
    2. Use a different `identifier` only when creating a different catalog
       family.
    3. Commit the catalog after confirming that the resulting composite value
       is unique.

## Catalog-Authoring Skill Cannot Resolve Package Metadata

???+ note "Symptom"

    A catalog-authoring skill cannot complete the requested operation because
    required package or catalog information is unavailable.

??? note "Cause"

    The request does not provide all required inputs, or the assistant cannot
    access the selected skill, its companion files, or the target catalog.

??? note "Resolution"

    1. Identify the skill operation and target catalog.
    2. Provide the package or component name, version, operating system,
       architecture, source, consuming role, and installation method when
       applicable.
    3. Confirm that the selected `SKILL.md`, its required companion files, and
       the catalog are from the same Omnia checkout.
    4. Retry the request. If required information remains unavailable, keep it
       unresolved instead of supplying an assumed value.

## Cadence Timer Does Not Start

???+ note "Symptom"

    `playbook-watcher.service` is active, but its journal reports that cadence
    polling is disabled or does not report a started cadence timer.

??? note "Cause"

    - `cadence.enabled` is `false`.
    - The staged `build_stream_config.yml` was not validated.

??? note "Resolution"

    1. Validate the staged BuildStreaM configuration with the `validate` tag.
    2. Allow the complete configured interval to elapse; the first cycle is
       not immediate.

## Cadence Cycle Does Not Start a Pipeline

???+ note "Symptom"

    The cadence interval elapsed, but no unified pipeline appears in GitLab.

??? note "Cause"

    - Another pipeline was running, so the cycle was suppressed.
    - Repository reconciliation did not complete successfully.
    - `repo_resync_status.yml` was missing, malformed, failed, or reported
      stale packages.
    - The cadence catalog commit could not be pushed.

??? note "Resolution"

    1. Review `journalctl -u playbook-watcher.service` for the suppression,
       reconciliation, or Git error.
    2. Inspect
       `$OMNIA_DATA_PATH/repo_manager/output/$OMNIA_PROJECT_NAME/repo_resync_status.yml`.
    3. Require successful aggregate, orphan-cleanup, synchronization, and
       cleanup states; zero stale packages; and valid package counters.

## Cadence Fails Without Notification

???+ note "Symptom"

    Cadence runs at the configured interval but fails due to network issues,
    unreachable repositories, catalog errors, or other problems. No automatic
    notification is sent to alert you of the failure.

??? note "Cause"

    - Repository URLs are unreachable from the OIM
    - Network connectivity issues during repository synchronization
    - Invalid catalog configuration or missing required fields
    - Authentication or subscription issues with repositories
    - Insufficient permissions for Git operations

??? note "Resolution"

    1. Monitor the playbook-watcher journal for cadence-related errors:

        ```bash title="Run on: OIM host"
        journalctl -u playbook-watcher.service --no-pager | grep -i cadence
        ```

    2. Check the repository reconciliation status file:

        ```bash title="Run on: OIM host"
        cat $OMNIA_DATA_PATH/repo_manager/output/$OMNIA_PROJECT_NAME/repo_resync_status.yml
        ```

        Verify that `overall_status` is `success` and all repositories report
        successful synchronization.

    3. Review cadence execution logs for detailed error information:

        ```bash title="Run on: OIM host"
        ls -t $OMNIA_DATA_PATH/build_stream/log/cadence-*/ | head -1 | xargs -I {} cat $OMNIA_DATA_PATH/build_stream/log/{}/cadence.log
        ```

    4. For repository-specific failures, verify:
        - Network connectivity from the OIM to each repository URL
        - Repository URLs are correct and accessible
        - Authentication credentials (if required) are valid
        - Repository subscriptions are active

    5. Implement proactive monitoring by:
        - Regularly checking `journalctl -u playbook-watcher.service` for errors
        - Setting up automated alerts for service status changes
        - Verifying repository health before cadence runs
        - Reviewing the [Cadence Monitoring](../../HowTo/build_stream/execute_cadence_pipeline.md#monitoring-cadence-health) section for detailed monitoring procedures

## Cadence Builds Using Cached Builds

???+ note "Symptom"

    Cadence builds are using cached builds instead of performing full builds.

??? note "Cause"

    The `force_rebuild` parameter in `image_build_config.yml` within GitLab is not set to `True`.

??? note "Resolution"

    The cadence pipeline is designed to execute full builds rather than differential builds. Verify that the `force_rebuild` parameter in `image_build_config.yml` within GitLab is set to `True`.

## aarch64 Build Node Resource Conflicts

???+ note "Symptom"

    Cadence pipeline encounters resource conflicts when building catalogs containing aarch64 functional groups.

??? note "Cause"

    The same node is used for both building aarch64 images and provisioning, or a dedicated aarch64 node is not available in diskful state with the appropriate OS.

??? note "Resolution"

    For catalogs containing aarch64 functional groups, a dedicated aarch64 node must be provisioned for building aarch64 images. If the same node is used for both image building and provisioning, the cadence pipeline will encounter resource conflicts. When a dedicated node is not available, ensure that before the periodic cadence run is triggered, an aarch64 node is available in diskful state with the appropriate OS for building aarch64 images in the subsequent pipeline.

## External GitLab Validation or Setup Fails

???+ note "Symptom"

    The BuildStreaM validation or the `execute` phase fails when `gitlab_mode` is `external`. The error names `gitlab_mode`, `gitlab_external_url`, `gitlab_project_namespace`, `gitlab_ca_cert_path`, `gitlab_api_token`, the GitLab version, a runner, or a project.

??? note "Cause"

    - `gitlab_mode must be 'hosted' or 'external'.`: The parameter is missing or has another value.
    - `<parameter> is required when gitlab_mode is 'external'.`: `gitlab_external_url` or `gitlab_project_namespace` is empty.
    - `gitlab_external_url '<value>' is invalid.`: The value is not an HTTPS URL.
    - `gitlab_project_namespace '<value>' is invalid.`: The value is not a GitLab group path.
    - A message about the CA certificate file: The file at `gitlab_ca_cert_path` does not exist, is larger than 1 MiB, is not PEM text, contains a private key, is not owned by root, or has a mode less strict than `0644`.
    - `External GitLab is not reachable or returned an error`: The OIM cannot connect to the URL. BuildStreaM retries three times, after 5, 15, and 45 seconds.
    - `GitLab version <version> is not supported.`: The instance runs a GitLab version that BuildStreaM does not accept. Use GitLab 17.x or later.
    - `gitlab_api_token is missing required scope(s)`: The token lacks the `api` or `write_repository` scope.
    - `The gitlab_api_token user needs the Owner or Maintainer role on namespace '<namespace>'.`: The token user has a lower role on the group.
    - `Namespace '<namespace>' was not found or is not visible to the token user.`: The group does not exist, is not visible to the token user, or is a personal namespace.
    - `gitlab_api_token is empty.`: You did not enter the token in the credentials step.
    - `A project named '<name>' already exists in namespace '<namespace>' but is not managed by Omnia`: The project description does not contain the marker `managed-by:omnia-buildstream`. BuildStreaM changed nothing in that project.
    - `No online runner found for the project.`: No online runner is available to the project. When `gitlab_runner_tags` is set, no online runner that is available to the project carries every configured tag.
    - `gitlab_runner_mode '<value>' is not allowed with gitlab_mode '<mode>'; allowed: <values>. No GitLab or OIM resource was changed.`: `gitlab_runner_mode` has a value that the GitLab mode does not allow.
    - `gitlab_runner_tags[<n>] ...`: The tag at position `n` is empty, is not a string, is longer than 64 characters, contains a control character, starts with a character other than a letter or a digit, contains a character outside `.`, `_`, `:`, `+`, `/`, and `-`, or duplicates an earlier tag. The message ends with `No GitLab or OIM resource was changed.` The same message reports a list with more than 10 entries.
    - `GitLab version <version> is not supported with gitlab_runner_mode: oim, which requires GitLab CE/EE 19.x.`: The `oim` runner mode needs GitLab 19.x. No runner was registered.
    - A message that the OIM runner did not come online within 60 seconds, that a container on the runner network could not reach the BuildStreaM API, or that the default branch protection allows a role below Maintainer: The OIM runner failed a readiness check. Setup stopped before it synchronized any pipeline file.
    - A message about the `omnia-gl-runner` account or a runner named `Omnia OIM Runner` that the setup journal does not prove Omnia created: Omnia does not adopt the resource.
    - A message that `gitlab_runner_mode` is `external` but the setup journal proves an Omnia-owned OIM runner: You switched from `oim` to `external` without a cleanup. Omnia changed nothing.

??? note "Resolution"

    1. Correct the value that the message names in
       `$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml`.
       Use an HTTPS URL such as `https://gitlab.example.com` and a group path such as `infra/omnia-builds`.

    2. For a CA file error, replace the file with a PEM bundle of certificates only, owned by root, with mode `0644` or stricter.

    3. For a connection error, confirm that the OIM reaches the GitLab URL over HTTPS. Then confirm that the CA bundle validates the GitLab server certificate.

    4. For a version, scope, role, or namespace error, use GitLab 17.x or later. Create the token again with the `api` and `write_repository` scopes. Grant the token user the Owner or Maintainer role on an existing group.

    5. For an empty token, run the credentials step and enter the token:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags credentials
        ```

    6. For a project name collision, change `gitlab_project_name` or `gitlab_project_namespace`. You can also add the marker `managed-by:omnia-buildstream` to the project description if Omnia must adopt the project.

    7. For a missing runner, provide a runner that is available to the project and whose status is online. A project, group, or instance runner is accepted. When `gitlab_runner_tags` is set, confirm that one online runner carries every configured tag.

    8. For a `gitlab_runner_mode` or `gitlab_runner_tags` error, correct the value that the message names. Use `external` or `oim`, and at most 10 unique tags.

    9. For an `oim` readiness error, check that the OIM reaches your GitLab and the image registries over HTTPS, that the `omnia-oim-runner.service` user service of the `omnia-gl-runner` account is active, and that the BuildStreaM service and certificate are valid. Do not print the runner configuration. For a weak branch protection, tighten the protection in GitLab. Omnia does not change it. For an account or runner that Omnia does not own, remove or rename it.

    10. For the mode-switch error, run the external GitLab cleanup, and then run the `execute` phase with `gitlab_runner_mode: "external"`. See [Configure an External GitLab for BuildStreaM](../../HowTo/build_stream/configure_external_gitlab.md#clean-up-the-external-gitlab-integration).

    11. Run the `execute` phase again:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags execute
        ```

    If a setup step fails, BuildStreaM rolls back the resources that it created in that run.

## Host Address Validation Fails

???+ note "Symptom"

    BuildStreaM validation fails before any change. The error names `build_stream_host`, `build_stream_host_ip`, `gitlab_host`, `gitlab_external_url`, or `SYSTEM_OIM_HOSTNAME`.

??? note "Cause"

    - `build_stream_host_ip is removed and is no longer read.`: `build_stream_config.yml` still sets `build_stream_host_ip`. The message names the value to move. If both fields are set, the message names both.
    - `<field> '<value>' is invalid: <reason>. Use a DNS hostname (RFC 1123), an IPv4 address, or an IPv6 address (global unicast or unique-local, without brackets).`: The value of `build_stream_host` or `gitlab_host` has an unsupported form. The reason is one of the following: the value has leading or trailing whitespace, contains template syntax, is an IPv6 address in brackets, contains a zone index (`%`), is a link-local, loopback, multicast, IPv4-mapped, or unspecified address, or is not a valid hostname (for example, it contains an underscore).
    - `build_stream_host '<value>' names <address>, which is not assigned to an interface of the OIM.`: An address that the value names is not assigned on the OIM. Every address that the value names must be assigned on the OIM.
    - `build_stream_host '<value>' does not resolve on the OIM to a usable address`: The hostname has no A or AAAA record other than a loopback or link-local address.
    - `gitlab_host '<value>' is invalid: hosted GitLab cannot be reached at an IPv6 literal`: `gitlab_mode` is `hosted` and `gitlab_host` is an IPv6 address. GitLab Omnibus writes the bracketed host of `external_url` into `gitlab.yml` without quotes. The YAML parser reads it as a list, and `gitlab-ctl reconfigure` fails.
    - `gitlab_host '<value>' is not assigned to an interface of <host>`: A literal `gitlab_host` is not an address of the GitLab host. The message lists the addresses that the host has.
    - `<field> '<value>' is not reachable from the OIM on port <port>`: The OIM cannot open a TCP connection to any address of the value.
    - `build_stream_host '<value>' is an address, so the API hostname is the OIM canonical name, but SYSTEM_OIM_HOSTNAME is not set.`: `build_stream_host` is an IP address, and the OIM canonical name is empty. Omnia derives `SYSTEM_OIM_HOSTNAME` from `SYSTEM_HOSTNAME` and `SYSTEM_DOMAIN_NAME` in `omnia.env`.
    - `gitlab_external_url: IPv6 literals must be bracketed`: `gitlab_external_url` contains an IPv6 address without brackets.

??? note "Resolution"

    1. Correct the value that the message names in
       `$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml`.

    2. If the file sets `build_stream_host_ip`, set `build_stream_host` to the same value and remove `build_stream_host_ip`.

    3. Write an IPv6 address without brackets in `build_stream_host` and `gitlab_host`. Write it in brackets in `gitlab_external_url`, for example `https://[<ipv6-address>]`.

    4. For a hosted IPv6 address, set `gitlab_host` to a hostname that has an AAAA record for the GitLab host, or to the IPv4 address of the GitLab host.

    5. For an address that is not assigned on the OIM, set `build_stream_host` to an address that is assigned on the OIM, or to a hostname whose A and AAAA records name only OIM addresses.

    6. For an empty `SYSTEM_OIM_HOSTNAME`, set `SYSTEM_HOSTNAME` and `SYSTEM_DOMAIN_NAME` in `omnia.env`, or set `build_stream_host` to a hostname that resolves to an OIM address.

    7. For a reachability error, check the address, the routing, and the firewall between the OIM and the host.

    8. Run the BuildStreaM playbook again.

## Installed API Certificate Stops the Run

???+ note "Symptom"

    The `prepare` phase stops before any change with the message `The installed Build Stream API certificate cannot be used and is not regenerated.` Pipelines do not receive a hostname URL, and `bsm_api_url` in `build_stream_status.yml` stays empty.

??? note "Cause"

    BuildStreaM generates the API certificate only when neither the certificate nor the key is installed. It never replaces an installed certificate. The run stops when the installed certificate has one of the following problems:

    - It lacks a required identity. The message lists the missing identities. Required identities are the OIM canonical name, `localhost`, `127.0.0.1`, the OIM admin IPv4 address, the OIM admin IPv6 address when you set it, the `build_stream_host` hostname when the value is a hostname, and every address that the API listens on.
    - It expires within 30 days or cannot be read.
    - It is not a TLS server certificate (it is `CA:TRUE` or lacks `serverAuth` usage), as issued by an earlier release.
    - The installed key does not belong to the certificate.
    - The certificate is installed without its key, or the key without its certificate.

    The message also shows the SHA-256 fingerprint of the installed certificate. A certificate that expires within 60 days is kept, and the run reports a warning.

??? note "Resolution"

    1. Remove the certificate and the key on the OIM. The files are `bs_cert.pem` and `bs_key.pem` in `$OMNIA_DATA_PATH/build_stream/ssl/`:

        ```bash title="Run on: OIM host"
        rm "$OMNIA_DATA_PATH/build_stream/ssl/bs_cert.pem" "$OMNIA_DATA_PATH/build_stream/ssl/bs_key.pem"
        ```

    2. Run BuildStreaM again. The run generates a certificate with every required identity and reports its new SHA-256 fingerprint.

    3. The GitLab runner holds a copy of the certificate in the CI/CD variable `BSM_API_CERT`. The `execute` step refreshes it and writes `bsm_api_url` only after the runner copy matches the certificate that the OIM serves.

    If certificate generation fails, the run removes the partial files and writes no hostname URL. Check that `openssl` is available and that the `ssl` directory is writable, and then run BuildStreaM again.

## API Hostname Health Check Fails

???+ note "Symptom"

    The deployment stops with the message `The Build Stream API does not answer at https://<name>:<port>/health with a certificate that names '<name>'.` Another message, `The Build Stream API does not answer on <address> port <port>`, reports that a bound address does not serve the API.

??? note "Cause"

    - The API hostname does not resolve on the OIM to an address that the API listens on. The API hostname is the `build_stream_host` value when it is a hostname. Otherwise, it is the OIM canonical name (`SYSTEM_OIM_HOSTNAME`).
    - The API certificate does not name the API hostname.
    - The API cannot listen on one of the bound addresses.

??? note "Resolution"

    1. Make the API hostname resolve on the OIM to an address that the API listens on. The error message lists the bound addresses.

    2. If the certificate does not name the hostname, replace the certificate. For the procedure, see [Installed API Certificate Stops the Run](#installed-api-certificate-stops-the-run).

    3. For a bound address that does not answer, check the journal of the API service:

        ```bash title="Run on: OIM host"
        journalctl -u omnia_build_stream --no-pager
        ```

## Playbook Watcher Environment Is Stale

???+ note "Symptom"

    The `precheck` phase reports `playbook-watcher environment is stale; redeploy Build Stream`.

??? note "Cause"

    The `playbook-watcher` service was deployed before `SYSTEM_OIM_HOSTNAME` or `SYSTEM_ADMIN_NIC_IPV6` changed in `omnia.env`, for example because you added an IPv6 address after you deployed BuildStreaM. Runs that pipelines start would use the old OIM endpoints.

??? note "Resolution"

    Run the `build_stream.yml` playbook. The `prepare` step redeploys and restarts `playbook-watcher.service`:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run build_stream
    ```

## GitLab Host Key Does Not Match the Pinned Fingerprint

???+ note "Symptom"

    The hosted GitLab deployment stops with the message `The SSH host key of <gitlab_host> does not match gitlab_host_key_fingerprint.`

??? note "Cause"

    The SSH host key that the GitLab host presents, or a key for the host that is already in `known_hosts` on the OIM, differs from `gitlab_host_key_fingerprint`. This applies to a hostname or an IPv4 address in `gitlab_host`.

??? note "Resolution"

    1. Verify the identity of the GitLab host. On the GitLab host console, run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` and compare the fingerprint with `gitlab_host_key_fingerprint`.

    2. If the fingerprints differ because the pinned value is wrong, correct `gitlab_host_key_fingerprint` in `build_stream_config.yml`.

    3. If the host key changed legitimately, remove the old entry for the GitLab host from `~/.ssh/known_hosts` on the OIM. Then run BuildStreaM again.

    Do not continue until you confirm the host identity.

## Restart Stage Rejects the Mapping File or the aarch64 Host Setting

???+ note "Symptom"

    The `restart` stage stops before it registers any node, or the NFS input check fails. The message names `pxe_mapping_file.csv`, `BMC_IPV4`, `aarch64_inventory_host`, or `aarch64_inventory_host_ip`.

??? note "Cause"

    - `pxe_mapping_file.csv has both the BMC_IP and the BMC_IPV4 column`: The mapping file mixes an old column name (`ADMIN_IP`, `BMC_IP`) with a canonical name (`ADMIN_IPV4`, `BMC_IPV4`).
    - `The Build Stream restart path keys nodes on BMC_IPV4, and these rows have no usable BMC_IPV4 address: SERVICE_TAG ...`: A node row has only a `BMC_IPV6` or a value in `BMC_IPV4` that is not an IPv4 address. The restart path uses the BMC IPv4 address as the key.
    - `image_build_config.yml sets both aarch64_inventory_host ... and aarch64_inventory_host_ip ...`: Both names of the aarch64 build host are set with different values.

??? note "Resolution"

    1. Keep only the canonical column names `ADMIN_IPV4` and `BMC_IPV4`. The old names `ADMIN_IP` and `BMC_IP` alone are still accepted in this release.

    2. Give each affected row a `BMC_IPV4` address, or remove the row from the restart run. BuildStreaM registered no node.

    3. Keep only `aarch64_inventory_host` in `image_build_config.yml`. The value is a hostname, an IPv4 address, or an IPv6 address. The name `aarch64_inventory_host_ip` alone still works and reports a deprecation warning.

## External GitLab Cleanup Keeps the Setup Journal

???+ note "Symptom"

    The `cleanup_external_gitlab` tag reports that remote resources were not removed, or that CI/CD variables must be reviewed by hand.

??? note "Cause"

    - A GitLab API call failed, or GitLab was unreachable. BuildStreaM keeps the setup journal and the trigger token file so that you can run the cleanup again.
    - The setup journal is unreadable, malformed, or has an unsupported version. BuildStreaM then deletes nothing in GitLab.

??? note "Resolution"

    1. For a failed call, correct the cause, and then run the cleanup again:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags cleanup_external_gitlab
        ```

    2. For an unreliable journal, open the project in your GitLab. Review the CI/CD variables that the warning lists, and remove the Omnia variables by hand.

    For the complete cleanup behavior, see [Configure an External GitLab for BuildStreaM](../../HowTo/build_stream/configure_external_gitlab.md#clean-up-the-external-gitlab-integration).

## GitLab Runner Registration Fails with a netavark Error

???+ note "Symptom"

    The BuildStreaM `execute` phase runs for about 12 minutes and then fails at the task `hosted_gitlab : Register GitLab runner with authentication token`. The `gitlab-runner-register` container exits with code 126 and reports an error similar to the following:

    ```text
    Error: netavark: failed to load network options: IO error: invalid type: sequence, expected a map at line 1 column 137
    ```

??? note "Cause"

    The Podman and netavark packages on the GitLab host are from different releases. This occurs when the GitLab host was installed with netavark 1.x and an enabled repository provides Podman 6.x, for example the RHEL AppStream repository of a subscribed host that provides RHEL 10.3 content (`podman-6.x-...el10_3`).

    The `hosted_gitlab` role installs `podman` and `podman-docker` on the GitLab host and does not update `netavark`. Package installation and image pulls do not need a container network, so the run continues until the runner registration, which is the first task that starts a container with a network.

    This is a package-version mismatch on the GitLab host. It is not a defect in the BuildStreaM playbooks.

??? note "Resolution"

    1. On the GitLab host, check the installed Podman and netavark versions:

        ```bash title="Run on: GitLab host"
        podman --version
        rpm -q podman netavark
        ```

    2. If Podman is 6.x and netavark is 1.x, update netavark to the release provided by the same repository as Podman:

        ```bash title="Run on: GitLab host"
        sudo dnf upgrade netavark
        rpm -q podman netavark
        ```

    3. Rerun the BuildStreaM `execute` phase from the OIM:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags execute
        ```

!!! tip

    To avoid this error, confirm before you deploy GitLab that the Podman and netavark packages on the GitLab host come from the same repository set.

!!! info

    - [BuildStreaM](../../HowTo/build_stream/index.md) -- BuildStreaM and GitLab deployment procedures
    - [Execute Build Pipeline](../../HowTo/build_stream/execute_build_pipeline.md) -- Build pipeline operations
    - [Execute Deploy Pipeline](../../HowTo/build_stream/execute_deploy_pipeline.md) -- Deploy pipeline operations
    - [Automate Build and Deployment with Cadence](../../HowTo/build_stream/execute_cadence_pipeline.md) -- Cadence configuration and unified pipeline operations
    - [Retry Pipelines](../../Operations/build_stream/retry_pipelines.md) -- Retry failed pipeline operations
    - [Update Catalog](../../Operations/build_stream/update_catalog.md) -- Catalog configuration
    - [AI-Assisted Catalog Authoring](../../HowTo/build_stream/ai_catalog_authoring.md) -- Catalog generation, editing, analysis, and comparison
