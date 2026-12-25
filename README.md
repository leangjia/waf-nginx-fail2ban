# Permanent Malicious-IP Blacklist

Auto-exported from an nftables + fail2ban + nginx WAF hardened server.

## Files
- `blacklist.txt`: one IP per line (IPv4 + IPv6)
- `nftables-blacklist.conf`: ready-to-use nftables `add element` commands

## How to use
```sh
curl -fsSL https://raw.githubusercontent.com/leangjia/waf-nginx-fail2ban/main/blacklist.txt -o /tmp/blacklist.txt
while read -r ip; do [ -n "$ip" ] && blacklist-ctl add "$ip"; done < /tmp/blacklist.txt
```
Or for nftables only: `nft -f nftables-blacklist.conf` (sets must already exist).

Updated automatically every 6 hours. Trusted/user IPs are excluded.
