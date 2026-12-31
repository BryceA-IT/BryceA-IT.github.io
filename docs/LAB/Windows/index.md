# Windows Lab Overview

This documentation describes a lab-scale Windows infrastructure deployed on Hyper-V. It is designed to demonstrate network segmentation, firewall management, and Active Directory domain services in a professional lab environment.

<div class="flow" role="img" aria-label="Data path: the internet connects to vSwitch-WAN, then OPNsense, then vSwitch-Prod, then the domain controller LAB-DC01.">
<div class="flow__node"><b>Internet</b><span>Host physical NIC</span></div>
<div class="flow__link"></div>
<div class="flow__node"><b>vSwitch-WAN</b><span>External switch</span></div>
<div class="flow__link"></div>
<div class="flow__node flow__node--key"><b>OPNsense</b><span>10.0.0.1</span></div>
<div class="flow__link"></div>
<div class="flow__node"><b>vSwitch-Prod</b><span>Private switch, 10.0.0.0/24</span></div>
<div class="flow__link"></div>
<div class="flow__node flow__node--key"><b>LAB-DC01</b><span>10.0.0.10</span></div>
</div>

## Objectives

- Build a Hyper-V lab with separate WAN and production network segments.
- Deploy OPNsense as the perimeter firewall and gateway.
- Deploy a Windows Server Domain Controller with Active Directory, DNS, and DHCP.

## Lab scope

- Hyper-V virtual switch configuration
- OPNsense firewall installation and LAN/WAN setup
- Windows Server domain controller installation, promotion, and service configuration

## Documentation

- [Hyper-V Environment Setup](HyperV-Environment-Setup.md)
- [Installing OPNsense](Installing-OPNsense.md)
- [Installing Domain Controller](Installing-DomainController.md)

## Summary

This lab is intended to demonstrate foundational Windows infrastructure skills, including network segmentation, secure firewall placement, and centralized identity and service management.
