# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) VPNDetection Plugin for Hermes Agent

[![version](https://img.shields.io/github/package-json/v/vpndetection-io/hermes-plugin?filename=plugin.json)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/hermes-plugin)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) plugin for [Hermes Agent](https://hermes-agent.nousresearch.com).

Ask Hermes what an address hides behind: a VPN, Tor, a proxy, a privacy relay, a server, or nothing. Give it one address, or a whole export of sign-ups or log lines, and it keeps each answer next to the line it came from.

## Getting Started

You'll need Hermes 1.0.0 or newer.

```console
hermes plugins install vpndetection-io/hermes-plugin --enable
hermes mcp login vpndetection
```

The second line prints a link. Open it, sign in to VPNDetection and pick the API key Hermes should use. If you don't have an account yet, you can make one there, with no card. Hermes never sees the key: our MCP server uses it on your behalf. Then start a new session and ask.

If Hermes runs on another machine, the last page won't load after you approve. Copy its address from the browser and paste it where Hermes is waiting.

### With a key instead

Where nobody can sign in, such as a container, give Hermes a [key from the console](https://app.vpndetection.io/api/keys?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin):

```console
hermes config set VPNDETECTION_API_KEY <your key>
hermes config set mcp_servers.vpndetection.url https://mcp.vpndetection.io/mcp
hermes config set mcp_servers.vpndetection.headers.Authorization 'Bearer ${VPNDETECTION_API_KEY}'
```

Keep the quotes as they are, and on Windows use PowerShell. Hermes saves the key in its `.env` file, and its settings only name it.

## Try it

- "Is 45.83.91.1 a VPN?"
- "Which of the addresses in access.log are Tor nodes?"
- "Here's yesterday's sign-up export. Put what each address hides behind next to its email."
- "Which databases do we hold, and how big is the newest VPN one?"

A free key tells a VPN, a Tor node and a privacy relay, and gives the country and network an address belongs to. A [paid plan](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin) names the VPN and tells servers and bots too, and a paid plan that includes them tells proxies. When your key doesn't cover something, Hermes is told to say so and never to call the address clean.

## What's in it

- The VPNDetection MCP server at `https://mcp.vpndetection.io/mcp`, with ten tools that only read: `lookup_ip`, `lookup_ips`, `check_file`, `list_rows`, `lookup_provider`, `my_entitlement`, `list_databases`, `database_metadata`, `database_checksum` and `list_downloads`.
- Four skills that say how to use them well:
  - `check-ips` checks one address or a list.
  - `review-traffic` goes through an export or a log and keeps each answer next to its record.
  - `database-files` answers which databases you hold, how big they are, whether your copy is intact and why a download failed.
  - `analyze-database` explains a database's columns and sample rows, and works on a downloaded copy.

## What it sends

The plugin is settings and Markdown, with no code, no telemetry and nothing in the background. Once it's on:

- **To `https://mcp.vpndetection.io/mcp`** go the IP addresses, VPN names and database IDs you ask about, and the user agent beside an address when there is one. Our server looks them up with your key and logs each request against it, as it does any API call. A file that Hermes checks with `check_file` goes there whole. We delete it as soon as it's read, and the checked copy within two days.
- **To `https://api.vpndetection.io`** goes the sign-in, which Hermes makes, keeps and renews. It lets our server use the key you picked, and never shows it to Hermes. A key you set yourself is kept by Hermes and sent with every call.
- **To the model you run Hermes on** go the answers, and whatever file you ask it to go through, such as an export or a log. Take out the columns it doesn't need.
- **On your machine**, Hermes reads the files you point it at. For questions about a whole database, the `analyze-database` skill has it use our `vpndetection` command-line tool, if you've installed it and signed in to it, to download the file (some are several GB) and count in it. Those are ordinary terminal commands, so they go through Hermes's own approvals.

To end its access, run `hermes mcp logout vpndetection`, and disconnect Hermes Agent under Connected applications at [app.vpndetection.io/settings/account/sessions](https://app.vpndetection.io/settings/account/sessions?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin). If you gave it a key, run `hermes mcp remove vpndetection` and revoke the key in the console. Our privacy policy is at [vpndetection.io/privacy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin), and questions go to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=hermes-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
