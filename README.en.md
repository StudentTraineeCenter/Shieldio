
[🇨🇿 Čeština](README.md) | 🇬🇧 English

# Shieldio

This repository contains the Shieldio educational website, projects and tutorials for the RED board, and the programming editor. The website is available in Czech and English.

The official Shieldio website, production editor, and original repository can be used as project references.

## Repository Contents

| Component | Description |
|---|---|
| Website | Homepage, getting started guide, board overview, and teaching resources. |
| Tutorials and Projects | RED board tutorials covering everything from wiring to the first program, including example programs. |
| Programming Editor | Basic mode for RED and Pro mode with support for Arduino C++, Uno/Nano boards, libraries, and serial tools. |
| Shared Assets | Styles, scripts, photographs, and translations located in the `assets/` directory. |
| Testing and Documentation | Resources for local development, testing, repository navigation, and deployment. |

## Running Locally

The main website is built using static HTML, CSS, and JavaScript.

Run the following command from the repository root:

```bash
python3 -m http.server 3000
```

The website will be available at http://localhost:3000.

Project sharing and certain additional features require a running Cloudflare Worker.

## Development and Testing

When modifying content, check the Czech text in the HTML files and both language versions in the translation files.

To validate pages, links, and translations, run:

```bash
python3 tests/site-content.test.py
```

Uploading programs directly to the board requires Web Serial support in the desktop version of Chrome or Edge.

## Self-hosted Deployment

For your own deployment, configure your own account and domain. Review forms, service configurations, and links to official Shieldio services.

Further information is available in the repository documentation.

## About the Project

Shieldio is a modular STEM education platform that helps schools teach electronics and programming through intuitive hardware and software.

Author: Adam Hlásný
