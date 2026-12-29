# Configure Admin Network Dual-Stack

## Overview

Orchestrator can provision nodes on a dual-stack admin network. In `dual-stack`
mode, every node still boots over IPv4. After the operating system starts,
each node receives the static IPv6 address that you declare for it in
`pxe_mapping_file.csv`.

The admin network mode is set by `admin_addr_mode` in `network_spec.yml`.
Orchestrator supports two values:

| Mode | Behavior |
|---|---|
| `ipv4-only` | Default. The admin network uses IPv4 only. All IPv6 fields must be empty. |
| `dual-stack` | Nodes boot over IPv4 and receive a declared IPv6 address after boot. |

`ipv6-only` is not supported for the admin network.

!!! note

    Orchestrator does not send Router Advertisements and does not provide
    DHCPv6 for the admin network. Each node receives its IPv6 address from
    `ADMIN_IPV6` and its IPv6 default route from `ipv6_router`.

## Prerequisites

- Set up the OIM as a dual-stack host. Set `SYSTEM_ADMIN_NIC_IPV6` in
  `omnia.env` and assign the address to the admin network interface before you
  run setup. For more information, see
  [Dual-stack (IPv6) settings](../../Reference/Configuration/omnia_env.md#dual-stack-ipv6-settings).
- Use the same IPv6 address for `primary_oim_admin_ipv6` in `network_spec.yml`
  that you use for `SYSTEM_ADMIN_NIC_IPV6`.
- Enable IPv6 forwarding on the OIM (`net.ipv6.conf.all.forwarding` set to
  `1`). The `validate` phase fails when forwarding is off, because IPv6
  connections from the nodes to the OIM container services (Pulp, OpenLDAP,
  registry, and MinIO) are dropped and the nodes silently use IPv4. For the
  fix, see
  [Orchestrator issues](../../Troubleshooting/orchestrator/orchestrator.md#dual-stack-admin-network-validation-errors).
- Configure the admin network switch and VLAN:
    - Enable RA guard on node-facing ports to block rogue Router
      Advertisements.
    - Enable DHCPv6 snooping on the admin VLAN.
    - Enable MLD snooping on the admin VLAN so that solicited-node multicast
      traffic reaches the nodes.
- Decide on the IPv6 default route for the nodes:
    - To let nodes reach IPv6 destinations outside the admin segment, set
      `ipv6_router` to the first-hop router. The value is a link-local address, or
      a global unicast or unique-local address inside `ipv6_subnet`.
    - To keep nodes on the admin segment only, leave `ipv6_router` empty. Nodes
      then reach only the OIM and other nodes on the admin network. IPv6
      destinations outside the segment, such as an external NTP server given
      by an IPv6 address, are not reachable.
- Size the OIM neighbor tables for the node count. On one admin segment, the
  OIM holds an IPv4 ARP entry and IPv6 neighbor entries (global, unique-local,
  and link-local) for each node. For a large cluster, set the
  `net.ipv4.neigh.default.gc_thresh1`, `gc_thresh2`, and `gc_thresh3` settings
  and the matching `net.ipv6.neigh.default` settings above the expected entry
  count, or split the admin network into smaller subnets. Orchestrator does not
  set these settings.
- Prepare the standard Orchestrator inputs described in
  [Provision Nodes](provision_nodes.md).

## How it works

1. During `validate`, Orchestrator checks `network_spec.yml` and
   `pxe_mapping_file.csv`. In `dual-stack` mode, every node row must have an
   `ADMIN_IPV6` value.
2. During `prepare`, Orchestrator deploys the OIM services. The OIM DNS service
   (CoreDNS) listens on the OIM IPv4 and IPv6 addresses and publishes an
   IPv6 address for each node that has `ADMIN_IPV6`.
3. During provisioning, Orchestrator removes `ip6=off` from the kernel command
   line in `dual-stack` mode. The node still boots over IPv4.
4. After the node starts, the `configure-admin-ipv6` cloud-init group runs. The
   group finds the admin interface, queries OpenCHAMI SMD for the IPv6 address
   registered for the node MAC address, and applies it with NetworkManager.

The cloud-init group configures each node as follows:

| Node state | NetworkManager configuration | IPv6 default route |
|---|---|---|
| SMD returns an IPv6 address inside `ipv6_subnet` | `ipv6.method manual` with the address and prefix length. SLAAC and privacy addresses are off. | `ipv6_router`, when set. None when empty. |
| SMD returns no IPv6 address for the node | `ipv6.method link-local`. The node receives no global or SLAAC address. | None |

The node keeps its IPv4 address. The cloud-init group changes only the IPv6
settings of the NetworkManager connection.

### Service names on the nodes

Nodes refer to OIM services by the OIM name instead of the admin IPv4 address.
The OIM name is `SYSTEM_OIM_HOSTNAME`, or else
`<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>`. In `dual-stack` mode, the nodes also:

- List the OIM IPv6 resolver.
- Synchronize chrony from `server <oim-name> iburst`. The OIM chrony allows the
  admin IPv6 prefix, and Orchestrator checks the reachability of each
  `ntp_servers` address for its address family.
- Use the OIM name in SSSD and `ldap.conf` with `lookup_family_order = ipv6_first`.

When `dns_enabled` is true, provisioning stops if the OIM name is not the name
that CoreDNS serves. For the error and the fix, see
[Orchestrator issues](../../Troubleshooting/orchestrator/orchestrator.md#dual-stack-admin-network-validation-errors).

In SSL connection mode, `/etc/openldap/ldap.conf` contains
`URI ldaps://<oim-name-or-ip>:636` in every address mode.

## Procedure

### Step 1: Configure the admin network in network_spec.yml

1. Open the Orchestrator copy of `network_spec.yml`:

    ```bash title="Run on: OIM"
    source /etc/profile.d/omnia-env.sh
    orchestrator_path="${OMNIA_DATA_PATH}/orchestrator"
    source "$OMNIA_DATA_PATH/activate-omnia.sh"
    vi "$orchestrator_path/input/$OMNIA_PROJECT_NAME/network_spec.yml"
    ```

2. Set `admin_addr_mode` to `dual-stack` and add the IPv6 fields:

    ```yaml title="File: network_spec.yml"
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

    The IPv6 fields follow these rules:

    | Field | Rule |
    |---|---|
    | `ipv6_subnet` | Required in `dual-stack`. Global unicast (`2000::/3`) or unique-local (`fc00::/7`). |
    | `ipv6_netmask_bits` | Required in `dual-stack`. A value from `64` to `120`. |
    | `primary_oim_admin_ipv6` | Required in `dual-stack`. Global unicast or unique-local, inside `ipv6_subnet`. |
    | `ipv6_router` | Optional. Link-local, or global unicast or unique-local inside `ipv6_subnet`. Must differ from `primary_oim_admin_ipv6`. Empty means on-link only. |

    In `ipv4-only` mode, leave every IPv6 field empty or remove it. Validation
    fails when an IPv6 field is set in `ipv4-only` mode.

3. Optional: add IPv6 DNS and NTP servers. The `dns` list accepts IPv4
   addresses and global unicast or unique-local IPv6 addresses. It does not
   accept hostnames. The `ntp_servers` list also accepts hostnames:

    ```yaml title="File: network_spec.yml"
          dns: ["172.16.107.1", "fd00:40:7::53"]
          ntp_servers:
            - { address: "172.16.107.80", type: "server" }
            - { address: "ntp.example.com", type: "pool" }
    ```

For the complete field list, see the
[Network Spec reference](../../Reference/Configuration/network_spec.md).

### Step 2: Add the ADMIN_IPV6 column values to the PXE mapping file

1. Open `pxe_mapping_file.csv`.
2. Use the canonical 14-column header. Keep every column, including the
   optional columns:

    ```text
    FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
    ```

3. Enter a unique `ADMIN_IPV6` value in every node row. `ADMIN_IPV6` is
   compulsory only when `admin_addr_mode` is `dual-stack` in `network_spec.yml`.
   Validation fails when a node row has no value in that mode:

    ```csv title="File: pxe_mapping_file.csv"
    FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
    slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,slurm-control-node1,xx:yy:zz:aa:bb:cc,172.16.107.52,xx:yy:zz:aa:bb:dd,172.17.107.52,,,,fd00:40:7::52,
    slurm_node_rhel_10_0_aarch64,grp1,ABCD34,ABFL82,slurm-node1,aa:bb:cc:dd:ee:ff,172.16.107.43,aa:bb:cc:dd:ee:gg,172.17.107.43,,,,fd00:40:7::43,
    ```

    Each `ADMIN_IPV6` value must meet these rules:

    - It is a global unicast or unique-local IPv6 address inside `ipv6_subnet`.
    - It is unique in the file and differs from `primary_oim_admin_ipv6` and
      from `ipv6_router`.
    - It is empty in `ipv4-only` mode.

4. Optional: enter the iDRAC IPv6 address in `BMC_IPV6`. Slurm hardware
   discovery reaches the iDRAC over `BMC_IPV6`. For more information, see
   [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md).

!!! note

    The old column names `ADMIN_IP` and `BMC_IP` are deprecated. Orchestrator
    accepts them in this release and reports a warning. For more information, see
    [Migrate existing input files](#migrate-existing-input-files).

### Step 3: Validate the inputs

Run the validation and precheck phases:

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run orchestrator --tags validate
    ./omnia.sh --run orchestrator --tags precheck
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
    ansible-playbook orchestrator.yml --tags validate
    ansible-playbook orchestrator.yml --tags precheck
    ```

Validation stops before any change when an input is invalid. Each error names
the field and the value. For the errors and their fixes, see
[Orchestrator issues](../../Troubleshooting/orchestrator/orchestrator.md#dual-stack-admin-network-validation-errors).

### Step 4: Provision the nodes

Prepare OpenCHAMI and provision the nodes. For the procedure, see
[Provision Nodes](provision_nodes.md) and
[Configure PXE Boot](configure_pxe_boot.md).

## Migrate existing input files

Orchestrator renames the admin network IPv4 fields and the IPv4 columns of the
PXE mapping file. The old names remain valid for one release.

| Old name | New name |
|---|---|
| `admin_network.subnet` | `ipv4_subnet` |
| `admin_network.netmask_bits` | `ipv4_netmask_bits` |
| `admin_network.primary_oim_admin_ip` | `primary_oim_admin_ipv4` |
| `admin_network.primary_oim_bmc_ip` | `primary_oim_bmc_ipv4` |
| `admin_network.router` | `ipv4_router` |
| `admin_network.dynamic_range` | `ipv4_dynamic_range` |
| `additional_subnets` entry `subnet`, `netmask_bits`, `router`, `dynamic_range` | `ipv4_subnet`, `ipv4_netmask_bits`, `ipv4_router`, `ipv4_dynamic_range` |
| `ADMIN_IP` column | `ADMIN_IPV4` |
| `BMC_IP` column | `BMC_IPV4` |

To migrate an existing deployment:

1. Rename each field in `network_spec.yml` as shown in the table. Keep the
   list name `additional_subnets`.
2. Replace the `ADMIN_IP` and `BMC_IP` headers in `pxe_mapping_file.csv` with
   `ADMIN_IPV4` and `BMC_IPV4`. Append the `ADMIN_IPV6` and `BMC_IPV6` columns
   at the end of the header.
3. Run the `validate` phase. The run reports no deprecation warnings when you
   use only the new names.

When an input sets an old name only, validation passes and reports a warning
for each old name. When an input sets an old name and the new name with
different values, validation fails and names both fields.

## Verification

1. On the OIM, confirm that the `validate` and `precheck` phases complete without
   errors.
2. On the OIM, confirm that DNS returns an IPv6 address for a node. Use the
   node hostname and the cluster domain:

    ```bash title="Run on: OIM"
    getent ahostsv6 <node-hostname>.<cluster-domain>
    ```

3. On a node, confirm that the admin interface holds the declared IPv6 address
   and the IPv4 address:

    ```bash title="Run on: Provisioned node"
    ip -6 addr show dev <admin-interface>
    ip -4 addr show dev <admin-interface>
    ```

4. On a node, confirm the NetworkManager method and the IPv6 default route:

    ```bash title="Run on: Provisioned node"
    nmcli -g ipv6.method,ipv6.addresses,ipv6.gateway connection show "<connection-name>"
    ip -6 route show default
    ```

    The method is `manual` for a node with an address. The default route is
    present only when you set `ipv6_router`.

5. On a node, check the cloud-init output for the result of the assignment:

    ```bash title="Run on: Provisioned node"
    grep -E "configure-admin-ipv6|Assigned|Setting link-local" /var/log/cloud-init-output.log
    ```

    A successful assignment logs `SUCCESS: Assigned <address>/<prefix> to <interface>`.
    A node without a registered IPv6 address logs `Setting link-local only`.

## Upgrade: OpenLDAP certificate

In `dual-stack` mode, the OpenLDAP server certificate carries the OIM name, the
OIM IPv4 address, and the OIM IPv6 address. Orchestrator never regenerates an
installed certificate. When an existing `ldapserver.crt` lacks one of these
identities, the deployment stops before any change. The message lists the
missing identities and the current SHA-256 fingerprint.

To continue:

1. Remove `ldapserver.crt` and `ldapserver.key` from
   `<OMNIA_DATA_PATH>/auth/tls_certs`, or move them aside.
2. Rerun Orchestrator. The rerun generates the full certificate, restarts
   `omnia_auth` when it is running, and prints the new fingerprint.
3. Refresh every holder of the old certificate. The run updates the OIM trust
   store. Rebuild or reprovision the node images and nodes that carry
   `/etc/openldap/certs/ldapserver.crt`, and update external LDAP clients.

IPv4-only deployments are not stopped.

## Limits of this release

- OpenLDAP remains reachable over IPv6 after you remove the IPv6 value until you
  remove the Podman IPv6 subnet. Orchestrator does not remove the subnet
  automatically. For the subnet, see
  [Dual-stack (IPv6) settings](../../Reference/Configuration/omnia_env.md#dual-stack-ipv6-settings).

## Next steps

- Review the [Network Spec reference](../../Reference/Configuration/network_spec.md).
- Review the [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md)
  reference.
- Configure [multi-subnet DHCP](configure_multi_subnet_dhcp.md) for routed
  admin subnets.

## Troubleshooting

For the validation errors that dual-stack introduces, see
[Orchestrator issues](../../Troubleshooting/orchestrator/orchestrator.md#dual-stack-admin-network-validation-errors).
