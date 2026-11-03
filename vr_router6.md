[//]: # ( vim: set wrap : )

# Router6

Router6 enables IPv6 packet forwarding on the Service Virtual Router. It is disabled by default. Enable it only when the Virtual Router should route IPv6 traffic between its networks.

Router6 configures kernel forwarding. It does not assign IPv6 addresses, add routes to client or upstream networks, configure Router Advertisements, filter traffic, or provide NAT66. Configure IPv6 addressing and routing in the Virtual Networks, VMs, and upstream network as required.

## Virtual Router Configuration

Set `ONEAPP_VNF_ROUTER6_ENABLED` to `YES` in the context of the Virtual Router:

```dosini
CONTEXT = [
  ...
  ONEAPP_VNF_ROUTER6_ENABLED = "YES",
  ...
]
```

IPv4 forwarding remains controlled separately by [Router4](vr_router4).

When enabled, Router6 sets `net.ipv6.conf.all.forwarding = 1` and writes `/etc/sysctl.d/98-Router6.conf`. It also sets `accept_ra = 2` on the Virtual Router NICs so they can accept Router Advertisements while forwarding is enabled. NICs marked as management receive a per-interface `forwarding = 0` setting.

IPv6 forwarding uses the Linux global forwarding switch; Router6 has no per-interface list like Router4. Enabling it allows forwarding between the Virtual Router's routed NICs. The appliance does not add firewall rules to restrict this traffic.

In a high-availability Virtual Router, the failover service starts Router6 on the active instance and stops it on the backup instance. Set the same context value for all instances.

## Context Configuration Attributes

| Parameter | Default | Description |
|:---|:---|:---|
| `ONEAPP_VNF_ROUTER6_ENABLED` | `NO` | Enable or disable IPv6 forwarding (`YES/NO`). |

## Verification

Run these commands on the active Virtual Router instance:

```shell
rc-service one-router6 status
sysctl net.ipv6.conf.all.forwarding
ip -6 route show
```

When enabled, the service should be started and `net.ipv6.conf.all.forwarding` should be `1`. Check that the required IPv6 routes exist on the Virtual Router and on the communicating VMs. To verify transit, send traffic from a VM on one network to a destination on another network through the Virtual Router; pinging the Virtual Router's own address does not test forwarding.

For high availability, see [IPv6 floating addresses](vr_keepalive#ipv6-floating-addresses). The DNS recursor can also listen and answer on IPv6; see [DNS](vr_dns#ipv6).
