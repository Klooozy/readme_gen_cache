# @wonderwhy-er/desktop-commander

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/Lines-62 372-blue?style=for-the-badge" alt="Lines of Code">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Files-267-orange?style=for-the-badge" alt="Files">
</p>
## 📖 Overview

A comprehensive TypeScript project built with Vite, jQuery, Kubernetes containing 267 files with 983 functions and 28 classes. Features include cli, file upload, email.
## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Statistics](#-statistics)
- [Testing](#-testing)
- [License](#-license)

## ✨ Features

- ✅ CLI
- ✅ File Upload
- ✅ Email
- ✅ Logging
- ✅ Error Handling
- ✅ Testing
- ✅ Search
- ✅ CI/CD
- ✅ Authentication
- ✅ API
- ✅ Async
- ✅ Database
- ✅ Security
- ✅ Monitoring
- ✅ Containerization
- ✅ Validation
- ✅ Caching
- ✅ WebSocket
- ✅ Internationalization

## 🛠️ Tech Stack

**Primary Language:** TypeScript

**Frameworks & Libraries:**
- Vite
- jQuery
- Kubernetes
- Jest
- ESLint
- Webpack
- Babel
- Mocha
- Gin
- Docker
- Bootstrap
- React

**Dependencies:**
- `json`
- `sys`
- `pandas`
- `path`
- `url`
- `child_process`
- `js-tiktoken`
- `fs`
- `os`
- `process`
- `https`
- `crypto`
- `in`
- `type`
- `order`
- *... and 58 more*

## 📁 Project Structure

```
└── DesktopCommanderMCP-main/
    ├── .claude/
    │   └── settings.local.json
    ├── .claude-plugin/
    │   └── marketplace.json
    ├── .cursor-plugin/
    │   └── marketplace.json
    ├── .github/
    │   ├── workflows/
    │   │   └── codespell.yml
    │   └── FUNDING.yml
    ├── plugins/
    │   ├── claude/
    │   │   ├── .claude-plugin/
    │   │   │   └── plugin.json
    │   │   ├── skills/
    │   │   │   ├── ai-tools-setup/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── claude-desktop-mcp.md
    │   │   │   │   │   ├── hermes.md
    │   │   │   │   │   └── openclaw.md
    │   │   │   │   └── SKILL.md
    │   │   │   ├── computer-health-check/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── linux.md
    │   │   │   │   │   ├── macos.md
    │   │   │   │   │   └── windows.md
    │   │   │   │   └── SKILL.md
    │   │   │   ├── desktop-commander-overview/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── knowledge-base/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── obsidian-vault/
    │   │   │   │   └── SKILL.md
    │   │   │   └── terminal/
    │   │   │       └── SKILL.md
    │   │   └── README.md
    │   └── cursor/
    │       ├── .cursor-plugin/
    │       │   └── plugin.json
    │       ├── skills/
    │       │   ├── ai-tools-setup/
    │       │   │   ├── references/
    │       │   │   │   ├── claude-desktop-mcp.md
    │       │   │   │   ├── hermes.md
    │       │   │   │   └── openclaw.md
    │       │   │   └── SKILL.md
    │       │   ├── computer-health-check/
    │       │   │   ├── references/
    │       │   │   │   ├── linux.md
    │       │   │   │   ├── macos.md
    │       │   │   │   └── windows.md
    │       │   │   └── SKILL.md
    │       │   ├── desktop-commander-overview/
    │       │   │   └── SKILL.md
    │       │   ├── knowledge-base/
    │       │   │   └── SKILL.md
    │       │   ├── obsidian-vault/
    │       │   │   └── SKILL.md
    │       │   └── terminal/
    │       │       └── SKILL.md
    │       └── README.md
    ├── scripts/
    │   ├── analyze-fuzzy-logs.js
    │   ├── clear-fuzzy-logs.js
    │   ├── count-tokens.js
    │   ├── export-fuzzy-logs.js
    │   ├── ripgrep-wrapper.js
    │   ├── sync-version.js
    │   ├── validate-tools-sync.js
    │   └── view-fuzzy-logs.js
    ├── skills/
    │   ├── ai-tools-setup/
    │   │   ├── references/
    │   │   │   ├── claude-desktop-mcp.md
    │   │   │   ├── hermes.md
    │   │   │   └── openclaw.md
    │   │   └── SKILL.md
    │   ├── computer-health-check/
    │   │   ├── references/
    │   │   │   ├── linux.md
    │   │   │   ├── macos.md
    │   │   │   └── windows.md
    │   │   └── SKILL.md
    │   ├── desktop-commander-overview/
    │   │   └── SKILL.md
    │   ├── knowledge-base/
    │   │   └── SKILL.md
    │   ├── obsidian-vault/
    │   │   └── SKILL.md
    │   └── terminal/
    │       └── SKILL.md
    ├── src/
    │   ├── data/
    │   │   └── onboarding-prompts.json
    │   ├── handlers/
    │   │   ├── edit-search-handlers.ts
    │   │   ├── filesystem-handlers.ts
    │   │   ├── history-handlers.ts
    │   │   ├── index.ts
    │   │   ├── process-handlers.ts
    │   │   ├── search-handlers.ts
    │   │   └── terminal-handlers.ts
    │   ├── npm-scripts/
    │   │   ├── remote.ts
    │   │   ├── setup.ts
    │   │   ├── uninstall.ts
    │   │   └── verify-ripgrep.ts
    │   ├── remote-device/
    │   │   ├── scripts/
    │   │   │   └── blocking-offline-update.js
    │   │   ├── README.md
    │   │   ├── desktop-commander-integration.ts
    │   │   ├── device-authenticator.ts
    │   │   ├── device.ts
    │   │   └── remote-channel.ts
    │   ├── tools/
    │   │   ├── pdf/
    │   │   │   ├── lib/
    │   │   │   │   └── pdf2md.ts
    │   │   │   ├── extract-images.ts
    │   │   │   ├── index.ts
    │   │   │   ├── manipulations.ts
    │   │   │   ├── markdown.ts
    │   │   │   └── utils.ts
    │   │   ├── config.ts
    │   │   ├── edit.ts
    │   │   ├── feedback.ts
    │   │   ├── filesystem.ts
    │   │   ├── fuzzySearch.ts
    │   │   ├── fuzzySearchCore.ts
    │   │   ├── improved-process-tools.ts
    │   │   ├── mime-types.ts
    │   │   ├── process.ts
    │   │   ├── prompts.ts
    │   │   ├── schemas.ts
    │   │   └── usage.ts
    │   ├── types/
    │   │   └── caffeinate.d.ts
    │   ├── ui/
    │   │   ├── config-editor/
    │   │   │   ├── src/
    │   │   │   │   ├── app.ts
    │   │   │   │   ├── array-modal.ts
    │   │   │   │   └── main.ts
    │   │   │   └── index.html
    │   │   ├── file-preview/
    │   │   │   ├── shared/
    │   │   │   │   └── preview-file-types.ts
    │   │   │   ├── src/
    │   │   │   │   ├── components/
    │   │   │   │   │   ├── code-viewer.ts
    │   │   │   │   │   ├── highlighting.ts
    │   │   │   │   │   ├── html-renderer.ts
    │   │   │   │   │   └── markdown-renderer.ts
    │   │   │   │   ├── host/
    │   │   │   │   │   ├── external-actions.ts
    │   │   │   │   │   └── selection-context.ts
    │   │   │   │   ├── markdown/
    │   │   │   │   │   ├── conflict-dialog.ts
    │   │   │   │   │   ├── controller.ts
    │   │   │   │   │   ├── editor.ts
    │   │   │   │   │   ├── linking.ts
    │   │   │   │   │   ├── outline.ts
    │   │   │   │   │   ├── parser.ts
    │   │   │   │   │   ├── preview.ts
    │   │   │   │   │   ├── slugify.ts
    │   │   │   │   │   └── utils.ts
    │   │   │   │   ├── app.ts
    │   │   │   │   ├── directory-controller.ts
    │   │   │   │   ├── document-layout.ts
    │   │   │   │   ├── document-outline.ts
    │   │   │   │   ├── document-workspace.ts
    │   │   │   │   ├── file-type-handlers.ts
    │   │   │   │   ├── image-preview.ts
    │   │   │   │   ├── main.ts
    │   │   │   │   ├── model.ts
    │   │   │   │   ├── panel-actions.ts
    │   │   │   │   ├── path-utils.ts
    │   │   │   │   ├── payload-utils.ts
    │   │   │   │   └── types.ts
    │   │   │   └── index.html
    │   │   ├── shared/
    │   │   │   ├── compact-row.ts
    │   │   │   ├── escape-html.ts
    │   │   │   ├── host-context.ts
    │   │   │   ├── tool-bridge.ts
    │   │   │   ├── tool-shell.ts
    │   │   │   ├── ui-event-tracker.ts
    │   │   │   └── widget-state.ts
    │   │   ├── styles/
    │   │   │   ├── apps/
    │   │   │   │   ├── config-editor.css
    │   │   │   │   └── file-preview.css
    │   │   │   ├── components/
    │   │   │   │   └── compact-row.css
    │   │   │   └── base.css
    │   │   ├── contracts.ts
    │   │   └── resources.ts
    │   ├── utils/
    │   │   ├── files/
    │   │   │   ├── base.ts
    │   │   │   ├── binary.ts
    │   │   │   ├── docx.ts
    │   │   │   ├── excel.ts
    │   │   │   ├── factory.ts
    │   │   │   ├── image.ts
    │   │   │   ├── index.ts
    │   │   │   ├── pdf.ts
    │   │   │   └── text.ts
    │   │   ├── ab-test.ts
    │   │   ├── capture.ts
    │   │   ├── dockerPrompt.ts
    │   │   ├── feature-flags.ts
    │   │   ├── fuzzySearchLogger.ts
    │   │   ├── lineEndingHandler.ts
    │   │   ├── logger.ts
    │   │   ├── mcp-ui-ab-test.ts
    │   │   ├── open-browser.ts
    │   │   ├── process-detection.ts
    │   │   ├── ripgrep-resolver.ts
    │   │   ├── system-info.ts
    │   │   ├── toolHistory.ts
    │   │   ├── trackTools.ts
    │   │   ├── unsupportedParams.ts
    │   │   ├── usageTracker.ts
    │   │   ├── welcome-onboarding.ts
    │   │   └── withTimeout.ts
    │   ├── bootstrap.ts
    │   ├── command-manager.ts
    │   ├── config-field-definitions.ts
    │   ├── config-manager.ts
    │   ├── config.ts
    │   ├── custom-stdio.ts
    │   ├── error-handlers.ts
    │   ├── index.ts
    │   ├── search-manager.ts
    │   ├── server.ts
    │   ├── terminal-manager.ts
    │   ├── types.ts
    │   └── version.ts
    ├── test/
    │   ├── integration/
    │   │   ├── edit-block-performance.js
    │   │   ├── read-file-unknown-params.js
    │   │   ├── run-all-integration-tests.js
    │   │   └── terminal-output-buffer-leak.js
    │   ├── repro/
    │   │   ├── test-bootstrap-threadpool.js
    │   │   ├── test-dc-tracking-gate.js
    │   │   ├── test-env-threadpool-timing.js
    │   │   ├── test-interact-join-stall.js
    │   │   ├── test-process-wait-client-cap.js
    │   │   ├── test-read-abort-frees-thread.js
    │   │   ├── test-start-process-timeout-block.js
    │   │   ├── test-threadpool-starvation.js
    │   │   └── test-withtimeout-leak.js
    │   ├── test_output/
    │   │   └── file_with_1500_lines.txt
    │   ├── ab-test.test.js
    │   ├── enhanced-repl-example.js
    │   ├── large_test_file.txt
    │   ├── modified-test.js
    │   ├── repl-via-terminal-example.js
    │   ├── run-all-tests.js
    │   ├── simple-node-repl-test.js
    │   ├── simple-python-test.js
    │   ├── simple-repl-test.js
    │   ├── test-allowed-directories.js
    │   ├── test-blocked-commands.js
    │   ├── test-blocklist-bypass.js
    │   ├── test-conditional-tools.js
    │   ├── test-default-shell.js
    │   ├── test-directory-creation.js
    │   ├── test-edit-block-line-endings.js
    │   ├── test-edit-block-occurrences.js
    │   ├── test-enhanced-repl.js
    │   ├── test-error-sanitization.js
    │   ├── test-excel-files.js
    │   ├── test-feature-flags-timeout.js
    │   ├── test-file-handlers.js
    │   ├── test-file-preview-directory-runtime.js
    │   ├── test-file-preview-image-runtime.js
    │   ├── test-home-directory.js
    │   ├── test-line-count.js
    │   ├── test-literal-search.js
    │   ├── test-markdown-editor-edit-diff.js
    │   ├── test-markdown-editor-roundtrip.js
    │   ├── test-markdown-preview.js
    │   ├── test-negative-offset-analysis.js
    │   ├── test-negative-offset-readfile.js
    │   ├── test-node-repl.js
    │   ├── test-nonblocking-config-save.js
    │   ├── test-onboarding-injection-flag.js
    │   ├── test-pdf-chrome-cache.js
    │   ├── test-pdf-creation.js
    │   ├── test-pdf-parsing.js
    │   ├── test-process-pagination.js
    │   ├── test-read-abort-timeout.js
    │   ├── test-read-completed-process.js
    │   ├── test-remote-channel-reconnect.js
    │   ├── test-repl-interaction.js
    │   ├── test-search-code-edge-cases.js
    │   ├── test-search-code.js
    │   ├── test-symlink-security.js
    │   ├── test-telemetry-handling.js
    │   ├── test-ui-event-tracking.js
    │   ├── test-widget-state-runtime.js
    │   ├── test.js
    │   ├── test_enhanced_read.js
    │   ├── test_improved_search_truncation.js
    │   └── test_search_truncation.js
    ├── CLINE_NOTIFICATION_PROBLEM.md
    ├── CUSTOM_STDIO_EXPLANATION.md
    ├── FAQ.md
    ├── PRIVACY.md
    ├── PUBLISH.md
    ├── README.md
    ├── SECURITY.md
    ├── config.json
    ├── gemini-extension.json
    ├── install-docker.sh
    ├── install.sh
    ├── manifest.template.json
    ├── package-lock.json
    ├── package.json
    ├── plugin.yaml
    ├── server.json
    ├── server.yaml
    ├── setup-claude-server.js
    ├── smithery.yaml
    ├── test-listener-bug.js
    ├── track-installation.js
    ├── tsconfig.json
    └── uninstall-claude-server.js
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/username/project.git

# Navigate to the project directory
cd project

# Install dependencies
npm install
```
## 💻 Usage

### Quick Start

```bash
npm start
```

### Example

```json
{
  "name": "desktop-commander",
  "displayName": "Desktop Commander",
  "owner": {
    "name": "Desktop Commander",
    "email": "es@desktopcommander.app"
  },
  "metadata": {
    "description": "MCP server for terminal, command-line access, process management, and file operations across text, code, PDF, DOCX, Excel, images, and structured data",
    "version": "0.2.0"
```

## 📊 Statistics

| Metric | Value |
|--------|-------|
| Total Files | 267 |
| Total Lines | 70 495 |
| Code Lines | 62 372 |
| Comment Lines | 8 123 |
| Functions | 983 |
| Classes | 28 |
| Languages Used | 9 |
| Frameworks | 12 |
| Code/Total Ratio | 88.5% |
| Has Tests | ✅ |
| Has Documentation | ✅ |

### Language Breakdown

```
TypeScript      █████████ 43.1%
JavaScript      ██████ 29.2%
Markdown        ███ 17.2%
JSON            █ 4.9%
YAML             1.9%
CSS              1.5%
Shell            0.7%
HTML             0.7%
TXT              0.7%
```

## 🧪 Testing

This project includes a comprehensive test suite. To run tests:

```bash
npm test
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ using <a href="https://github.com">Synopsi.ai</a>
</p>

<p align="center">
  ⭐️ If you find this project useful, please consider giving it a star!
</p>
