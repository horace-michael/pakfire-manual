# Core Update 206: test results for DNS, DHCP and add-ons

I tested a fresh Core Update 206 installation between 28 November and 1 December 2026, in two virtual machines:
the firewall and a small client. Some settings (hosts, fixed leases, DHCP) were imported from an older system.

These are one user's short tests, not an official IPFire statement. They do not cover **updating** an existing
system to 206.

## Fixed in Core Update 206

| Bug | Problem before | Result |
|---|---|---|
| [14024](https://bugzilla.ipfire.org/show_bug.cgi?id=14024) | DNS resolver crashed with 16 or more names on one address | no crash with 20 and with 40 names, also after a reboot. The bug is now closed as fixed |
| [14031](https://bugzilla.ipfire.org/show_bug.cgi?id=14031) | lease table and DNS showed different entries | they agree after an address change; DNS follows after about 30 seconds |
| [14755](https://bugzilla.ipfire.org/show_bug.cgi?id=14755) | names from the Hosts page did not resolve | they resolve |
| [14770](https://bugzilla.ipfire.org/show_bug.cgi?id=14770) | the host name of a fixed lease was ignored | the name from the form is used, forward and reverse |
| [14771](https://bugzilla.ipfire.org/show_bug.cgi?id=14771) | the same address listed twice broke the lease handling | no error with six such addresses |

## Partly fixed or still there

| Bug | What I saw on 206 |
|---|---|
| [14371](https://bugzilla.ipfire.org/show_bug.cgi?id=14371) | with PTR switched off, the reverse lookup is now correctly empty. But an IPv6 (AAAA) query for that name answers "name does not exist" |
| [14041](https://bugzilla.ipfire.org/show_bug.cgi?id=14041) | still there: a DNS server switched on in the web interface is only used after you press **Save** |
| [14840](https://bugzilla.ipfire.org/show_bug.cgi?id=14840) | the daily Suricata report cannot start, because `/usr/bin/suricata-report-cron` is not executable. `chmod 755` fixes it |
| [Time page](https://community.ipfire.org/t/16323) | the date is shown in a broken format. Fixed in IPFire's source, not in this release |

## Could not reproduce

| Bug | What I tried |
|---|---|
| [14034](https://bugzilla.ipfire.org/show_bug.cgi?id=14034) | asked an unknown name five times: no endless stream of queries |
| [14529](https://bugzilla.ipfire.org/show_bug.cgi?id=14529) | same name on the Hosts page and in a DHCP lease: the Hosts page entry won |

## Also working

- DNS over TLS with one and with two servers (resolver restarted after the change): no plain DNS left the firewall,
  and a run of about 19 hours showed no errors.
- Time synchronisation after a reboot (takes 4 to 5 minutes), also for clients in the local network.
- Guardian: web page, service after a reboot, manual and automatic blocking.
- Who Is Online (WIO): web page, adding a client, status check.
- A custom Suricata drop rule.
