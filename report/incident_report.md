# SSH Authentication Log Investigation: Incident Report

## 1. Objective
Review an SSH authentication log to identify repeated failed logins, summarize the evidence by source IP and account, check whether failures were followed by a successful login, and build a timeline with careful, evidence-based conclusions.

## 2. Dataset
- File: `data/auth_sample.log` (131 lines, OpenSSH / Debian `auth.log` syslog format, host `labhost`).
- **Source: SIMULATED.** I generated this log with a Python script (fixed random seed) to mimic realistic OpenSSH messages. It is not real production data.
- All IPs are from RFC 5737 documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24). Usernames and hostname are fictional. No redaction was needed.
- The log has no year field; the dates (Nov 28-30) are as written.

## 3. Method and commands
| Command | Purpose |
|---|---|
| `head` / `less data/auth_sample.log` | Inspect the format read-only before analysis. |
| `grep 'Failed password' data/auth_sample.log` | Pull all failed password attempts (77 lines). |
| `grep 'Accepted ' data/auth_sample.log` | Pull all successful logins (6 lines). |
| `grep 'Failed password' data/auth_sample.log \| awk '{print $(NF-3)}' \| sort \| uniq -c \| sort -nr` | Count failures per source IP. |
| `... \| awk '{print $1,$2,substr($3,1,5)}' \| uniq -c` | Failures per minute for one IP (window analysis). |
| `grep ' <IP> ' data/auth_sample.log` | Follow one IP end to end, including any success afterward. |

**Validation:** `$(NF-3)` is the IP only for lines ending `from <IP> port <N> ssh2`. I confirmed this on both "Failed password for X" and "Failed password for invalid user X" lines; a check for non-IP output returned 0 mismatches. Lines in other formats (e.g. `Invalid user ...`, `Disconnecting ...`) are not counted by that command.

## 4. Key findings

### Top sources of failed logins
| Count | Source IP | Targeted accounts |
|---:|---|---|
| 48 | 203.0.113.45 | admin, oracle, pi, postgres, root, test, ubuntu, user |
| 22 | 198.51.100.23 | deploy |
| 3 | 192.0.2.10 | alice |
| 2 | 203.0.113.99 | guest |
| 2 | 198.51.100.200 | guest |

### Finding 1: Potential brute-force / username guessing from 203.0.113.45 (no success)
48 failures in about 6 minutes (7-10 per minute, steady), 8 different usernames, 36 "Invalid user" entries, ending with the server cutting the connection for too many failures. Rate, steadiness and username variety make this machine-driven. **No Accepted line from this IP exists, so there is no evidence of compromise.**

### Finding 2: Potential brute-force with later success from 198.51.100.23 (highest priority)
22 failures against the single valid account `deploy` in under 4 minutes, followed 9 seconds later by `Accepted password for deploy` from the same IP, then a 2-minute session. Timestamp, account and source all line up, so a successful password guess is **plausible**. This log alone cannot prove it: the user could legitimately have a misconfigured script or forgotten password. It should be treated as a possible account compromise until verified.

### Finding 3: Likely user error (192.0.2.10 / alice)
3 failures over 18 seconds, then a success 8 seconds later. Low volume and a quick recovery fit a typing mistake. No action beyond awareness.

### Finding 4: Background noise
203.0.113.99 and 198.51.100.200 each tried `guest` twice, roughly 40+ minutes apart. Too little to call a pattern.

### Baseline
bob and carol log in using public keys from stable IPs, with no failures. This is the desired pattern.

## 5. Interpretation
Repeated failures can mean password guessing, but also user error or a misconfigured service. "Potential brute-force pattern" is used here only where frequency (several per minute), consistency and targeting (many usernames, or one account hammered) support it. For alice the context points the other way.

## 6. Limitations
- Simulated data; real logs are noisier (proxies, NAT, shared IPs, legitimate scanners).
- Single host, about 3 days, no year in timestamps; no GeoIP, reputation or threat-intel lookups.
- No post-login data (shell history, sudo logs, file changes), so Finding 2 cannot be confirmed or ruled out.
- Detection is based on counts and timing; no baseline of normal failure rates.

## 7. Recommendations
1. **Verify `deploy` immediately:** contact the owner, check `last`, `~/.bash_history`, sudo and cron changes, new `authorized_keys`; rotate the password and kill active sessions if unexplained.
2. **Disable SSH password authentication** (`PasswordAuthentication no`), use key-based auth only.
3. **Enable MFA** for any accounts that must use passwords.
4. **Disable root login** (`PermitRootLogin no`) and limit users with `AllowUsers`.
5. **Restrict SSH exposure:** firewall allow-list or VPN/bastion; avoid exposing port 22 to the whole internet.
6. **Rate-limit / auto-ban** repeated failures (fail2ban, `MaxAuthTries`, firewall rate limits).
7. **Monitor and alert** on, for example, 10+ failures from one IP in 5 minutes, and on any success after a failure burst.
8. Forward logs to a central location so an attacker cannot erase local evidence.
