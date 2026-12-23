# Homelab

I'm Daniel Green. I work in IT, and this is where I write up what I build at home: what I set up, what broke, and how I fixed it.

## What's running

- **Virtualization:** a Proxmox server, with Ubuntu VMs built from a Terraform module
- **Configuration:** Ansible, which currently manages part of my Docker host
- **Network:** a hardened MikroTik CRS326 switch, Pi-hole for DNS filtering, and Tailscale for remote access
- **Monitoring:** Prometheus, Grafana and Alertmanager with alerts to my phone, Uptime Kuma, and a dead-man's switch that emails me if monitoring goes quiet
- **Power and backups:** automatic shutdown on UPS battery, and encrypted nightly laptop backups

## Write-ups

- [Hardening a MikroTik CRS326 switch](crs326-hardening.md): locking down management access, and recovering after one missing character deleted every IPv4 address
- [A clean Terraform plan that built a broken VM](terraform-vm-module.md): moving VMs into a module without rebuilding them, and the cloud-init bug that locked me out
- [The missing disk my Ansible playbook wouldn't have caught](ansible-docker-host.md): moving a hand-built server into Ansible, and the mount option that hid a missing backup disk

## What I'm building next

A firewall, with separate VLANs for management, servers and everything else.

## About this repo

The code and configs behind this are in private repos, because they describe my home network. Addresses, usernames and keys in the write-ups are replaced with placeholders.

[LinkedIn](https://www.linkedin.com/in/daniel-green-technology)
