# repo_manager_endpoint_config.yml

This file defines the host-facing HTTPS endpoint for the Pulp service deployed
by Repository Manager.

## Location

```text
$OMNIA_DATA_PATH/repo_manager/input/$OMNIA_PROJECT_NAME/repo_manager_endpoint_config.yml
```

## Parameters

| Parameter | Type | Required | Default or behavior |
|---|---|---|---|
| `pulp_server_port` | integer | Yes | `2225`; valid range is 1 through 65535. |
| `pulp_server_hostname` | hostname string | No | Uses the OIM canonical name `SYSTEM_OIM_HOSTNAME` when omitted. Every Pulp URL and `repo_status.yml` use this hostname. |
| `pulp_server_ipv4` | IPv4 string | No | Uses the validated `SYSTEM_ADMIN_NIC_IPV4` value when omitted. This address is the IPv4 bind address of the Pulp container. It is never used as a URL. |
| `pulp_server_ip` | IPv4 string | No | Deprecated alias of `pulp_server_ipv4`. Repository Manager accepts it for one more release and prints a deprecation warning. |
| `pulp_server_ipv6` | IPv6 string | No | Uses the `SYSTEM_ADMIN_NIC_IPV6` value when omitted. When set, Pulp also listens on this IPv6 address, and the certificate includes it. |

HTTPS is mandatory. Protocol and certificate paths are derived by Repository Manager
and are not fields in this file. Unknown fields are rejected.

## Precedence

An explicit value in this file overrides the OIM identity that setup records
from `omnia.env`. The following table shows where Repository Manager reads each
value when the file does not set it.

| Endpoint value | Explicit field | Fallback when the field is omitted |
|---|---|---|
| Hostname | `pulp_server_hostname` | `SYSTEM_OIM_HOSTNAME` |
| IPv4 address | `pulp_server_ipv4` (or the deprecated `pulp_server_ip`) | `SYSTEM_ADMIN_NIC_IPV4` |
| IPv6 address | `pulp_server_ipv6` | `SYSTEM_ADMIN_NIC_IPV6` |

Repository Manager fails the run before deployment when no hostname is
available. IPv4-only deployments use the same hostname contract as dual-stack
deployments.

## Validation rules

Repository Manager validates the endpoint before it changes the system:

- The hostname must be a valid DNS name and must resolve on the OIM to the
  declared IPv4 address and, when declared, the IPv6 address.
- The IPv6 address must be a global unicast (`2000::/3`) or unique-local
  (`fc00::/7`) address that is assigned to the OIM. Repository Manager rejects
  link-local, loopback, multicast, unspecified, IPv4-mapped, site-local, and
  reserved addresses.
- If `pulp_server_ip` and `pulp_server_ipv4` are both set, they must have the
  same value. Different values fail validation. Rename `pulp_server_ip` to
  `pulp_server_ipv4`.
- The nodes must resolve the hostname through cluster DNS or `/etc/hosts`.
  Repository Manager checks the name only on the OIM.

## Certificate identities

The Pulp certificate includes the endpoint hostname, the IPv4 address, the IPv6
address when declared, `pulp`, and `localhost`. Repository Manager keeps an
installed certificate that already includes every required identity.

!!! warning
    Repository Manager does not regenerate an installed certificate to add an
    identity. If the certificate lacks the hostname, the IPv4 address, or the
    declared IPv6 address, the run stops before it makes any change. This
    includes a certificate that an earlier IPv4-only release installed. For the
    recovery procedure, see [Repository Manager Stops Because the Pulp Certificate Lacks a Required Identity](../../Troubleshooting/repo_manager/repo_manager.md#repository-manager-stops-because-the-pulp-certificate-lacks-a-required-identity).

## Usage example

```yaml title="File: /opt/omnia/repo_manager/input/project_default/repo_manager_endpoint_config.yml"
pulp_server_port: 2225
# pulp_server_hostname: "oim.example.com"
# pulp_server_ipv4: "192.0.2.10"
# pulp_server_ipv6: "fd00::150"
```

## Related configuration

- [Repository Manager configuration](repo_manager_config.md)
- [Main environment](omnia_env.md)
- [Configure the Repository Manager Dual-Stack Endpoint](../../HowTo/repo_manager/configure_dual_stack_endpoint.md)
