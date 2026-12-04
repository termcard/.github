# Security policy

## Reporting a vulnerability

Please report it privately, not in a public issue:

- **In the repository:** Security tab › **Report a vulnerability** (GitHub private advisory). For the
  engine, the MCP server and the plugins, that is
  [aepasahan/termcard](https://github.com/aepasahan/termcard/security/advisories/new).
- **By email:** hello@termcard.dev, with "Security" in the subject. Use this for termcard.dev,
  mcp.termcard.dev and Termcard Pro.

Include what you found, how to reproduce it and what an attacker could do with it. You'll get an
answer within a few days, and we'll tell you when it's fixed. We're happy to credit you.

## Scope

- The `termcard` and `create-termcard` npm packages, the MCP server (local and mcp.termcard.dev),
  the AI plugins and the desktop extension.
- termcard.dev, including sign-in, hosted cards and payments.
- The workflows in [card-template](https://github.com/termcard/card-template).

Out of scope: cards published by other people (report abusive cards to hello@termcard.dev and,
on npm, to [npm support](https://www.npmjs.com/support)), and reports from automated scanners
without a working example.

How Termcard handles untrusted cards: [the engine's security notes](https://github.com/aepasahan/termcard/blob/main/SECURITY.md).
