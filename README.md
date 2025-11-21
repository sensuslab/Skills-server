# SensusSkillsLab

**Extensible MCP Server Framework for AI Customization**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL%203.0-blue.svg)](LICENSE)
[![Development Status](https://img.shields.io/badge/status-in%20development-yellow)](https://github.com/sensuslab/Skills-server)
[![Based on DollhouseMCP](https://img.shields.io/badge/based%20on-DollhouseMCP-green)](https://github.com/DollhouseMCP/mcp-server)

> **🚧 Development Status**: This project is actively under development. While the core server functionality is fully operational, the element library is being built out. All server features work as expected - you can create and use custom personas, skills, agents, templates, memories, and ensembles.

---

## Overview

SensusSkillsLab is a Model Context Protocol (MCP) server that provides a flexible, extensible framework for customizing AI interactions through modular elements. Build comprehensive AI experiences by creating and combining **Personas**, **Skills**, **Agents**, **Templates**, **Memories**, and **Ensembles**.

This project is derived from [DollhouseMCP](https://github.com/DollhouseMCP/mcp-server) and maintains all core server functionality while providing a clean slate for building your own element collections.

---

## Key Features

- 🎭 **Personas** - Define behavioral profiles and communication styles
- 🎯 **Skills** - Add specific capabilities and expertise domains
- 🤖 **Agents** - Create autonomous task-oriented entities
- 📋 **Templates** - Build reusable content structures
- 🧠 **Memories** - Store persistent context across sessions
- 🎼 **Ensembles** - Orchestrate multi-element workflows
- 🔒 **Enterprise Security** - Multi-layer validation and protection
- 📦 **Portfolio Management** - Local-first with optional GitHub sync

---

## Quick Start

### Installation

```bash
# Install from npm (when published)
npm install -g @sensusskillslab/mcp-server

# Or build from source
git clone https://github.com/sensuslab/Skills-server.git
cd Skills-server
npm install && npm run build
```

### Configuration

Add to Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "sensusskillslab": {
      "command": "npx",
      "args": ["-y", "@sensusskillslab/mcp-server"]
    }
  }
}
```

### Creating Your First Element

```bash
# Copy a template
cp data/personas/TEMPLATE-persona.md ~/.sensus/portfolio/personas/my-persona.md

# Edit with your favorite editor
vim ~/.sensus/portfolio/personas/my-persona.md

# Activate in Claude
# Use MCP tool: activate_persona({ name: "my-persona" })
```

---

## Documentation

- **[ELEMENT_CREATION_GUIDE.md](ELEMENT_CREATION_GUIDE.md)** - Comprehensive guide to creating all element types
- **Template Files** - In `data/` directory for personas, skills, agents, templates, memories, and ensembles
- **[DollhouseMCP Docs](https://github.com/DollhouseMCP/mcp-server)** - Original project documentation for in-depth technical details

---

## Element Types

| Type | Purpose | Example Use Cases |
|------|---------|-------------------|
| **Personas** | Behavioral profiles | Technical expert, creative writer, business analyst |
| **Skills** | Capabilities | Code review, data analysis, translation |
| **Agents** | Autonomous tasks | Quality monitoring, security scanning, task tracking |
| **Templates** | Content structures | Email formats, reports, documentation |
| **Memories** | Persistent context | Project info, learning progress, preferences |
| **Ensembles** | Multi-element workflows | Security analysis team, development workflow |

---

## Architecture

```
SensusSkillsLab MCP Server
├── Portfolio Manager (Element storage & retrieval)
├── Element Management (CRUD operations)
├── Activation System (Dynamic loading)
├── Security Framework (Multi-layer validation)
├── GitHub Integration (Sync & collaboration)
└── MCP Protocol (41 tools for management)
```

---

## Development Status

### ✅ Fully Functional
- Core MCP server (41 operational tools)
- Element CRUD operations
- Activation/deactivation system
- Portfolio management
- GitHub integration
- Security framework
- Template files for all types

### 🚧 In Development
- Pre-built element library
- Community collection
- Web-based editor
- Tutorial content

---

## Contributing

We welcome contributions! Ways to help:

1. **Create Elements** - Build and share your personas, skills, agents
2. **Improve Docs** - Make guides clearer
3. **Report Bugs** - Open issues
4. **Submit PRs** - Fix bugs or add features

```bash
# Development setup
git clone https://github.com/sensuslab/Skills-server.git
cd Skills-server
npm install
npm test
npm run build
```

---

## Attribution

SensusSkillsLab is derived from **[DollhouseMCP](https://github.com/DollhouseMCP/mcp-server)** by Mick Darling and contributors.

### What We Changed
- Rebranded as SensusSkillsLab
- Removed bundled examples
- Provided comprehensive templates
- Updated documentation
- Maintained all functionality

---

## License

**AGPL-3.0-or-later** - Same as original DollhouseMCP

This ensures:
- ✅ Free to use, modify, distribute
- ✅ Source code must be disclosed
- ✅ Attribution to original authors
- ✅ Copyleft protection maintained

See [LICENSE](LICENSE) for complete terms.

---

## Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/sensuslab/Skills-server/issues)
- **Documentation**: See ELEMENT_CREATION_GUIDE.md
- **Original Project**: [DollhouseMCP](https://github.com/DollhouseMCP/mcp-server)

---

## Roadmap

**Short Term**
- Expand template examples
- Create video tutorials
- Build sample collections

**Medium Term**
- Web-based element editor
- Community marketplace
- Enhanced GitHub integration

**Long Term**
- Multi-user management
- Enterprise features
- ML-powered recommendations

---

**SensusSkillsLab** - Build Your AI Experience

Based on [DollhouseMCP](https://github.com/DollhouseMCP/mcp-server) | Licensed under [AGPL-3.0-or-later](LICENSE)

[Report Bug](https://github.com/sensuslab/Skills-server/issues) · [Request Feature](https://github.com/sensuslab/Skills-server/issues) · [Documentation](ELEMENT_CREATION_GUIDE.md)
