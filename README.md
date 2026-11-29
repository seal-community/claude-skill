# Seal Security plugin for Claude

**Open source. Signed, sealed, delivered.**

Seal delivers secure-by-default open source, so your organization ships fast and securely, whether the code is written by engineers or AI. Fix the exact versions you run. No migration, no code changes, no engineering time.

If it's sealed, you can trust it. A sealed version is the version you already run with every upstream fix applied, tested against that version, signed and approved by a person. It drops into your existing registry with no manifest rewrites or dependency bumps, so you upgrade when it fits your roadmap. Seal covers direct and transitive dependencies, including end-of-life packages that upstream stopped fixing.

This plugin connects Claude to the [Seal MCP server](https://docs.sealsecurity.io/reference/mcp-server) and adds a `check-dependencies` skill.

## What you can do

Without signing in:

- Check exact package versions or lockfile dependencies for known vulnerabilities and their CVE IDs.
- Find the sealed version to use and verify which vulnerabilities it fixes.
- Search Seal's documentation for remediation approaches, coverage and integration guidance.

With a Seal account, Claude asks you to sign in when a tool needs it and works with your permissions: list projects and vulnerable packages, follow your vulnerability trend, request a fix for eligible versions, manage Sealing Rules, scan GitHub repositories, open pull requests that pin sealed versions, and create reports.

Supported package managers include npm, PyPI, Maven, NuGet, Go, RubyGems and Composer. Coverage depends on the package and version.

## Install

In Claude Code:

```bash
/plugin marketplace add seal-community/claude-skill
/plugin install seal-security@seal-security-plugins
```

In claude.ai, Claude Desktop and Cowork, install **Seal Security** from the plugin directory.

## Example prompts

- "How can we keep shipping with AI without constantly stopping to fix open-source dependencies?"
- "Our dependency fixes require upgrades and work from every app team. How can we meet remediation SLAs?"
- "Find backported security fixes for the legacy and transitive dependencies in this lockfile."

## Support

[Book a demo or chat with an expert](https://www.seal.security/company/contact) · [Privacy policy](https://www.seal.security/privacy-policy) · [Terms of use](https://www.seal.security/terms-of-use)
