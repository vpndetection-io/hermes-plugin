# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.1.8 - 2027-01-02

### Fixes

- `check-ips` and `review-traffic` say a bot's operator, and whether it's verified, come with a paid plan that includes bot details ([`8249f4d`](https://github.com/vpndetection-io/hermes-plugin/commit/8249f4d07981535f0c4c15cb0ffee38c9128688c))
- `review-traffic` says which other details need a paid plan that includes them, such as an ISP proxy's confidence and the company that uses an address, and that the relay and Tor details, the reverse DNS name and the RPKI status come with any key ([`8249f4d`](https://github.com/vpndetection-io/hermes-plugin/commit/8249f4d07981535f0c4c15cb0ffee38c9128688c))

## 1.1.7 - 2027-01-01

### Fixes

- `check-ips` and `review-traffic` call a count of privacy relays partial only where flagged addresses were left out of the list ([`a63ac9a`](https://github.com/vpndetection-io/hermes-plugin/commit/a63ac9a783059f9e099be58567682447df08cc69))
- `review-traffic` asks for a row for every address on its first call where a list is longer than 250, and counts relays without looking the list up again, so your addresses aren't counted against your quota twice ([`a63ac9a`](https://github.com/vpndetection-io/hermes-plugin/commit/a63ac9a783059f9e099be58567682447df08cc69))
- `review-traffic` reads whether a DNS server looks names up for anybody from the full result of an address, since a list's rows don't say ([`a63ac9a`](https://github.com/vpndetection-io/hermes-plugin/commit/a63ac9a783059f9e099be58567682447df08cc69))
- `database-files` says what publishing a changed copy of an Open database, or something built on it, asks of you: the same license, and a note of what you changed ([`a63ac9a`](https://github.com/vpndetection-io/hermes-plugin/commit/a63ac9a783059f9e099be58567682447df08cc69))

## 1.1.6 - 2026-12-31

### Fixes

- `check-ips` asks for a row for every address on its first call where a list is longer than 250, so its addresses aren't counted against your quota twice ([`bf01123`](https://github.com/vpndetection-io/hermes-plugin/commit/bf01123182373a68fd66a824656b5ed4482b0f3d))
- `check-ips` and `review-traffic` say when a count of relays is partial ([`bf01123`](https://github.com/vpndetection-io/hermes-plugin/commit/bf01123182373a68fd66a824656b5ed4482b0f3d))
- `review-traffic` calls a DNS server an open one only where it looks names up for anybody ([`bf01123`](https://github.com/vpndetection-io/hermes-plugin/commit/bf01123182373a68fd66a824656b5ed4482b0f3d))
- `database-files` says what sharing an Open database asks of you: the name, the license and a link to each ([`bf01123`](https://github.com/vpndetection-io/hermes-plugin/commit/bf01123182373a68fd66a824656b5ed4482b0f3d))

## 1.1.5 - 2026-12-30

### Fixes

- Skills: say how many of a hosting or proxy count are privacy relays, and that a null `hard_limit` never stops answers ([`4a2e20d`](https://github.com/vpndetection-io/hermes-plugin/commit/4a2e20d665c91b6a6c29a045dd75230ce38334e5))
- database-files: read `starts` before calling a license expired, since one can be yet to begin ([`4a2e20d`](https://github.com/vpndetection-io/hermes-plugin/commit/4a2e20d665c91b6a6c29a045dd75230ce38334e5))

## 1.1.4 - 2026-12-29

### Fixes

- README: say that not every paid plan tells proxies ([`96e4715`](https://github.com/vpndetection-io/hermes-plugin/commit/96e4715e404172a144a000cb635458fce74e86ef))

## 1.1.3 - 2026-12-29

### Fixes

- Skills: count an address under every kind it is, not its first alone ([`c9ebee2`](https://github.com/vpndetection-io/hermes-plugin/commit/c9ebee22935a919338d137b1e2e01389c73743f9))
- Skills: say before a file goes that a free key has only 10 of its addresses checked ([`c9ebee2`](https://github.com/vpndetection-io/hermes-plugin/commit/c9ebee22935a919338d137b1e2e01389c73743f9))

## 1.1.2 - 2026-12-29

### Fixes

- Skills: ask before more than 50 lookups go past the quota, and tell a bot that only claims its name ([`c95cd1e`](https://github.com/vpndetection-io/hermes-plugin/commit/c95cd1ee27313b346524ce6c2780fed0129e23d5))

## 1.1.1 - 2026-12-29

### Fixes

- Skills: say what a checked file left out, and read each cell for what it holds ([`c2ad3f5`](https://github.com/vpndetection-io/hermes-plugin/commit/c2ad3f57a7138fa54b9b613985b397b46880409b))
- Skills: ask before a long list goes past the quota, since that can be billed ([`c2ad3f5`](https://github.com/vpndetection-io/hermes-plugin/commit/c2ad3f57a7138fa54b9b613985b397b46880409b))

## 1.1.0 - 2026-12-29

### Features

- Skills: read a list answered short, and hand a file over whole ([`2d960bb`](https://github.com/vpndetection-io/hermes-plugin/commit/2d960bbfafc637c51fd9830b992c5da723a2f60c))

### Fixes

- review-traffic: say how much an ISP proxy weighs and how sure we are of it, and leave the decision to the reader ([`2d960bb`](https://github.com/vpndetection-io/hermes-plugin/commit/2d960bbfafc637c51fd9830b992c5da723a2f60c))

## 1.0.0 - 2026-12-28

### Features

- Check IP addresses from Hermes Agent ([`99a3a10`](https://github.com/vpndetection-io/hermes-plugin/commit/99a3a10bf7d0ae276ff2a15a06d49f5a099a8772))
