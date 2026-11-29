# Seal Security plugin for Claude

Seal provides backported security patches for the open-source package versions you already use. These patched builds, called sealed versions, fix vulnerabilities without a major-version upgrade, including in transitive and end-of-life dependencies.

This plugin connects Claude to [Seal's MCP server](https://docs.sealsecurity.io) and adds a `check-dependencies` skill.

## What you can do

Without signing in:

- Check exact package versions or a lockfile for known vulnerabilities and their CVE IDs.
- Find the sealed version to pin and see which vulnerabilities it fixes.
- Search Seal's documentation for remediation and integration guidance.

With a Seal account, Claude asks you to sign in when a tool needs it. You can then list your projects and vulnerable packages, request patches for eligible versions, manage sealing rules, scan GitHub repositories, open pull requests that pin sealed versions, and create reports.

Supported package managers include npm, PyPI, Maven, NuGet, Go, RubyGems and Composer.

## Install

In Claude Code:

```bash
/plugin marketplace add seal-community/claude-skill
/plugin install seal-security@seal-security-plugins
```

In claude.ai, Claude Desktop and Cowork, install **Seal Security** from the plugin directory.

## Example prompts

- "Our scanner flagged log4j-core 2.14.1 and we can't upgrade before our change freeze. Can we patch it in place?"
- "Find security fixes for the dependencies in this package-lock.json without major-version upgrades."
- "How has our open-source vulnerability backlog in Seal changed over the last 30 days?"

## Support

[Contact Seal Security](https://www.seal.security/company/contact) · [Privacy policy](https://www.seal.security/privacy-policy) · [Terms of use](https://www.seal.security/terms-of-use)
