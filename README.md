# Seal Security CLI Plugin

A Claude Code plugin to install Seal Security CLI in CI pipelines, automatically fixing vulnerable dependencies.

## Installation

### From marketplace

First, add the marketplace:

```bash
/plugin marketplace add seal-community/claude-skill
```

Then install the plugin:

```bash
/plugin install seal-security@seal-community-claude-skill
```

### Direct installation

```bash
/plugin install https://github.com/seal-community/claude-skill
```

### Local testing

```bash
claude --plugin-dir /path/to/local/clone
```

## Usage

Run the install command:

```
/seal-security:install
```

The plugin will:

1. Ask for your Seal Security token
2. Generate a unique project ID
3. Detect your CI platform (GitHub Actions, GitLab CI, Docker, or other)
4. Add the appropriate Seal CLI integration to your CI configuration

## Supported Platforms

- **GitHub Actions** - Adds a step using `seal-community/cli-action@latest`
- **GitLab CI** - Adds Seal CLI to `before_script` or as a dedicated stage
- **Docker** - Adds Seal CLI installation after dependency installation
- **Other** - Provides a generic shell script approach

## Fix Modes

- `fix_mode: all` - Apply every possible fix automatically (default, recommended)
- `fix_mode: local` - Use local `.seal.yaml` configuration to select specific packages
- `fix_mode: remote` - Use remote configuration from Seal Security dashboard

## Links

- [Seal Security](https://seal.security)
- [Seal CLI GitHub](https://github.com/seal-community/cli)
