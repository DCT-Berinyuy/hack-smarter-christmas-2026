# Day 01: MartiniAD (Easy)

Hack Smarter Christmas 2026, door 01. Video: [TikTok](https://vt.tiktok.com/ZSsVBDwxA/)

## Target

- **Lab:** [Challenge Lab: MartiniAD](https://www.hacksmarter.org/courses/8da0b008-7692-4c3f-a861-b7a02a536e7b)
- **Author:** [Ross](https://www.linkedin.com/in/rosskeddy/)
- **Difficulty:** Easy
- **Environment:** Active Directory (`DRY.MARTINI.BARS` · `DC01`)
- **Starting point:** VPN access to the internal network, no credentials
- **Status:** ✅ Completed (Dec 2, 2026) — [Certificate of Completion](https://www.hacksmarter.org/completion/b4ebf0532153dc33)

## Scenario

Martini Bars, an adult beverage company, recently had a corporate breach. Their compliance and risk team wants a penetration test of one of their branch offices. It's an internal black-box test: I get VPN access and nothing else.

## Attack path

1. Recon: Port scan identified Domain Controller `DC01.DRY.MARTINI.BARS`; guest SMB access exposed a `READ,WRITE` `notes` share, disabled SMB signing, and domain user accounts via RID brute-forcing.
2. Foothold: Completed (detailed steps to be added).
3. Privilege escalation: Completed — lab finished Dec 2, 2026 ([verify certificate](https://www.hacksmarter.org/completion/b4ebf0532153dc33)).

## Walkthrough

### 1. Recon

Started with a VPN snag (Cloudflare WARP / Tailscale conflicting with OpenVPN before `tun0` was up). After disconnecting WARP and getting connected to the lab network, I scanned the target (`10.0.23.42`) with `rustscan` + `nmap`:

```bash
rustscan -b 500 -a 10.0.23.42 --top -- -sC -sV -Pn
```

![RustScan port discovery on 10.0.23.42](screenshots/01-rustscan.png)

Open ports pointed straight to an Active Directory Domain Controller: DNS (`53`), Kerberos (`88`), RPC (`135`, `593`), NetBIOS/SMB (`139`, `445`), LDAP/LDAPS (`389`, `636`, `3268`, `3269`), kpasswd (`464`), RDP (`3389`), WinRM (`5985`), and ADWS (`9389`).

Nmap service enumeration and the RDP TLS certificate confirmed the domain and hostname: `DC01.DRY.MARTINI.BARS`.

![Nmap service and certificate enumeration](screenshots/02-nmap-services.png)

Next, I tested guest SMB access with NetExec (`nxc`) to enumerate shares:

```bash
nxc smb 10.0.23.42 -u guest -p '' --shares
```

![NetExec SMB guest share enumeration](screenshots/03-smb-shares.png)

Key findings from SMB:
- Target OS: Windows Server 2025 Build 26100 x64 (`DC01`, `DRY.MARTINI.BARS`)
- `signing:False` and `Null Auth:True`
- `DRY.MARTINI.BARS\guest` authenticated cleanly
- Custom share **`notes`** is accessible with **`READ,WRITE`** permissions as guest

With guest SMB working, I ran RID brute-forcing to enumerate domain users and groups:

```bash
nxc smb 10.0.23.42 -u guest -p '' --rid
```

![NetExec RID brute-force user enumeration](screenshots/04-rid-brute.png)

Interesting non-default domain accounts discovered:
- `DRY\mprice`
- `DRY\athena.t0`
- `DRY\ATHENA_SVC`

Finally, I generated a hosts file entry for `DC01.DRY.MARTINI.BARS` to prepare for Kerberos/SMB follow-up:

```bash
nxc smb 10.0.23.42 -u guest -p '' --generate-hosts-file hosts
```

![NetExec hosts file generation](screenshots/05-generate-hosts.png)

### 2. Foothold

Completed on Dec 2, 2026 (write-up details to be expanded).

### 3. Privilege escalation

Completed on Dec 2, 2026 — [Certificate of Completion](https://www.hacksmarter.org/completion/b4ebf0532153dc33).

## What I learned

- Always disconnect Cloudflare WARP (and check Tailscale) and verify `tun0` before scanning so VPN tunnels don't clash.
- Testing `guest` SMB authentication with `nxc` is a fast, high-value first check on black-box Active Directory engagements—here it immediately revealed a writable custom share (`notes`) and let me enumerate domain users via `--rid`.
- Generating a `/etc/hosts` entry early (`--generate-hosts-file`) prevents DNS and Kerberos hostname issues later in the attack chain.

## How to fix it

- Disable guest and null-session SMB access on the Domain Controller.
- Remove guest `READ,WRITE` permissions from the `notes` share and restrict it to authorized domain accounts.
- Require SMB signing across the domain (`signing:False` exposes hosts to NTLM relay attacks).
- Restrict anonymous/guest SAMR/LSA queries to prevent RID cycling user enumeration.

## Commands worth keeping

```bash
warp-cli disconnect
ip -br a show tun0
rustscan -b 500 -a 10.0.23.42 --top -- -sC -sV -Pn
nxc smb 10.0.23.42 -u guest -p '' --shares
nxc smb 10.0.23.42 -u guest -p '' --rid
nxc smb 10.0.23.42 -u guest -p '' --generate-hosts-file hosts
```
