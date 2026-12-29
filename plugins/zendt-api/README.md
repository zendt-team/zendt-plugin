# Zendt API plugin

This plugin is for developers who connect their own server to the Zendt API. It holds one skill
and one read-only connection to the Zendt API docs. The skill tells a coding agent how to write a
correct integration in your own stack, with plain HTTP and no client library: keys, payment links, webhooks and their signature check, test mode and
go-live.

- `skills/zendt-api/SKILL.md`: the skill. It follows the Zendt API guide. It gives each request as a
  method, a path, headers and a JSON body, so it holds no terminal commands.
- The docs connector `zendt-docs` at https://www.zendtpayments.com/developers/mcp.
  It has three tools that search and read the public API docs. It needs no sign-in.

The plugin runs no code on your machine and holds no key. It cannot see a Zendt account: the docs
connector reads public documentation only.

Hosts: the Zendt API is at `api.zendtpayments.in`. The examples in the skill send your own API key
to that host only, when you run them. The docs connector is at `www.zendtpayments.com`. Zendt
Payments Private Limited owns `zendtpayments.in` and `zendtpayments.com`.

Data: the docs connector sends your agent's search words and the names of the pages it reads to
www.zendtpayments.com. The plugin sends nothing else. Privacy policy:
https://www.zendtpayments.com/privacy

Docs: https://www.zendtpayments.com/developers

## Install, update or remove

The steps for each coding agent are on https://www.zendtpayments.com/developers/agent-plugin
