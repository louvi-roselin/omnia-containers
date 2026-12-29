# Orchestrator issues

Start with the active project inputs and the phase that failed. Load the Omnia
environment before using any paths:

```bash title="Run on: OIM"
source /etc/profile.d/omnia-env.sh
orchestrator_path="${OMNIA_DATA_PATH}/orchestrator"
project_input="$orchestrator_path/input/$OMNIA_PROJECT_NAME"
project_output="$orchestrator_path/output/$OMNIA_PROJECT_NAME"
```

The main Ansible execution log is
`/var/log/omnia/orchestrator/orchestrator.log`. Generated status and inventory
files are under `$project_output`.

## Input or precheck failure

Run the phases separately so the failing contract is clear:

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run orchestrator --tags validate
    ./omnia.sh --run orchestrator --tags precheck
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
    ansible-playbook orchestrator.yml --tags validate
    ansible-playbook orchestrator.yml --tags precheck
    ```

Review the named file in `$project_input`. Common causes are an invalid PXE
mapping header, duplicate node identifiers, a missing referenced storage name,
or an image absent from Image Build Manager's successful `build_status.yml`.
Do not edit generated content under `$project_output` to correct an input
failure.

## Dual-stack admin network validation errors

Dual-stack validation runs in the `validate` phase and stops before any change.
Each error names the field and the value. Correct the file named in the error
in `$project_input`, and then rerun the `validate` phase.

### Errors in network_spec.yml

| Error text | Cause and fix |
| --- | --- |
| `network_spec: '<field>' is set but admin_addr_mode is 'ipv4-only'; IPv6 fields require admin_addr_mode 'dual-stack'.` | An IPv6 field has a value while the mode is `ipv4-only` or absent. Set `admin_addr_mode: "dual-stack"`, or empty the IPv6 fields. |
| `network_spec: '<field>' is required when admin_addr_mode is 'dual-stack'.` | `ipv6_subnet`, `ipv6_netmask_bits`, or `primary_oim_admin_ipv6` is empty. Enter a value for each field. |
| `network_spec: <field> '<value>' must be a global unicast (2000::/3) or unique-local (fc00::/7) IPv6 address.` | The address is not in an accepted class. Use an address from `2000::/3` or `fc00::/7`. |
| `network_spec: primary_oim_admin_ipv6 '<value>' is not within the admin IPv6 prefix <prefix>.` | The OIM address is outside `ipv6_subnet` and `ipv6_netmask_bits`. Correct the address or the prefix. |
| `network_spec: admin_network.ipv6_router '<value>' must be a link-local address or a global unicast or unique-local address inside <prefix>.` | The router address is not link-local and is outside the admin prefix. Correct the value, or leave `ipv6_router` empty for an on-link-only network. |
| `network_spec: admin_network.ipv6_router '<value>' equals primary_oim_admin_ipv6; the router must be a separate host.` | The router and the OIM use the same address. Enter the address of the first-hop router. |
| `network_spec: admin_network.dns[<index>] '<value>' must be an IPv4 address or a global unicast or unique-local IPv6 address. Hostnames are not accepted: CoreDNS forwarders and resolv.conf nameservers take addresses only.` | A `dns` entry is a hostname or an unaccepted address. Enter an IPv4 address or an accepted IPv6 address. |
| `network_spec: admin_network.ntp_servers[<index>].address '<value>' must be an IPv4 address, a global unicast or unique-local IPv6 address, or a hostname.` | An `ntp_servers` address has an unaccepted form. Correct the address. |
| `network_spec: <label>.<old> ('<old value>') and <label>.<new> ('<new value>') are both set with different values; set only <new>.` | A deprecated field and its new name are both set with different values. Remove the deprecated field. |

A deprecated field name is not an error. Validation passes and reports
`network_spec: <label>.<old> is deprecated; use <label>.<new>. The old name is accepted for this release only.`

### IPv6 forwarding is not enabled on the OIM

`The admin network is dual-stack but IPv6 forwarding is not enabled on the OIM (net.ipv6.conf.all.forwarding is not 1).`

IPv6 connections from the nodes to the OIM container services (Pulp, OpenLDAP,
registry, and MinIO) are dropped while IPv4 keeps working, so the nodes silently
use IPv4. Netavark enables forwarding when it creates a Podman bridge, not when
an IPv6 subnet is added to an existing bridge. To fix the issue, use one of
these options, and then rerun the `validate` phase:

- Stop the containers on the default Podman network and start them again, so
  that netavark recreates the bridge. Confirm the value afterward.
- Set the value and persist it in a file under `/etc/sysctl.d/`:

    ```bash title="Run on: OIM"
    sysctl -w net.ipv6.conf.all.forwarding=1
    ```

Forwarding stops the kernel from accepting Router Advertisements on interfaces
that have `accept_ra=1`. If the OIM learns its IPv6 default route from a Router
Advertisement, set `accept_ra=2` on that interface first.

### The OIM name differs from the name CoreDNS serves

`The OIM canonical name <name> (SYSTEM_OIM_HOSTNAME, else SYSTEM_HOSTNAME.SYSTEM_DOMAIN_NAME) differs from the name CoreDNS serves for the OIM, <cluster_name>.<cluster_domain>. Nodes would be configured with a name they cannot resolve.`

Provisioning stops when `dns_enabled` is true and the name that nodes use for the
OIM is not the name that CoreDNS serves. To fix the issue, make
`SYSTEM_OIM_HOSTNAME` equal to `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>` in
`omnia.env`. Omnia derives this value, so normally do not set it. Then rerun
Orchestrator.

### The OpenLDAP certificate lacks a required identity

`The existing OpenLDAP TLS certificate <path>/ldapserver.crt does not carry every required identity. Missing: <identities>.`

The error also shows the current SHA-256 fingerprint. A dual-stack OpenLDAP
certificate carries the OIM name, the OIM IPv4 address, and the OIM IPv6 address.
Orchestrator does not regenerate an installed certificate, so the run stops
before it makes any change. To fix the issue:

1. Remove `ldapserver.crt` and `ldapserver.key` from
   `<OMNIA_DATA_PATH>/auth/tls_certs`. Keep a copy if you need one.
2. Rerun Orchestrator. The rerun generates a certificate with the full set of
   identities and prints the new fingerprint.
3. Refresh every holder of the previous certificate: node images, provisioned
   nodes that carry `/etc/openldap/certs/ldapserver.crt`, and external LDAP
   clients. The run updates the OIM trust store.

IPv4-only deployments are not stopped, because only the IPv4 address is required.

### Errors in pxe_mapping_file.csv

| Error text | Cause and fix |
| --- | --- |
| `orchestrator_config: admin_addr_mode is 'dual-stack', so every mapping row needs ADMIN_IPV6; it is empty for <rows>.` | The listed rows have no `ADMIN_IPV6` value. Enter a unique address for each row. |
| `orchestrator_config: Mapping row <row> has ADMIN_IPV6 set but admin_addr_mode is 'ipv4-only'; ADMIN_IPV6 requires 'dual-stack'.` | The mode is `ipv4-only`. Set `admin_addr_mode` to `dual-stack`, or empty the `ADMIN_IPV6` column. |
| `orchestrator_config: <field> '<value>' at mapping row <row> is not a valid IPv6 address.` | The value is not an IPv6 address. Correct the address. |
| `orchestrator_config: ADMIN_IPV6 '<value>' at mapping row <row> is not a global unicast or unique-local IPv6 address.` | The address class is not accepted. Use `2000::/3` or `fc00::/7`. |
| `orchestrator_config: ADMIN_IPV6 '<value>' at mapping row <row> is not within the approved admin IPv6 prefix <prefix>.` | The address is outside `ipv6_subnet`. Use an address inside the prefix. |
| `orchestrator_config: ADMIN_IPV6 '<value>' at mapping row <row> equals the OIM admin IPv6 '<address>'; node addresses must differ from the OIM address.` | The node uses the OIM address. Assign a different address. |
| `orchestrator_config: ADMIN_IPV6 '<value>' at mapping row <row> equals admin_network.ipv6_router; the node needs its own address.` | The node uses the router address. Assign a different address. |
| `orchestrator_config: BMC_IPV6 '<value>' at mapping row <row> is not a global unicast or unique-local IPv6 address.` | The iDRAC address class is not accepted. Use `2000::/3` or `fc00::/7`. |
| `orchestrator_config: BMC_IPV6 '<value>' at mapping row <row> equals <other>; the iDRAC needs its own address.` | The iDRAC address equals the OIM or router address. Assign a different address. |
| `orchestrator_config: Duplicate <field>(s) in mapping file: <values>` | An IPv6 address appears twice, including across `ADMIN_IPV6`, `BMC_IPV6`, and `IB_IPV6`. Make each address unique. |
| `orchestrator_config: Mapping file '<path>' has <count> column(s) and does not match any accepted header format; missing columns: <columns>. Accepted formats: <header without InfiniBand> (without InfiniBand) or <header with InfiniBand> (with InfiniBand).` | The header does not match an accepted format. Use the canonical header from the [PXE mapping file](../../Reference/SampleFiles/pxe_mapping_file.md) reference. The message lists the legacy `ADMIN_IP` and `BMC_IP` names in the first format. |
| `pxe_mapping_file.csv has both <old> and <new>. Use only the new column name (<new>); the old name is deprecated.` | The header contains a deprecated column and its new name. Remove the deprecated column. |

A deprecated column name is not an error. Validation passes and reports
`pxe_mapping_file.csv uses deprecated column names: <old> (use <new>). The old names are accepted for this release only.`

A row that has `BMC_IPV6` and no `BMC_IPV4` produces the following warning. The
row remains in the mapping.

`pxe_mapping_file.csv row <row> (<hostname>) has BMC_IPV6 but no BMC_IPV4: only the PXE boot utility and the Slurm hardware discovery target this iDRAC; it is left out of bmc_group_data.csv.`

`BMC_IPV4` and `BMC_IPV6` are both optional. Validation does not require a row to
have either one.

## Provisioning or PXE failure

1. Review the mapping selected by `pxe_mapping_file_path` in
   `orchestrator_config.yml`.
2. Check OpenCHAMI and DHCP services on the OIM:

    ```bash title="Run on: OIM"
    systemctl status openchami.target --no-pager
    systemctl list-dependencies openchami.target --plain
    podman logs --tail 100 coresmd-coredhcp
    ```

3. Review the generated result files:

    ```bash title="Run on: OIM"
    cat "$project_output/provisioning_report.yml"
    cat "$project_output/pxeboot_status.yml"
    cat "$project_output/failed_nodes.json"
    ```

4. Use `failure_stage` to distinguish an iDRAC PXE operation from the later
   node-registration wait. See [Provisioning Issues](provisioning.md) and
   [OpenCHAMI Issues](openchami.md).

## Slurm failure

Run diagnostics on the Slurm controller, not on the OIM:

```bash title="Run on: Slurm controller"
systemctl status munge slurmctld slurmdbd mariadb --no-pager
sinfo -Nel
journalctl -u slurmctld -b -n 200 --no-pager
```

On an affected compute node, check `slurmd`, Munge, shared mounts, and
cloud-init. See [Slurm Issues](slurm.md) for targeted recovery procedures.

## Kubernetes failure

Run cluster diagnostics on the first Kubernetes control-plane node:

```bash title="Run on: first Kubernetes control-plane node"
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
```

Describe the first failing node, pod, PVC, or service before restarting it.
See [Kubernetes Issues](kubernetes.md).

## Authentication failure

OpenLDAP runs as the `omnia_auth` Quadlet service on the OIM; there is no
OIM-hosted `slapd` service to manage directly:

```bash title="Run on: OIM"
systemctl status omnia_auth --no-pager
podman logs --tail 100 omnia_auth
```

The LDAP base is derived from `SYSTEM_DOMAIN_NAME`. On clients, verify SSSD and
the generated search base rather than using a fixed example DN. See
[Authentication Issues](authentication.md).

## Storage failure

Use the mount selected by `nfs_storage_name` or `vast_storage_name` in the
active `omnia_config.yml`; a storage entry that is merely present in
`storage_config.yml` is not necessarily selected.

```bash title="Run on: affected host"
findmnt -t nfs,nfs4
systemctl status nfs-client.target --no-pager
```

If the OIM itself exports the selected share, also inspect `exportfs -v` and
`nfs-server`. For an external appliance, perform those server-side checks
through its supported administration interface. See
[Configure Storage](../../HowTo/orchestrator/configure_storage.md).

## Related topics

- [Configure PXE Boot](../../HowTo/orchestrator/configure_pxe_boot.md)
- [Deploy Slurm](../../HowTo/orchestrator/deploy_slurm.md)
- [Deploy Kubernetes](../../HowTo/orchestrator/deploy_kubernetes.md)
- [Configure InfiniBand](../../HowTo/orchestrator/configure_infiniband.md)
- [Configure Cluster DNS](../../HowTo/orchestrator/configure_cluster_dns.md)
