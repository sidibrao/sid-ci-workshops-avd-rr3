# SID L3LS EVPN Multi-Site AVD Lab

Build, deploy, and validate a two-site Arista leaf-spine EVPN/VXLAN lab using Arista AVD, Ansible, ANTA, and generated WAN/DCI configs.

This repo is a hands-on network automation lab for engineers who want to practice modern data center fabric design, source-of-truth driven configuration, EVPN gateway behavior, and repeatable validation.

## Business Case

Enterprise network teams need a safe way to test EVPN/VXLAN designs before touching production. This lab provides a reusable environment to:

- Model two independent L3 leaf-spine fabrics
- Extend EVPN between sites through a WAN/DCI path
- Practice AVD-based configuration generation
- Validate MLAG, BGP, EVPN, VLANs, VRFs, and endpoint connectivity
- Demonstrate operational troubleshooting after reload/reboot events

The result is a GitHub-ready reference lab that shows both design intent and validation evidence.

## Topology

![L3LS EVPN Home Lab Topology](images/l3ls-evpn-homelab-topology.png)

```text
Site 1 Fabric              WAN/DCI              Site 2 Fabric

s1-spine1/2
    |
s1-leaf1/2 ---- BR-WAN1 ---- BR-WAN2 ---- s2-leaf1/2
    |                                             |
s1-leaf3/4                                  s2-leaf3/4

EVPN gateway: s1-leaf2 <-> s2-leaf2
```

## What This Lab Covers

| Area | What Is Included |
|---|---|
| Fabric | Two L3 leaf-spine sites with spines and MLAG leaf pairs |
| Overlay | EVPN/VXLAN with Loopback0/Loopback1 addressing |
| Services | VLAN and VRF network services per site |
| WAN/DCI | BR-WAN1 and BR-WAN2 inter-site routed path |
| EVPN Gateway | Inter-site EVPN peering between WAN-connected leafs |
| Automation | Arista AVD, Ansible playbooks, Makefile workflow |
| Validation | ANTA validation workflow and summary report |

## Repository Map

| Path | Purpose |
|---|---|
| `global_vars/` | Global AVD fabric and connection variables |
| `sites/site_1/` | Site 1 inventory, fabric, services, and endpoint intent |
| `sites/site_2/` | Site 2 inventory, fabric, services, and endpoint intent |
| `extra_configs/` | WAN router inventory, variables, and generated configs |
| `scripts/build_wan.py` | Builds BR-WAN router configs from YAML |
| `playbooks/` | Build, deploy, validate, and lab prep playbooks |
| `docs/anta-validation-summary.md` | Latest validation summary |
| `images/` | Reference topology diagram |

## Current Verified State

| Function | Status |
|---|---|
| Site 1 underlay BGP | Working |
| Site 2 underlay BGP | Working |
| MLAG peer links and L3 peerings | Working |
| EVPN overlay | Working |
| WAN/DCI path | Working |
| EVPN gateway peering | Working |
| ANTA validation workflow | Integrated |

## Quick Start

Run from the repo root:

```bash
make build-site-1
make build-site-2
make build-wan
```

Review generated configs before deployment:

```bash
less sites/site_1/intended/configs/s1-leaf2.cfg
less sites/site_2/intended/configs/s2-leaf2.cfg
less extra_configs/BR-WAN1.cfg
less extra_configs/BR-WAN2.cfg
```

Deploy:

```bash
make deploy-site-1
make deploy-site-2
make preplab
```

Validate:

```bash
make validate-site-1
make validate-site-2
make validate-all
```

## Design Notes

- MLAG uses `Port-Channel7`, `Ethernet7/8`, VLAN `4093`, and VLAN `4094`.
- WAN/DCI uses routed links between `s1-leaf2`, `BR-WAN1`, `BR-WAN2`, and `s2-leaf2`.
- EVPN gateway peering is focused on `s1-leaf2` and `s2-leaf2`.
- BGP MD5 password mismatch after reboot was removed from the lab baseline to restore neighbor stability.

## Validation Focus

Use ANTA and operational checks to confirm:

- Underlay BGP neighbors are established
- MLAG is healthy
- EVPN peers are established
- VLAN/VRF services are generated as expected
- WAN/DCI reachability supports inter-site overlay behavior

## Lab Notice

This repository is intended for lab and learning environments. Review credentials, generated configs, and device-specific values before sharing outputs publicly.
