# Verilog-HDL/SystemVerilog Extension - Documentation Index

Welcome to the comprehensive documentation for the Verilog-HDL/SystemVerilog extension for Visual Studio Code.

## Documentation Overview

This documentation suite provides complete information about all public APIs, functions, components, and features of the extension.

## Documentation Files

### 📘 [API Documentation](API_DOCUMENTATION.md)
**Comprehensive API reference for developers and advanced users**

- Extension activation and lifecycle
- Commands API
- Configuration API (all settings)
- Language support details
- Linting API (all linters)
- Language Server API
- Formatting API
- Ctags Integration API
- Usage examples
- Troubleshooting guide

**Use this when:**
- Integrating the extension programmatically
- Configuring advanced features
- Understanding extension architecture
- Troubleshooting issues

### 📝 [Snippets Documentation](SNIPPETS_DOCUMENTATION.md)
**Complete reference for all code snippets**

- Verilog-HDL snippets
- SystemVerilog snippets
- Bluespec SystemVerilog snippets
- Usage instructions
- Placeholder syntax
- Complete snippet list

**Use this when:**
- Learning available code snippets
- Understanding snippet syntax
- Customizing snippets

### ⚡ [Quick Reference Guide](QUICK_REFERENCE.md)
**Quick lookup for common tasks**

- Command shortcuts
- Configuration templates
- Language IDs
- File extensions
- Common snippets
- Troubleshooting quick fixes

**Use this when:**
- Need quick configuration examples
- Looking up language IDs or extensions
- Quick troubleshooting

## Quick Start

### Installation

Install from:
- [VS Code Marketplace](https://marketplace.visualstudio.com/items/mshr-h.VerilogHDL)
- [Open VSX Registry](https://open-vsx.org/extension/mshr-h/veriloghdl)

### Basic Configuration

```json
{
    "verilog.linting.linter": "iverilog",
    "verilog.ctags.path": "ctags"
}
```

### First Steps

1. Open a `.v` or `.sv` file
2. Extension activates automatically
3. Configure your linter (see [API Documentation](API_DOCUMENTATION.md))
4. Start coding with snippets (see [Snippets Documentation](SNIPPETS_DOCUMENTATION.md))

## Extension Features

### Core Features

- ✅ **Syntax Highlighting** - Full support for Verilog-HDL, SystemVerilog, Bluespec SystemVerilog, VHDL, and constraint files
- ✅ **Code Snippets** - 50+ snippets for rapid development
- ✅ **Linting** - Integration with 4+ linting tools
- ✅ **Formatting** - Code formatting support (experimental)
- ✅ **Language Servers** - Multiple Language Server Protocol support (experimental)
- ✅ **Ctags Integration** - Advanced code navigation and IntelliSense

### Supported Languages

| Language | Extensions | Status |
|----------|------------|--------|
| Verilog-HDL | `.v`, `.vh`, `.vl` | ✅ Full Support |
| SystemVerilog | `.sv`, `.svh`, `.SV` | ✅ Full Support |
| Bluespec SystemVerilog | `.bsv`, `.BSV` | ✅ Full Support |
| VHDL | `.vhd`, `.vhdl`, `.vho` | ✅ Syntax Highlighting |
| UCF Constraints | `.ucf` | ✅ Syntax Highlighting |
| SDC Constraints | `.sdc` | ✅ Syntax Highlighting |
| XDC Constraints | `.xdc` | ✅ Syntax Highlighting |
| Verilog Filelist | `.f` | ✅ Syntax Highlighting |

### Supported Linters

| Linter | Languages | Status |
|--------|-----------|--------|
| Icarus Verilog | Verilog, SystemVerilog | ✅ Stable |
| Verilator | Verilog, SystemVerilog | ✅ Stable |
| Modelsim | Verilog, SystemVerilog | ✅ Stable |
| Xvlog | Verilog, SystemVerilog | ✅ Stable |

### Supported Language Servers

| Language Server | Languages | Status |
|----------------|-----------|--------|
| svls | SystemVerilog | ⚠️ Experimental |
| veridian | SystemVerilog | ⚠️ Experimental |
| HDL Checker | Verilog, SystemVerilog, VHDL | ⚠️ Experimental |

### Supported Formatters

| Formatter | Languages | Status |
|-----------|-----------|--------|
| verilog-format | Verilog-HDL | ⚠️ Experimental |
| iStyle | Verilog-HDL | ⚠️ Experimental |
| verible-verilog-format | Verilog-HDL, SystemVerilog | ⚠️ Experimental |

## Documentation Structure

```
Documentation/
├── DOCUMENTATION_INDEX.md    (This file - Start here!)
├── API_DOCUMENTATION.md       (Complete API reference)
├── SNIPPETS_DOCUMENTATION.md  (All code snippets)
└── QUICK_REFERENCE.md         (Quick lookup guide)
```

## Common Tasks

### Setting Up Linting

1. Install a linter (e.g., Icarus Verilog)
2. Add to PATH or configure path in settings
3. Set `verilog.linting.linter` to your linter
4. Configure linter-specific options

**See:** [API Documentation - Linting API](API_DOCUMENTATION.md#linting-api)

### Setting Up Ctags

1. Install Universal Ctags
2. Add to PATH or set `verilog.ctags.path`
3. Extension automatically uses Ctags for IntelliSense

**See:** [API Documentation - Ctags Integration API](API_DOCUMENTATION.md#ctags-integration-api)

### Using Code Snippets

1. Type snippet prefix (e.g., `module`)
2. Press Tab to expand
3. Navigate placeholders with Tab
4. Edit values as needed

**See:** [Snippets Documentation](SNIPPETS_DOCUMENTATION.md)

### Configuring Language Servers

1. Install Language Server binary
2. Enable in settings: `verilog.languageServer.<server>.enabled = true`
3. Set path if not in PATH

**See:** [API Documentation - Language Server API](API_DOCUMENTATION.md#language-server-api)

## Examples

### Example 1: Basic Verilog Project

```json
// .vscode/settings.json
{
    "verilog.linting.linter": "iverilog",
    "verilog.linting.iverilog.arguments": "-Wall -g2005",
    "verilog.linting.iverilog.includePath": [
        "${workspaceFolder}/include"
    ],
    "verilog.ctags.path": "ctags"
}
```

### Example 2: SystemVerilog with Language Server

```json
{
    "verilog.linting.linter": "verilator",
    "verilog.languageServer.svls.enabled": true,
    "verilog.formatting.systemVerilog.formatter": "verible-verilog-format"
}
```

### Example 3: Multi-Language Project

```json
{
    "verilog.linting.linter": "iverilog",
    "verilog.languageServer.hdlChecker.enabled": true,
    "verilog.formatting.verilogHDL.formatter": "iStyle"
}
```

## Getting Help

### Documentation

- **API Reference:** [API_DOCUMENTATION.md](API_DOCUMENTATION.md)
- **Snippets:** [SNIPPETS_DOCUMENTATION.md](SNIPPETS_DOCUMENTATION.md)
- **Quick Reference:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md)

### Resources

- **GitHub Repository:** https://github.com/mshr-h/vscode-verilog-hdl-support
- **Issues:** https://github.com/mshr-h/vscode-verilog-hdl-support/issues
- **VS Code Marketplace:** https://marketplace.visualstudio.com/items/mshr-h.VerilogHDL

### Logs

View extension logs:
1. Open Output panel (`Ctrl+Shift+U` or `View` → `Output`)
2. Select "Verilog" from dropdown
3. Review error messages and debug information

## Version Information

- **Extension Version:** 1.10.0
- **Minimum VS Code Version:** 1.74.0
- **Documentation Version:** 1.0

## Contributing

Contributions are welcome! See the [Contributing Guidelines](https://github.com/mshr-h/vscode-verilog-hdl-support/blob/HEAD/CONTRIBUTING.md) in the repository.

## License

See the LICENSE file in the extension package.

---

**Last Updated:** Based on extension version 1.10.0  
**Documentation Maintained By:** Extension Documentation Suite
