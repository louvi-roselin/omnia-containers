# Configure the Repository Manager Dual-Stack Endpoint

## Overview

Repository Manager serves RPM, file, Python, and container content from Pulp over
HTTPS on the Omnia Infrastructure Manager (OIM). When the OIM declares an IPv6
address, Pulp answers on the IPv4 address and the IPv6 address, on the same port, with
the same certificate. Without an IPv6 address, Pulp keeps its IPv4 binding and gains no
IPv6 exposure.

In both modes, Repository Manager publishes every URL in `repo_status.yml` with the
Pulp endpoint hostname. It never publishes the IPv4 address as a URL.

The following table summarizes the endpoint behavior.

| Behavior | IPv4-only OIM | Dual-stack OIM |
|---|---|---|
| Pulp IPv4 bind | `pulp_server_ipv4` | `pulp_server_ipv4` |
| Pulp IPv6 bind | None | `pulp_server_ipv6` |
| URLs in `repo_status.yml` | Hostname | Hostname |
| Certificate identities | Hostname, IPv4 address, `pulp`, `localhost` | Hostname, IPv4 address, IPv6 address, `pulp`, `localhost` |

## Prerequisites

- The OIM setup is complete, and `/etc/omnia/omnia.env` declares the OIM identity. For a
  dual-stack OIM, `SYSTEM_ADMIN_NIC_IPV6` is set, and the default Podman network has an
  IPv6 subnet. For more information, see
  [Enable or disable dual-stack](../main/configure_environment.md#enable-or-disable-dual-stack-optional).
- The OIM has an IPv6 address that is global unicast (`2000::/3`) or unique-local
  (`fc00::/7`) and is assigned to the admin network interface.
- The Pulp hostname resolves on the OIM to the IPv4 address and, for a dual-stack
  deployment, to the IPv6 address. The hostname is `SYSTEM_OIM_HOSTNAME` unless you set
  `pulp_server_hostname`.
- Every node resolves the Pulp hostname through cluster DNS or `/etc/hosts`.
- For a dual-stack deployment, firewalld runs on the OIM, and the `omnia-pulp` firewalld
  service is enabled in the active zone for both IPv4 and IPv6.

!!! warning
    Repository Manager does not regenerate an installed Pulp certificate to add an
    identity. If you add IPv6, change the hostname, or move from an earlier IPv4-only
    release, and the installed certificate lacks a required identity, the run stops before
    it makes any change. For the recovery procedure, see
    [Repository Manager Stops Because the Pulp Certificate Lacks a Required Identity](../../Troubleshooting/repo_manager/repo_manager.md#repository-manager-stops-because-the-pulp-certificate-lacks-a-required-identity).

## Configure the endpoint

To set the endpoint, complete the following steps:

1. Open the staged endpoint file:

    ```text title="File: /opt/omnia/repo_manager/input/project_default/repo_manager_endpoint_config.yml"
    $OMNIA_DATA_PATH/repo_manager/input/$OMNIA_PROJECT_NAME/repo_manager_endpoint_config.yml
    ```

2. (Optional) Set the endpoint values. An explicit value overrides the OIM identity from
   `omnia.env`. When you omit a field, Repository Manager uses the value in the following
   table.

    | Field | Value when omitted |
    |---|---|
    | `pulp_server_hostname` | `SYSTEM_OIM_HOSTNAME` |
    | `pulp_server_ipv4` | `SYSTEM_ADMIN_NIC_IPV4` |
    | `pulp_server_ipv6` | `SYSTEM_ADMIN_NIC_IPV6` |

    ```yaml title="File: repo_manager_endpoint_config.yml"
    pulp_server_port: 2225
    pulp_server_hostname: "oim.example.com"
    pulp_server_ipv4: "192.0.2.10"
    pulp_server_ipv6: "fd00::150"
    ```

    Repository Manager rejects an IPv6 address that is not assigned to the OIM, and it
    rejects link-local, loopback, multicast, IPv4-mapped, and reserved addresses. If your
    file sets `pulp_server_ip`, rename it to `pulp_server_ipv4`. For the full field
    reference, see
    [repo_manager_endpoint_config.yml](../../Reference/Configuration/repo_manager_endpoint_config.md).

3. Validate the inputs:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run repo_manager --tags precheck
    ```

    The validation fails with a message that names the field and the rule when the
    hostname is missing or does not resolve to the declared addresses, or when the IPv6
    address is not accepted.

4. Run Repository Manager:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run repo_manager
    ```

    Repository Manager recreates the Pulp container with the IPv4 port binding and, when
    IPv6 is declared, the IPv6 port binding. It then probes the IPv4 address and the IPv6
    address separately, and it writes `repo_status.yml` only after the endpoint
    answers.

## Verify the endpoint

To verify the endpoint, complete the following steps:

1. Request the Pulp status over IPv4:

    ```bash title="Run on: OIM host"
    curl --cacert $OMNIA_DATA_PATH/repo_manager/pulp_config/settings/certs/pulp_webserver.crt \
      --resolve <pulp_server_hostname>:<pulp_server_port>:<pulp_server_ipv4> \
      https://<pulp_server_hostname>:<pulp_server_port>/pulp/api/v3/status/
    ```

    The `--resolve` option sends the request to the IPv4 address while TLS verifies the
    hostname. A JSON status response confirms the endpoint.

2. (Optional) For a dual-stack deployment, request the status over IPv6. Enclose the IPv6
   address in brackets in the `--resolve` option:

    ```bash title="Run on: OIM host"
    curl --cacert $OMNIA_DATA_PATH/repo_manager/pulp_config/settings/certs/pulp_webserver.crt \
      --resolve <pulp_server_hostname>:<pulp_server_port>:[<pulp_server_ipv6>] \
      https://<pulp_server_hostname>:<pulp_server_port>/pulp/api/v3/status/
    ```

3. Confirm that `repo_status.yml` contains `repo_manager.hostname`, and that every URL
   starts with `https://<pulp_server_hostname>:<pulp_server_port>/`. The
   `repo_manager.ipv6` field holds the IPv6 address, or it is empty for an IPv4-only
   deployment.

## Disable IPv6

Removing the IPv6 value removes the IPv6 exposure of Pulp after setup and the next
Repository Manager run. To disable IPv6, complete the following steps:

1. Remove `pulp_server_ipv6` from `repo_manager_endpoint_config.yml`.

2. Remove `SYSTEM_ADMIN_NIC_IPV6` from `/etc/omnia/omnia.env`, or set it to an empty value.
   When the endpoint file omits `pulp_server_ipv6`, Repository Manager uses
   `SYSTEM_ADMIN_NIC_IPV6`, so IPv6 stays enabled while `omnia.env` declares it.

3. Run setup again:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --setup-venv
    ```

4. Run Repository Manager again:

    ```bash title="Run on: OIM host"
    ./omnia.sh --run repo_manager
    ```

    Repository Manager recreates the Pulp container without the IPv6 port binding, and
    Pulp no longer accepts connections on the IPv6 address.

!!! note
    Setup does not remove the IPv6 subnet from the default Podman network. If you no
    longer need IPv6 container forwarding, remove the subnet manually. The IPv4 binding,
    the hostname URLs, and the certificate remain in place.

## Related topics

- [Create Local Repositories](configure_repos.md)
- [repo_manager_endpoint_config.yml](../../Reference/Configuration/repo_manager_endpoint_config.md)
- [Repository Manager Domain Contract](../../Reference/domain_contracts/repo_manager_contract.md)
- [Local Repository and Pulp Issues](../../Troubleshooting/repo_manager/repo_manager.md)
