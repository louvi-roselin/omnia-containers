
# network_spec.yml

This file defines the admin network, the optional InfiniBand network, and any
additional DHCP subnets. Orchestrator and Discovery stage independent copies
of this file in their respective project input directories.

## Location

```text
$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml
$OMNIA_DATA_PATH/discovery/input/$OMNIA_PROJECT_NAME/network_spec.yml
```

The Orchestrator data root is `$OMNIA_DATA_PATH/orchestrator`. Discovery
derives its input directory from
`$OMNIA_DATA_PATH/discovery`. Configure the Discovery copy for node discovery
and the Orchestrator copy for provisioning.

Discovery validates `network_spec.yml` against the same JSON schema used by
Orchestrator. While Discovery uses only `admin_network.ipv4_subnet` (or the deprecated
`subnet`) and `ib_network.subnet` for IP derivation (combining their first two
octets with the last two octets of each server's BMC address), all required
fields must be present to pass schema validation. Orchestrator consumes and validates the
remaining network fields from its own copy.

## Top-level structure

`network_spec.yml` contains a single top-level key, `Networks`, which is a
YAML list of network definitions.

Define exactly one `admin_network` entry and no more than one `ib_network`
entry. Although the schema represents these definitions as list items, the
runtime combines them into one network mapping; a later duplicate network type
would replace the earlier definition.

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      dns: []
      ntp_servers: []
      additional_subnets: []
```

Omit the `ib_network` list item when InfiniBand is not used. When it is present,
both `subnet` (or `ipv4_subnet`) and `netmask_bits` (or `ipv4_netmask_bits`)
must contain valid values for IPv4-only mode; an empty `ib_network` object
does not satisfy the schema.

Every subnet, including `ib_network.ipv4_subnet`, must be its canonical IPv4 network
address. Each router and DHCP
range must belong to its declared admin subnet, and ranges must be ordered.
Primary and additional admin subnets must be pairwise non-overlapping and must
not overlap the optional InfiniBand subnet. Configured DHCP ranges must also be
pairwise non-overlapping. The OIM admin address must be inside its primary
admin subnet and outside its DHCP range. A non-empty OIM BMC address must
differ from every OIM admin address and remain outside every configured DHCP
range.

## Admin Network Configuration Parameters
--8<-- "html/network_spec-admin_network.html"

### Deprecated field names

The admin network IPv4 fields use the `ipv4_` prefix, like the InfiniBand
network. Orchestrator accepts the old names for this release only.

| Deprecated name | Name to use |
| --- | --- |
| `subnet` | `ipv4_subnet` |
| `netmask_bits` | `ipv4_netmask_bits` |
| `primary_oim_admin_ip` | `primary_oim_admin_ipv4` |
| `primary_oim_bmc_ip` | `primary_oim_bmc_ipv4` |
| `router` | `ipv4_router` |
| `dynamic_range` | `ipv4_dynamic_range` |

The same renames apply to each `additional_subnets` entry (`subnet`,
`netmask_bits`, `router`, and `dynamic_range`). The list name
`additional_subnets` is unchanged.

When a file sets only an old name, validation passes and reports one warning
for each old name. When a file sets an old name and its new name with different
values, validation fails and names both fields. To migrate an existing file, see
[Configure Admin Network Dual-Stack](../../HowTo/orchestrator/configure_admin_network_dual_stack.md#migrate-existing-input-files).

### Address-family mode

`admin_addr_mode` selects the address families of the admin network.

- `ipv4-only` (default): Every `ipv6_*` field and `primary_oim_admin_ipv6` must
  be empty or absent, and `ADMIN_IPV6` must be empty in the PXE mapping file.
- `dual-stack`: `ipv6_subnet`, `ipv6_netmask_bits`, and `primary_oim_admin_ipv6`
  are required, and every node row in the PXE mapping file needs `ADMIN_IPV6`.
  Nodes still boot over IPv4.

For the provisioning flow, see
[Configure Admin Network Dual-Stack](../../HowTo/orchestrator/configure_admin_network_dual_stack.md).

## InfiniBand Network Configuration Parameters (optional)

The `ib_network` object defines subnet-level IB network parameters. All three
IPoIB addressing modes are supported: `dual-stack` (default), `ipv4-only`,
and `ipv6-only`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ipv4_subnet` | string | Yes, for IPv4-only or dual-stack | InfiniBand IPv4 network address (e.g., `192.168.0.0`). |
| `ipv4_netmask_bits` | string | Yes, when `ipv4_subnet` is set | IPv4 CIDR prefix length 1-32 (e.g., `"24"`). |
| `ipv6_subnet` | string | Required for dual-stack or ipv6-only | InfiniBand IPv6 network address (e.g., `fd00:1b::`). |
| `ipv6_netmask_bits` | string | Required when `ipv6_subnet` is set | IPv6 CIDR prefix length 1-128 (e.g., `"64"`). |
| `ib_addr_mode` | string | No | IPoIB addressing mode: `dual-stack`, `ipv6-only`, or `ipv4-only`. Default: `dual-stack`. When absent, dual-stack behavior applies if `ipv6_subnet` is set; set explicitly to `ipv4-only` to skip the IPv6 pipeline. In dual-stack mode, Slurm automatically uses the IPv6 address for NodeAddr when both IB_IPV4 and IB_IPV6 are present. |
| `dns` | list | No | DNS server addresses for the IB interface. |
| `subnet` | string | Legacy | Accepted as alias for `ipv4_subnet`. No migration required. |
| `netmask_bits` | string | Legacy | Accepted as alias for `ipv4_netmask_bits`. No migration required. |

See [Configure InfiniBand](../../HowTo/orchestrator/configure_infiniband.md)
for the full procedure including per-node address assignment in
`pxe_mapping_file.csv`.

## Additional Subnets Configuration Parameters (optional)
--8<-- "html/network_spec-additional_subnets.html"


## Usage examples

### Dual-stack admin network

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      admin_addr_mode: "dual-stack"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      ipv6_subnet: "fd00:40:7::"
      ipv6_netmask_bits: "64"
      primary_oim_admin_ipv6: "fd00:40:7::253"
      ipv6_router: ""
      dns: []
      ntp_servers: []
      additional_subnets: []
```

### Dual-stack (IPv4 + IPv6)

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      dns: []
      ntp_servers: []
      additional_subnets:
        - ipv4_subnet: "10.40.1.0"
          ipv4_netmask_bits: "24"
          ipv4_router: "10.40.1.1"
          ipv4_dynamic_range: "10.40.1.100-10.40.1.200"

  - ib_network:
      ipv4_subnet: "192.168.0.0"
      ipv4_netmask_bits: "24"
      ipv6_subnet: "fd00:1b::"
      ipv6_netmask_bits: "64"
      ib_addr_mode: "dual-stack"
      dns: []
```

### IPv6-only

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/network_spec.yml"
---
Networks:
  - admin_network:
      oim_nic_name: "eno1"
      ipv4_subnet: "172.16.107.0"
      ipv4_netmask_bits: "24"
      primary_oim_admin_ipv4: "172.16.107.254"
      primary_oim_bmc_ipv4: ""
      ipv4_router: "172.16.107.254"
      ipv4_dynamic_range: "172.16.107.201-172.16.107.250"
      dns: []
      ntp_servers: []
      additional_subnets: []

  - ib_network:
      ipv6_subnet: "fd00:1b::"
      ipv6_netmask_bits: "64"
      ib_addr_mode: "ipv6-only"
      dns: []
```

!!! note

    - The `ipv4_router` field is required and specifies the gateway IP address advertised to nodes through DHCP option 3 as their default gateway.
    - In connected deployments, set `ipv4_router` to the external rack gateway (such as a SONiC switch) which provides connectivity beyond the rack network.
    - In air-gapped deployments, set `ipv4_router` to the OIM's IP address if the OIM is acting as the rack gateway. If a dedicated router or gateway is available, specify its IP address instead.
    - Sample value: `172.16.107.254`. The schema requires `ipv4_router` (or the
      deprecated `router`); the runtime does not supply this value when it is
      omitted.
    - Every primary and additional `dynamic_range` must be contained within its
      subnet, must not overlap another configured DHCP range, and must not
      contain the OIM admin or BMC address. Orchestrator does not currently
      cross-check these DHCP pools against static `ADMIN_IPV4` values in the PXE
      mapping file, so reserve those addresses outside the pools.
    - When `ib_network` is configured, its `ipv4_subnet` (or legacy `subnet`)
      must not overlap an admin subnet. Its `ipv4_netmask_bits` value is applied
      independently to node InfiniBand interfaces and may differ from the
      admin-network prefix.

!!! info

    - [Network Topologies](../SupportMatrix/network_topologies.md) -- How topologies
      affect NIC and VLAN assignments.
    - [Nics](../SupportMatrix/nics.md) -- Supported NIC models.

