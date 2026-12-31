---
hide:
  - navigation
  - toc
  - path
---

<div class="intro" markdown>

# Bryce's Homelab

Technical projects in Windows Server, virtualization, networking, and web hosting. Each write-up documents the design, the configuration, and the technical decisions.

</div>

## Projects

<div class="work" markdown>

<div class="work__item" markdown>
<div class="art art--lab"></div>

### [Windows lab](LAB/Windows/index.md)

A segmented Hyper-V network with an OPNsense perimeter firewall and a Windows Server domain controller.

<p class="tech">Hyper-V, OPNsense, AD DS, DNS, DHCP</p>

</div>

<div class="work__item" markdown>
<div class="art art--mesh"></div>

### [Linksys WHW01 mesh](projects/linksys-whw01-mesh.md)

Three end-of-life access points, rebuilt with OpenWrt as an encrypted wireless mesh with client roaming.

<p class="tech">OpenWrt, 802.11s, WPA3, 802.11r</p>

</div>

<div class="work__item" markdown>
<div class="art art--wordpress"></div>

### [WordPress on Windows Server](projects/wordpress-windows-server.md)

A deployment guide for WordPress on IIS, with PHP through FastCGI and a local MySQL database.

<p class="tech">IIS, PHP, MySQL, FastCGI</p>

</div>

</div>

## Technical skills

<div class="skills" markdown>

| Area | Work shown | Project |
| --- | --- | --- |
| Windows Server | Active Directory forest and domain, DNS zones, DHCP scope and options, IIS role | [Domain controller](LAB/Windows/Installing-DomainController.md), [WordPress](projects/wordpress-windows-server.md) |
| Virtualization | Hyper-V virtual machines, external and private virtual switches | [Hyper-V setup](LAB/Windows/HyperV-Environment-Setup.md) |
| Networking | WAN and LAN segmentation, IP addressing, 802.11s mesh backhaul, 802.11r roaming | [OPNsense](LAB/Windows/Installing-OPNsense.md), [Mesh](projects/linksys-whw01-mesh.md) |
| Security | Perimeter firewall placement, network isolation, WPA3-SAE encryption | [OPNsense](LAB/Windows/Installing-OPNsense.md), [Mesh](projects/linksys-whw01-mesh.md) |
| Web and database | PHP and MySQL installation on Windows, database schema and privileges | [WordPress](projects/wordpress-windows-server.md) |

</div>
