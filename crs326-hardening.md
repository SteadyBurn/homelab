# Hardening a MikroTik CRS326 switch

**Short version:** I gave the switch a management address, cut remote access down to SSH and WinBox, and put its config in Git. Along the way, one missing equals sign deleted every IPv4 address on the switch. I got back in over IPv6 link-local, and I use Safe Mode now.

My home lab network runs through a MikroTik CRS326-24G-2S+RM, a 24-port gigabit switch with two SFP+ ports, on RouterOS 7. It was passing traffic fine as a plain switch, but I couldn't manage it from my network. It still had its factory address, the default `admin` account, and services I'd never use turned on.

I wanted three things out of this:

- Reliable management access from my network
- As few exposed services as possible
- A config in Git that I could review and track over time

> Addresses, usernames and keys are replaced with placeholders. `192.168.88.1` is MikroTik's published factory default, so I left it in.

## Getting in

The switch only answered on its factory subnet. I first gave the laptop I was working from a temporary address on that subnet, but pings got no reply. That laptop was on Wi-Fi, so it wasn't on the same link as the switch. Rather than change the network settings on a wired laptop, I SSH'd into it and connected to the switch over IPv6 link-local:

```bash
ssh admin@fe80::<switch-link-local>%<interface>
```

With IPv6 enabled on both ends (RouterOS 7 has it on by default), every interface gets a link-local address on its own, so this needs no IPv4 setup. The `%<interface>` part is required, because a link-local address only means something on one link. I left that session open, and it's what got me back in later.

## Management address

The switch got a static address on the bridge, a default route through my gateway, and DNS.

```
/ip address add address=<MGMT-IP>/24 interface=bridge comment="mgmt"
/ip route add dst-address=0.0.0.0/0 gateway=<GATEWAY-IP>
/ip dns set servers=<GATEWAY-IP>
```

DNS points at the gateway instead of my Pi-hole. The Pi-hole is a container on a server that connects through this switch, and I didn't want the switch depending on something it carries.

With the new address working, I could reach the switch directly from the Wi-Fi laptop and opened a second session that way.

## What broke

Next I removed the factory address. I typed this:

```
/ip address remove [find address"192.168.88.1/24"]
```

The equals sign after `address` is missing. RouterOS accepted the command, but the filter didn't match what I intended. `find` returned **every** address, so `remove` deleted the new management address along with the old one, and the Wi-Fi laptop's session dropped.

What I meant to type:

```
/ip address remove [find address="192.168.88.1/24"]
```

I didn't have Safe Mode on for this step, so nothing rolled back.

## How I got back in

The link-local session from the start was still open. It never depended on IPv4, so losing every IPv4 address didn't affect it. I added the management address back from there:

```
/ip address add address=<MGMT-IP>/24 interface=bridge comment="mgmt"
```

I didn't need to touch the default route. It was never deleted. It went inactive when its gateway became unreachable and came back by itself once the address was back.

## Hardening

**Time.** The CRS326 has no battery-backed clock, so it starts up on the last time it saved. Mine was two months behind. I set the time zone and turned on NTP, because logs with the wrong time aren't much use.

```
/system clock set time-zone-autodetect=no time-zone-name=America/Chicago
/system ntp client set enabled=yes servers=time.cloudflare.com,pool.ntp.org
```

For the rest of the hardening, I used Safe Mode. `Ctrl+X` in the RouterOS terminal turns it on. If the session drops, the switch undoes every change made since. Pressing `Ctrl+X` again keeps them.

**Fewer services.** I turned off everything I don't use and limited the rest to my LAN:

```
/ip service disable telnet,ftp,www,api,api-ssl,reverse-proxy
/ip service set ssh,winbox address=<LAN-SUBNET>,fe80::/10
/ip ssh set strong-crypto=yes
/tool mac-server set allowed-interface-list=none
/tool bandwidth-server set enabled=no
```

- Only SSH and WinBox are left. Allowing `fe80::/10` keeps the link-local path that got me back in.
- `www-ssl` was already off. `reverse-proxy` is a newer RouterOS service that listens on 443 and is on by default. Older versions don't have it.
- The `mac-server` line turns off MAC Telnet. MAC WinBox is a separate setting, and I left it on.

Before keeping the changes, I opened a fresh SSH session in another tab. Only once that worked did I press `Ctrl+X` to keep them.

**A named user.** I copied my public key to the switch, created my own account and imported the key:

```bash
scp ~/.ssh/id_ed25519.pub admin@<MGMT-IP>:laptop.pub
```

```
/user add name=<USER> group=full
/user ssh-keys import public-key-file=laptop.pub user=<USER>
```

I logged in as the new user from a new tab with no password prompt, then went back and pressed `Ctrl+X` to keep the changes. In the new session, I turned Safe Mode on again and disabled `admin`:

```
/user disable admin
```

I opened another new tab to confirm I could still get in, then pressed `Ctrl+X` to keep that change too.

Once a RouterOS user has an SSH key, password login over SSH is off for that user by default (`always-allow-password-login=no`). That caught me two days later. To add a second computer's key, I went in through WinBox with the password, because the new computer couldn't SSH in yet. RouterOS uses the key's comment as its label, so I give each key a clear comment before importing it.

## Config in Git

I track exports instead of backups. A RouterOS `.backup` file is a binary meant for restoring the same device, so I can't read it or diff it. An export is a plain-text script I can read line by line, and RouterOS leaves passwords and other secrets out of it by default.

After every change I export the config, copy it to the repo and read the diff before I commit:

```
/export file=crs326
```

```bash
cd ~/network-configs
scp <USER>@<MGMT-IP>:crs326.rsc .
git status
git diff
```

`git diff` only shows changes to files Git already tracks, so `git status` catches the first export or anything new. The filename stays the same, so Git keeps the history. If the diff shows nothing but the export's timestamp, I throw it away with `git restore` instead of committing.

The repo is private. Even without secrets, an export maps out my internal network: addresses, interfaces, and which services are allowed from where. The header also includes the switch's serial number.

Exports also leave out users and SSH keys. That's good for a repo, but it means Git alone can't restore access after a reset. I'd have to add those by hand.

## What I do differently now

- **Look before removing.** I run the same filter with `print where` first, and check that it matches exactly what I expect:

  ```
  /ip address print where address="192.168.88.1/24"
  ```

- **Use Safe Mode** for anything that could cut off my session.
- **Test the new way in before closing the old one.** That applies to new users, keys and address limits.
- **Keep a second path.** Link-local IPv6 works from any wired machine on the same network, even when IPv4 is broken.

## Next steps

- Add a firewall and VLANs, with management on its own network instead of sharing one with everything else.
- Limit MAC WinBox to the management VLAN. Right now it's open on every port.
- Check that the link-local fallback still works once management moves to a VLAN, since a regular access port may not reach it anymore.
- Turn off neighbor discovery outside the management VLAN, so the switch stops announcing itself on every port.
