# Enterprise Network Automation Framework

Multi-vendor network automation framework designed for high-density, large-scale convention and event center infrastructure.

## Architecture & Features
* **Multi-Vendor Support:** Abstracts and standardizes configurations across Cisco IOS-XE, Juniper Junos, and Brocade FastIron/Extreme NOS.
* **Idempotent Operations:** Safe, repeatable execution designed for rapid turnarounds during high-frequency venue changeovers and event deployments.
* **Automated Auditing & Backups:** Scheduled backup routines enforcing disaster recovery readiness and configuration drift detection.

## Project Structure
```text
.
├── ansible.cfg                        # Enterprise-optimized configuration
├── inventory/
│   └── production.yml                 # Grouped multi-vendor inventory
├── group_vars/
│   ├── all.yml                        # Global network parameters (NTP, DNS, SNMP)
│   ├── cisco_ios.yml                  # Cisco-specific credentials & parameters
│   └── juniper_junos.yml              # Juniper-specific credentials & parameters
├── playbooks/
│   ├── site.yml                       # Main orchestrator playbook
│   ├── deploy_event_vlans.yml         # Dynamic VLAN provisioning for events
│   ├── backup_configs.yml             # Automated config backups & auditing
│   └── compliance_audit.yml           # Port security & baseline hardening
└── roles/
    ├── network_backup/
    │   └── tasks/
    │       └── main.yml
    ├── event_vlan_provisioning/
    │   └── tasks/
    │       └── main.yml
    │   └── templates/
    │       ├── cisco_vlan.j2
    │       └── junos_vlan.j2
    └── baseline_hardening/
        └── tasks/
            └── main.yml
```

## Quick Start
```bash
# Execute configuration backup across all inventory devices
ansible-playbook playbooks/backup_configs.yml

# Provision high-density event VLANs
ansible-playbook playbooks/deploy_event_vlans.yml -e "event_vlan_id=3050 event_vlan_name=EXHIBITOR-HIGH-DENSITY"
```
