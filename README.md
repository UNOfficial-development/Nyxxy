# Nyxxy 💜

**An AI-powered Discord companion from [UNOfficial-development](https://github.com/UNOfficial-development).**

Nyxxy is being built to make AI-powered conversation and useful chat tools accessible directly inside Discord. The goal is a companion that feels natural to talk to, understands conversational context, and stays useful without turning basic features into paid extras.

> **Project status:** In development. Setup instructions will be added alongside the actual source code and supported deployment method.

## What Nyxxy is being built for

- **Natural conversation** — friendly, context-aware responses rather than isolated command-style replies.
- **Discord-first interaction** — keep the conversation where communities already are.
- **Useful chat tools** — translation and text transformations, including commands and message actions where supported.
- **Vision capabilities** — image understanding when a compatible vision provider is configured.
- **Flexible AI providers** — provider configuration and fallback behavior suited to available services.
- **Accessibility** — the project aims to keep its core experience free to use.

Features can depend on the current release, enabled providers, and server configuration. This README describes the project's direction; it is not a guarantee that every listed capability is available in every build.

## Repository

This is the home of Nyxxy's source code, documentation, and project development.

- Organization: [UNOfficial-development](https://github.com/UNOfficial-development)
- Issues and bug reports: [GitHub Issues](https://github.com/UNOfficial-development/Nyxxy/issues)
- Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md)
- Security reports: see [SECURITY.md](SECURITY.md)
- Support and non-financial ways to help: see [SUPPORT.md](SUPPORT.md)

## Installation

Installation instructions are not published yet because the supported deployment method and source layout are still being finalized.

Please don't run unofficial scripts claiming to install Nyxxy, and never share your Discord bot token or provider API keys in an issue, screenshot, or public message.

## Configuration and privacy

Nyxxy may need a Discord bot token and, depending on the selected AI provider, provider credentials. Keep all secrets in environment variables or a local, untracked configuration file. Never commit credentials to Git.

Before deploying Nyxxy, review the permissions it requests and grant only what its enabled features need. Enabling conversation context or image understanding may mean the bot processes message content or attachments to provide responses.

## Project philosophy

- Useful technology should be accessible.
- Core features should remain free where practical.
- Privacy and transparency matter.
- Community feedback should help guide development.

## Contributing

Bug reports, clear feature suggestions, documentation improvements, translations, and code contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Part of UNOfficial-development

Nyxxy is one of the projects developed under [UNOfficial-development](https://github.com/UNOfficial-development), an independent initiative focused on useful technology for everyone.

**Technology for everyone. Not just those who can afford it.**