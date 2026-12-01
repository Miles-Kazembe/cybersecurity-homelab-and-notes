# Lab Notes: DNS & Networking Basics

## Key Concepts & Commands
- **IP Address & Subnet:** Identifies a device on a network and which part of the address is the network vs. the host.
- **Default Gateway:** The router address your machine sends traffic to when reaching another network or the internet.
- **DNS (Domain Name System):** Translates human-readable domain names (like `example.com`) into IP addresses.
- **Common DNS Records:**
  - `A` / `AAAA`: Maps a domain name to an IPv4 (`A`) or IPv6 (`AAAA`) address.
  - `MX`: Specifies mail servers responsible for receiving email for the domain.
  - `TXT`: Stores text records often used for domain verification and email security (`SPF`, `DKIM`, `DMARC`).
  - `NS`: Lists authoritative name servers for the domain.
- **Useful Commands:**
  - `ip a` (or `ifconfig`): Shows network interfaces and assigned IP addresses.
  - `ip route`: Displays the default gateway and routing table.
  - `ping <ip_or_domain>`: Checks basic reachability and round-trip response time.
  - `nslookup <domain>` / `dig <domain>`: Queries DNS records for a domain.

## What I Tested
- Ran `ip a` and `ip route` to check my IP address and default gateway (`[paste IP / gateway]`).
- Ran `ping [target_ip_or_domain]` and observed `[reachable / packet loss / timeout]`.
- Queried DNS records for `[domain]` using `nslookup [domain]` or `dig [domain] [record_type]` and saw `[returned IP or record]`.

## My Personal Findings
- **What made sense:** 
- **What tripped me up:** 
- **How I solved it:**
