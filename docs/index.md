---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>
<div markdown>

# Bryce's Homelab

I build and document infrastructure at home: Windows Server, virtualization, firewalls, and wireless networks. Each project shows the configuration, the reasons for it, and its limits.

[See the projects](projects/index.md){ .md-button .md-button--primary }
[Open the Windows lab](LAB/Windows/index.md){ .md-button }

</div>
<div class="rack"> <div class="rack__unit"><i></i><div><b>OPNsense</b><span>Perimeter firewall and gateway</span></div><code>10.0.0.1</code></div> <div class="rack__unit"><i></i><div><b>LAB-DC01</b><span>Active Directory, DNS, DHCP</span></div><code>10.0.0.10</code></div> <div class="rack__unit rack__unit--web"><i></i><div><b>WordPress server</b><span>IIS, PHP, MySQL</span></div><code>Windows Server</code></div> <div class="rack__unit rack__unit--mesh"><i></i><div><b>node-1, node-2, node-3</b><span>Encrypted 802.11s mesh</span></div><code>OpenWrt</code></div></div>
</div>

## Projects

<div class="grid cards" markdown>

-   :material-web:{ .lg .middle } **WordPress on Windows Server**

    ---

    A WordPress stack on IIS with PHP through FastCGI and a local MySQL database. The guide includes 27 screenshots.

    `IIS` `PHP` `MySQL` `FastCGI`

    [:octicons-arrow-right-24: Read the guide](projects/wordpress-windows-server.md)

-   :material-access-point-network:{ .lg .middle } **Linksys WHW01 mesh**

    ---

    Three end-of-life access points, reclaimed with OpenWrt and connected through an encrypted 802.11s mesh.

    `OpenWrt` `802.11s` `WPA3` `802.11r`

    [:octicons-arrow-right-24: Read the project](projects/linksys-whw01-mesh.md)

-   :material-server-security:{ .lg .middle } **Windows lab**

    ---

    A segmented Hyper-V lab with an OPNsense perimeter firewall and a Windows Server domain controller.

    `Hyper-V` `OPNsense` `AD DS` `DNS` `DHCP`

    [:octicons-arrow-right-24: Open the lab](LAB/Windows/index.md)

</div>

## Skills shown here

| Area | Work on this site |
| --- | --- |
| Windows Server | Role installation, Active Directory, DNS, DHCP, IIS |
| Web and database | PHP through FastCGI, MySQL accounts and schemas, WordPress |
| Networking | WAN and LAN segmentation, 802.11s mesh, client roaming, IP planning |
| Security | Firewall placement, WPA3, least-privilege accounts, file permissions |

Found an error? Open an [issue on GitHub](https://github.com/BryceA-IT/BryceA-IT.github.io/issues).
