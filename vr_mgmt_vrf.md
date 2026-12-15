[//]: # ( vim: set wrap : )

# Management VRF

Management VRF separates the routing of the Virtual Router's management interfaces from the interfaces used for VM traffic. Management interfaces use a dedicated routing table, so their default gateway can coexist with a gateway on a service or public interface.

> [!IMPORTANT]
> This module is enabled by default in appliance images that include Management VRF. Without a NIC marked as management, the module does nothing.

## Virtual Router Configuration

Mark the management NIC in the Virtual Router definition with `VROUTER_MANAGEMENT="YES"`. For example:

```dosini
NIC = [ NETWORK = "management", VROUTER_MANAGEMENT = "YES" ]
NIC = [ NETWORK = "service", VROUTER_MANAGEMENT = "NO" ]
NIC = [ NETWORK = "private", VROUTER_MANAGEMENT = "NO" ]
```

OpenNebula passes this setting to the VM context as `ETH<n>_VROUTER_MANAGEMENT`, where `<n>` is the NIC index. In this example, `eth0` is the management interface. If several NICs are marked as management, they join the same VRF.

Configure network addresses, masks and gateways in the corresponding Virtual Networks. For example:

| Interface | Network                | Gateway      | Routing Table |
|:----------|:-----------------------|:-------------|:--------------|
| `eth0`    | Management: `10.10.0.0/22`   | `10.10.0.1`  | `1000`        |
| `eth1`    | Service: `172.20.0.0/24`   | `172.20.0.1` | `main`        |
| `eth2`    | Private: `192.168.100.0/24`| none         | `main`        |

The gateway addresses must belong to reachable routers on these networks. Management VRF does not configure the upstream routers.

Keep network contextualization enabled in the associated VM template. The module can be enabled explicitly with:

```dosini
CONTEXT = [
  ...
  NETWORK = "YES",
  ONEAPP_VNF_MGMT_VRF_ENABLED = "YES",
  ...
]
```

## Routing Behavior

The management interfaces join the VRF device `mgmt`, which uses routing table `1000`. Their connected routes, configured default gateways and supported static IPv4 routes are placed in this table. Other interfaces remain in the main routing table; the module also attempts to restore their missing default routes.

The module restores context-defined static IPv6 addresses and IPv6 default gateways on the management interfaces after moving them into the VRF.

Management VRF also enables `tcp_l3mdev_accept` and `udp_l3mdev_accept`, allowing listeners in the default VRF, such as SSH, to accept connections arriving on management interfaces. This does not automatically route outgoing connections from those applications through the management VRF.

### Static Routes

Set `ROUTES` on the management Virtual Network, for example:

```dosini
ROUTES = "198.51.100.123/32 via 10.10.0.1"
```

OpenNebula generates the corresponding `ETH<n>_ROUTES` value in the VM context. With network contextualization enabled, configure this through the network settings rather than manually overriding `ETH<n>_ROUTES` in `CONTEXT`.

The module supports comma-separated IPv4 entries in the form `<destination> via <gateway>`. The destination can include a prefix length. Unsupported entries are logged and skipped.

For the example above, the route is installed in table `1000`:

```shell
$ ip route show table 1000 exact 198.51.100.123/32
198.51.100.123 via 10.10.0.1 dev eth0
```

### OneGate Connectivity

The VRouter uses a policy rule with priority `100` to look up locally initiated TCP traffic to the OneGate address and port in routing table `1000`. For example, with `ONEGATE_ENDPOINT="http://10.100.100.1:5030"`, the rule matches TCP traffic to `10.100.100.1` on destination port `5030`. SSH replies to a client at the same address follow their usual route.

The endpoint can contain an IPv4 address, an IPv6 address, or a hostname. At service startup, the VRouter resolves a hostname through the management VRF first. If that lookup returns no addresses, it retries through the default VRF.

If the endpoint is directly connected in the main table and the management table offers only a default route, the VRouter keeps the directly connected route. When a policy rule is installed and table `1000` has no matching route, lookup continues in the main table. An unreachable gateway on a matching route does not trigger this fallback.

## Disabling Management VRF

To disable the module, set the following in the VM template context:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_MGMT_VRF_ENABLED = "NO",
  ...
]
```

For an existing VM, update its context and apply re-contextualization through OpenNebula. Changing the source VM template alone does not update a running VM.

Disabling the module stops and disables `one-mgmt-vrf`, removes the VRF and its OneGate policy rule, and releases the management interfaces. The module restores their context-defined static IPv6 addresses and supported static IPv4 routes, and attempts to restore missing default routes in the main table.

Without separate routing tables, all interfaces share the main table again. Gateway selection follows the installed routes and their metrics; disabling the VRF does not preserve separate management and service routing domains.

## Verification

Run these commands inside the Virtual Router VM:

```shell
rc-service one-mgmt-vrf status
ip -d link show mgmt
ip link show master mgmt
ip route show table main
ip route show table 1000
ip rule show
```

With the example configuration, table `1000` should contain the management default route through `10.10.0.1`, and the main table should contain the service default route through `172.20.0.1`.

To check which route a local TCP connection to the example OneGate endpoint would use, include its destination port in the lookup.

```shell
ip route get 10.100.100.1 ipproto tcp dport 5030
```

For IPv6, use `ip -6 route show table 1000` and `ip -6 rule show`.

Logs are available in `/var/log/one-appliance/one-mgmt-vrf.log`. If the module is disabled, an absent `mgmt` device and an empty or absent table `1000` are expected.

## Context Configuration Attributes

| Parameter                     | Default | Description |
|:------------------------------|:--------|:------------|
| `ONEAPP_VNF_MGMT_VRF_ENABLED` | `YES`   | Enable/Disable Management VRF (`YES/NO`). Applies to NICs marked with `VROUTER_MANAGEMENT="YES"`. |

The VRF name (`mgmt`), routing table (`1000`) and OneGate rule preference (`100`) are fixed and cannot be changed through context.
