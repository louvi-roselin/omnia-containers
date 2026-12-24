# omnia.env

`omnia.env` is the shared environment configuration used by `omnia.sh`, module
initialization scripts, and Ansible playbooks. Edit `src/main/omnia.env` before
the first OIM setup. After installation, `/etc/omnia/omnia.env` is authoritative
and is preserved by subsequent setup runs.

## Location

```text
Source:    src/main/omnia.env
Installed: /etc/omnia/omnia.env
```

Source the installed environment before running Omnia commands directly:

```bash
set -a
source /etc/omnia/omnia.env
set +a
```

For normal changes after setup, edit `/etc/omnia/omnia.env`. To intentionally
replace the installed environment with the source template, run
`./omnia.sh --setup-venv --force-env`.

## Variables

| Variable | Requirement | Source value | Purpose |
|---|---|---|---|
| `SYSTEM_ADMIN_NIC_IPV4` | Required | `172.16.107.254` | OIM admin-network IPv4 address used by platform services. |
| `SYSTEM_ADMIN_NIC_IPV6` | Optional | Commented out | OIM admin-network IPv6 address. Leave it empty or absent for an IPv4-only OIM. Set it to enable dual-stack. See [Dual-stack (IPv6) settings](#dual-stack-ipv6-settings). |
| `OMNIA_DATA_PATH` | Optional | `/opt/omnia` | Root for persistent module data. |
| `OMNIA_PROJECT_NAME` | Optional | `project_default` | Selects each module's input and output project directory. |
| `SYSTEM_HOSTNAME` | Optional | `oim` | Short hostname of the OIM host. |
| `SYSTEM_DOMAIN_NAME` | Optional | `omnia.cluster` | Domain name of the OIM host. |
| `SYSTEM_OIM_HOSTNAME` | Derived | Not in the file | OIM name in the form `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>`. Omnia derives and exports it. Do not set it. |
| `OMNIA_VENV_PATH` | Optional | `/opt/omnia/venv` | Shared Python virtual environment created during setup. |
| `OMNIA_VERSION` | Optional | `2.3.0.0` | Omnia release version. |
| `CATALOG_FILE_PATH` | Optional | `${OMNIA_DATA_PATH}/catalog/catalog_rhel.json` | Shared catalog path consumed by catalog-aware modules. |

All domain data paths derive from `OMNIA_DATA_PATH`:

```text
${OMNIA_DATA_PATH}/repo_manager
${OMNIA_DATA_PATH}/image_build_manager
${OMNIA_DATA_PATH}/discovery
${OMNIA_DATA_PATH}/orchestrator
${OMNIA_DATA_PATH}/telemetry
${OMNIA_DATA_PATH}/build_stream
${OMNIA_DATA_PATH}/utils
```

For an existing deployment that stores domain data outside the common
hierarchy, move that data beneath the corresponding domain directory before
running that domain. Changing `OMNIA_DATA_PATH` changes the common data root
for every domain.

For an existing deployment that stores Telemetry data outside the common
hierarchy, move that data into `${OMNIA_DATA_PATH}/telemetry` before running
Telemetry.

Do not add credentials to `omnia.env`; module credential playbooks create their
own encrypted credential files.

## Dual-stack (IPv6) settings

Set `SYSTEM_ADMIN_NIC_IPV6` to run the OIM as a dual-stack host. Without it, the OIM runs IPv4 only. Omnia does not assign the address. Assign it to the admin network interface before you run setup.

```bash title="File: /etc/omnia/omnia.env"
SYSTEM_ADMIN_NIC_IPV4=172.16.107.254
SYSTEM_ADMIN_NIC_IPV6=fd00:41:13::150
SYSTEM_HOSTNAME=oim
SYSTEM_DOMAIN_NAME=omnia.cluster
```

### IPv6 address rules

Setup validates the value before it changes the OIM. Use a global unicast or unique-local address. The following rules apply:

| Rule | Behavior |
|---|---|
| Syntax | The value must be a valid IPv6 address. |
| Accepted ranges | Setup accepts only global unicast addresses (`2000::/3`) and unique-local addresses (`fc00::/7`). |
| Rejected addresses | Setup rejects link-local, loopback, multicast, unspecified, and IPv4-mapped addresses. Setup also rejects every other range, including site-local addresses (`fec0::/10`) and reserved blocks, as outside the accepted ranges. |
| Canonical form | Omnia converts the value to the compressed, lowercase form (RFC 5952) and exports that form. |
| Interface | The address must be assigned to the interface that holds `SYSTEM_ADMIN_NIC_IPV4`. |
| Subnet overlap | The /64 network of the address must not overlap the Podman IPv6 subnet `fd00:88::/64`. |

Each error names `SYSTEM_ADMIN_NIC_IPV6` and the value. For the messages and fixes, see [Set up the OIM](../../HowTo/main/setup_oim.md#troubleshooting).

The overlap check compares only the /64 network of the admin IPv6 address with `fd00:88::/64`. Setup does not check containing prefixes, the prefixes in `network_spec.yml`, InfiniBand prefixes, OIM routes, or an IPv6 subnet that you configured on the Podman network. Before you confirm the Podman prompt, verify that `fd00:88::/64` does not conflict with any of these.

### OIM name

Omnia sets `SYSTEM_OIM_HOSTNAME` to `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>` on every run, with or without an IPv6 address. A value in `omnia.env` is replaced. Setup fails when the name is longer than 253 characters, contains an empty label, or contains an invalid label. A valid label has 1 to 63 letters, digits, or hyphens, and starts and ends with a letter or digit (RFC 1123).

### Managed hosts entries

Setup writes managed lines to `/etc/hosts` so that the OIM resolves its own name. Each managed line ends with the marker `# Omnia OIM dual-stack hostname`:

```text
<admin_ipv4>  <oim_name> <short_hostname>  # Omnia OIM dual-stack hostname
<admin_ipv6>  <oim_name> <short_hostname>  # Omnia OIM dual-stack hostname
```

Setup writes the IPv6 line only when `SYSTEM_ADMIN_NIC_IPV6` is set. The following rules apply:

- Setup removes every line that contains the marker and writes the managed lines again. A rerun does not duplicate them, and removing the IPv6 value removes the IPv6 line.
- Setup keeps an unmarked line when its address equals a declared address and the OIM name is the first name on the line. Setup compares IPv6 addresses in canonical form, so `FD00::150` equals `fd00::150`. A missing or extra short-hostname alias is accepted. Setup then adds a managed line only for a declared address that no such line covers.
- Setup stops when an unmarked line maps the OIM name to an address that you did not declare. Setup also stops when a declared address lists the OIM name only as a later alias, for example `172.16.107.254 gateway oim.omnia.cluster`, and when two unmarked lines disagree. The error names each line, and setup does not change `/etc/hosts`.
- Setup adds and removes only the marked lines and never rewrites a line that you wrote.

The managed lines serve clients on the OIM only. Nodes resolve the OIM name through the cluster DNS.

### Podman IPv6 subnet

The OIM uses the fixed Podman IPv6 subnet `fd00:88::/64`. No setting changes it. When `SYSTEM_ADMIN_NIC_IPV6` is set and the default Podman network has no IPv6 subnet, setup asks `Enable IPv6 on the default Podman network? [y/N]`.

Before the prompt, setup warns about the following effects:

- Enabling IPv6 on the container network enables global IPv6 forwarding (`net.ipv6.conf.all.forwarding=1`) on the OIM.
- Router Advertisement acceptance on the OIM interfaces changes. This change can drop an IPv6 default route that the OIM learned from a Router Advertisement.
- Omnia does not verify routes or firewall rules. Check them yourself.
- Existing containers must be redeployed before they receive IPv6.

Setup does not start a Router Advertisement service.

The following table lists the outcome for each situation:

| Situation | Outcome |
|---|---|
| You enter `y` on a terminal | Setup adds the subnet to `/etc/containers/networks/podman.json`, keeps the IPv4 subnet, and enables IPv6 on the network. Setup creates the file when it does not exist. |
| You enter any other answer | Setup does not change the network and continues. |
| Standard input is closed or is not a terminal | Setup counts this as a skip, never as consent. Setup does not change the network and continues. |
| The network already has an IPv6 subnet | Setup accepts the subnet as it is, whoever added it. Setup does not prompt, change, replace, remove, or check the subnet for overlap. |
| The network has the `ipv6_enabled` flag but no IPv6 subnet | Setup treats the network as not enabled, prints a note that names the flag, and prompts. When you enter `y`, setup adds the subnet and repairs the network. For the repair steps, see [Set up the OIM](../../HowTo/main/setup_oim.md#troubleshooting). |

When setup does not change the network, the summary shows the following line. The text in parentheses is `operator declined` or `non-interactive run`:

```text
Podman IPv6: IPv6 is declared but the Podman network was not changed (operator declined); containers will not be reachable over IPv6 until the operator confirms enablement
```

After you confirm the prompt, redeploy the containers that publish ports. Setup does not list or recreate them. For the steps, see [Enable or disable dual-stack](../../HowTo/main/configure_environment.md#enable-or-disable-dual-stack-optional).

Setup does not remove the subnet when you remove the IPv6 value. Setup then reports the state as IPv4 identity with residual IPv6 exposure. For the removal steps, see [Enable or disable dual-stack](../../HowTo/main/configure_environment.md#enable-or-disable-dual-stack-optional).

### Exported values

Omnia exports `SYSTEM_OIM_HOSTNAME`, `SYSTEM_ADMIN_NIC_IPV4`, and `SYSTEM_ADMIN_NIC_IPV6` to Omnia commands. `SYSTEM_ADMIN_NIC_IPV6` is empty when you do not set it. The `omnia-cli` command validates the IPv6 value on every run and stops when the value is not valid.

### Precedence

A module's own explicit endpoint setting overrides the exported value for that module only. For example, `pulp_server_hostname` and `pulp_server_ipv6` in `repo_manager_endpoint_config.yml` override the OIM name and IPv6 address for Repo Manager. Other modules still receive the values from `omnia.env`. Repo Manager builds its Pulp endpoint URLs from the OIM name unless you set `pulp_server_hostname`. Image Build Manager builds its S3 and registry endpoints from the OIM name.

## Related configuration

- [Repository Manager configuration](repo_manager_config.md)
- [Image Build configuration](image_build_manager_config.md)
- [Orchestrator configuration](orchestrator_config.md)
