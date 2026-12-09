# Observe-traffic-flow-routed-network
A Cisco Packet Tracer lab on a small company network (XYZ LLC). One Edge router connects three departments, each on its own subnet, and links out to the web server through an ISP. I get an address on each PC, then send pings and watch the traffic in Simulation mode. The screenshots are numbered **01 to 05** in the order I did the lab.
# Packet Tracer: Observe Traffic Flow in a Routed Network

A Cisco Packet Tracer lab on a small company network (XYZ LLC). One Edge router connects three departments, each on its own subnet, and links out to the web server through an ISP. I get an address on each PC, then send pings and watch the traffic in Simulation mode. The screenshots are numbered **01 to 05** in the order I did the lab (2 Dec 2026).

## The network

```
                       Web Server (209.165.200.112)
                              |
                             ISP
                              |
                        Edge router
             ____________/    |    \____________
      Accounting switch  Finance switch   Sales switch
        Accounting 1/2    Finance 1/2       Sales 1/2
```

| Department | Subnet | Gateway (Edge router) |
|---|---|---|
| Finance | 192.168.2.0/24 | 192.168.2.1 |
| Sales | 192.168.3.0/24 | 192.168.3.1 |

Each department switch has its own cable to the Edge router, so traffic between departments has to go through the router.

## Screenshots

| # | File | What it shows |
|---|---|---|
| 01 | `01-topology-xyz-llc-edge-router-three-departments.png` | Full topology: Edge router, three switches, six PCs, ISP and web server |
| 02 | `02-finance1-ipconfig-renew-192-168-2-2.png` | Finance 1 `ipconfig /renew`: 192.168.2.2, gateway 192.168.2.1 |
| 03 | `03-finance2-ipconfig-renew-192-168-2-3.png` | Finance 2 `ipconfig /renew`: 192.168.2.3, gateway 192.168.2.1 |
| 04 | `04-sales1-arp-a-and-ipconfig-renew-192-168-3-2.png` | Sales 1: empty ARP table (`arp -a`), then `ipconfig /renew`: 192.168.3.2, gateway 192.168.3.1 |
| 05 | `05-sales2-pings-ipconfig-renew-and-web-server-test.png` | Sales 2 in Simulation mode: `ipconfig /renew` gives 192.168.3.3, then pings to 192.168.1.7, 192.168.3.2 and the web server |

## Results from Sales 2 (screenshot 05)

| Ping to | Result |
|---|---|
| 192.168.1.7 | 4 sent, 4 received, 0% loss |
| 192.168.3.2 (Sales 1) | 4 sent, 4 received, 0% loss |
| 209.165.200.112 (web server) | 4 sent, 1 received, **75% loss**: the first three requests timed out |

The Simulation panel was filtered to ARP and ICMP, so the events show the ARP requests and ping packets moving between devices.

In screenshot 04 I mistyped two commands (`arp-a` and `ipconfig/renew`). Packet Tracer answered "Invalid Command" and I retyped them correctly.

## What I learned

- Every department has its own subnet and its own gateway, and the gateway is the Edge router's address on that subnet.
- `ipconfig /renew` on each PC gave it an address, mask and gateway for its department.
- The ARP table starts empty (`arp -a` showed no entries) and fills in as devices talk to each other.
- The first pings to a remote destination can time out while the network learns the path, so a 75% loss on the first test is not the same as a broken link.

## Skills practised

Reading IP configuration, `ipconfig /renew`, `arp -a`, ping, Packet Tracer Simulation mode and event filters, understanding subnets and default gateways in a routed network.
