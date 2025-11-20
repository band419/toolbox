# Verilog-HDL/SystemVerilog Extension API Documentation

## Table of Contents

1. [Overview](#overview)
2. [Extension Activation](#extension-activation)
3. [Commands API](#commands-api)
4. [Configuration API](#configuration-api)
5. [Language Support](#language-support)
6. [Linting API](#linting-api)
7. [Language Server API](#language-server-api)
8. [Formatting API](#formatting-api)
9. [Ctags Integration API](#ctags-integration-api)
10. [Usage Examples](#usage-examples)

---

## Overview

The Verilog-HDL/SystemVerilog extension provides comprehensive support for hardware description languages in Visual Studio Code. It includes syntax highlighting, code snippets, linting, formatting, and language server integration.

**Extension ID:** `mshr-h.VerilogHDL`  
**Version:** 1.10.0  
**Minimum VS Code Version:** 1.74.0

### Supported Languages

- **Verilog-HDL** (`.v`, `.vh`, `.vl`)
- **SystemVerilog** (`.sv`, `.svh`, `.SV`)
- **Bluespec SystemVerilog** (`.bsv`, `.BSV`)
- **VHDL** (`.vhd`, `.vhdl`, `.vho`)
- **UCF Constraints** (`.ucf`)
- **SDC Constraints** (`.sdc`)
- **XDC Constraints** (`.xdc`)
- **Verilog Filelists** (`.f`)

---

## Extension Activation

### Activation Events

The extension activates automatically when any supported language file is opened:

```typescript
activationEvents: [
  "onLanguage:verilog",
  "onLanguage:systemverilog",
  "onLanguage:bsv",
  "onLanguage:vhdl",
  "onLanguage:ucf",
  "onLanguage:sdc",
  "onLanguage:xdc",
  "onLanguage:verilog-filelist"
]
```

### Entry Point

- **Main Module:** `./dist/main.js`
- **Activation Function:** Automatically called by VS Code when activation events are triggered

---

## Commands API

The extension provides the following commands that can be invoked programmatically or through the command palette.

### `verilog.instantiateModule`

Instantiates a module from your workspace into the current file.

**Command ID:** `verilog.instantiateModule`  
**Title:** "Verilog: Instantiate Module"

**Usage:**
```typescript
// In VS Code extension or command palette
vscode.commands.executeCommand('verilog.instantiateModule');
```

**Behavior:**
- Prompts user to select a module from available modules in the workspace
- Uses Ctags to discover available modules
- Generates module instantiation code in the current editor
- Inserts the instantiation at the current cursor position

**Example:**
```verilog
// User selects "counter" module
// Extension generates:
counter inst_counter (
    .clk(clk),
    .rst(rst),
    .count(count)
);
```

### `verilog.lint`

Manually triggers the linting process for the current file or workspace.

**Command ID:** `verilog.lint`  
**Title:** "Verilog: Rerun lint tool"

**Usage:**
```typescript
// In VS Code extension or command palette
vscode.commands.executeCommand('verilog.lint');
```

**Behavior:**
- Runs the configured linter on the current file or workspace
- Displays diagnostics in the Problems panel
- Useful when code is changed externally or after configuration changes

**Example:**
```json
// In keybindings.json
{
    "key": "ctrl+shift+l",
    "command": "verilog.lint"
}
```

---

## Configuration API

All configuration settings are under the `verilog` namespace and can be accessed programmatically or through VS Code settings.

### Linting Configuration

#### `verilog.linting.linter`

Selects the linter to use for code analysis.

**Type:** `string`  
**Enum Values:** `"xvlog"` | `"iverilog"` | `"verilator"` | `"modelsim"` | `"none"`  
**Default:** `"none"`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.linter": "iverilog"
}
```

#### `verilog.linting.path`

Path to the linter executable if not in PATH.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.path": "/usr/local/bin/iverilog"
}
```

### Icarus Verilog Configuration

#### `verilog.linting.iverilog.arguments`

Additional command-line arguments for Icarus Verilog.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.iverilog.arguments": "-Wall -g2005"
}
```

**Note:** The `-t null` argument is automatically added by the extension.

#### `verilog.linting.iverilog.includePath`

Array of include directory paths for Icarus Verilog.

**Type:** `string[]`  
**Default:** `[]`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.iverilog.includePath": [
        "${workspaceFolder}/include",
        "${workspaceFolder}/src/common"
    ]
}
```

**Note:** Paths are passed as `-I <directory_path>` arguments.

#### `verilog.linting.iverilog.verilogHDL.standard`

Verilog-HDL standard version for Icarus Verilog.

**Type:** `string`  
**Enum Values:** `"Verilog-95"` | `"Verilog-2001"` | `"Verilog-2005"`  
**Default:** `"Verilog-2005"`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.iverilog.verilogHDL.standard": "Verilog-2001"
}
```

#### `verilog.linting.iverilog.systemVerilog.standard`

SystemVerilog standard version for Icarus Verilog.

**Type:** `string`  
**Enum Values:** `"SystemVerilog2005"` | `"SystemVerilog2009"` | `"SystemVerilog2012"`  
**Default:** `"SystemVerilog2012"`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.iverilog.systemVerilog.standard": "SystemVerilog2012"
}
```

#### `verilog.linting.iverilog.runAtFileLocation`

Run Icarus Verilog from the file's directory instead of workspace root.

**Type:** `boolean`  
**Default:** `false`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.iverilog.runAtFileLocation": true
}
```

**Note:** When enabled, `include` paths should be relative to the current file.

### Verilator Configuration

#### `verilog.linting.verilator.arguments`

Additional command-line arguments for Verilator.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.verilator.arguments": "-Wall -Wno-UNOPTFLAT"
}
```

**Note:** The `--lint-only -I<document folder>` arguments are automatically added.

#### `verilog.linting.verilator.includePath`

Array of include directory paths for Verilator.

**Type:** `string[]`  
**Default:** `[]`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.verilator.includePath": [
        "${workspaceFolder}/include"
    ]
}
```

**Note:** Paths are passed as `-I<directory_path>` arguments.

#### `verilog.linting.verilator.runAtFileLocation`

Run Verilator from the file's directory instead of workspace root.

**Type:** `boolean`  
**Default:** `false`  
**Scope:** Window

#### `verilog.linting.verilator.useWSL`

Run Verilator under Windows Subsystem for Linux (WSL).

**Type:** `boolean`  
**Default:** `false`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.verilator.useWSL": true
}
```

**Note:** Paths are automatically converted to WSL paths using `wslpath`.

### Modelsim Configuration

#### `verilog.linting.modelsim.arguments`

Additional command-line arguments for Modelsim.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.modelsim.arguments": "-voptargs=+acc"
}
```

#### `verilog.linting.modelsim.work`

Work library name for Modelsim.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.modelsim.work": "work"
}
```

#### `verilog.linting.modelsim.runAtFileLocation`

Run Modelsim from the file's directory instead of workspace root.

**Type:** `boolean`  
**Default:** `false`  
**Scope:** Window

### Xvlog Configuration

#### `verilog.linting.xvlog.arguments`

Additional command-line arguments for Xilinx xvlog.

**Type:** `string`  
**Default:** `""`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.xvlog.arguments": "-sv"
}
```

**Note:** The `--nolog` argument is automatically added.

#### `verilog.linting.xvlog.includePath`

Array of include directory paths for xvlog.

**Type:** `string[]`  
**Default:** `[]`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.linting.xvlog.includePath": [
        "${workspaceFolder}/include"
    ]
}
```

**Note:** Paths are passed as `-i <directory_path>` arguments.

### Ctags Configuration

#### `verilog.ctags.path`

Path to Universal Ctags executable.

**Type:** `string`  
**Default:** `"none"`  
**Scope:** Window

**Usage:**
```json
{
    "verilog.ctags.path": "/usr/local/bin/ctags"
}
```

**Note:** If Ctags is in your PATH, you can set this to `"ctags"` or leave it as `"none"` to use PATH.

---

## Language Support

### Language Registration

The extension registers the following languages with VS Code:

#### Verilog-HDL

- **Language ID:** `verilog`
- **Aliases:** `Verilog`, `verilog`
- **File Extensions:** `.v`, `.vh`, `.vl`
- **Configuration:** `./configs/verilog.configuration.json`
- **Grammar:** `./syntaxes/verilog.tmLanguage.json`

#### SystemVerilog

- **Language ID:** `systemverilog`
- **Aliases:** `System Verilog`, `systemverilog`
- **File Extensions:** `.sv`, `.svh`, `.SV`
- **Configuration:** `./configs/systemverilog.configuration.json`
- **Grammar:** `./syntaxes/systemverilog.tmLanguage.json`

#### Bluespec SystemVerilog

- **Language ID:** `bsv`
- **Aliases:** `BluespecSystemVerilog`, `Bluespec SystemVerilog`, `BSV`
- **File Extensions:** `.bsv`, `.BSV`
- **Configuration:** `./configs/BSV.configuration.json`
- **Grammar:** `./syntaxes/BSV.tmLanguage.json`

#### VHDL

- **Language ID:** `vhdl`
- **Aliases:** `VHDL`, `vhdl`
- **File Extensions:** `.vhd`, `.vhdl`, `.vho`
- **Configuration:** `./configs/vhdl.configuration.json`
- **Grammar:** `./syntaxes/vhdl.tmLanguage.json`

#### UCF Constraints

- **Language ID:** `ucf`
- **Aliases:** `vivado ucf`, `ucf constraints`
- **File Extensions:** `.ucf`
- **Configuration:** `./configs/ucfconstraints.configuration.json`
- **Grammar:** `./syntaxes/ucf.tmLanguage.json`

#### SDC Constraints

- **Language ID:** `sdc`
- **Aliases:** `Synopsys Design Constraints`
- **File Extensions:** `.sdc`
- **Configuration:** `./configs/sdc.configuration.json`
- **Grammar:** `./syntaxes/sdc.tmLanguage.json`

#### XDC Constraints

- **Language ID:** `xdc`
- **Aliases:** `Xilinx Design Constraints`
- **File Extensions:** `.xdc`
- **Configuration:** `./configs/sdc.configuration.json`
- **Grammar:** `./syntaxes/sdc.tmLanguage.json`

#### Verilog Filelist

- **Language ID:** `verilog-filelist`
- **Aliases:** `Verilog Filelist`, `verilog-filelist`
- **File Extensions:** `.f`
- **Configuration:** `./configs/verilog-filelist.configuration.json`
- **Grammar:** `./syntaxes/verilog-filelist.tmLanguage.json`

### Markdown Code Block Support

The extension injects syntax highlighting for Verilog and SystemVerilog code blocks in Markdown files:

```markdown
```verilog
module example;
    // Syntax highlighted code
endmodule
```

```systemverilog
class example;
    // Syntax highlighted code
endclass
```
```

---

## Linting API

### Linter Integration

The extension integrates with multiple linting tools to provide real-time code analysis and error reporting.

### Supported Linters

#### 1. Icarus Verilog (`iverilog`)

**Executable:** `iverilog`  
**Supported Standards:**
- Verilog-95 (IEEE1364-1995)
- Verilog-2001 (IEEE1364-2001)
- Verilog-2005 (IEEE1364-2005)
- SystemVerilog2005 (IEEE1800-2005)
- SystemVerilog2009 (IEEE1800-2009)
- SystemVerilog2012 (IEEE1800-2012)

**Configuration Example:**
```json
{
    "verilog.linting.linter": "iverilog",
    "verilog.linting.iverilog.arguments": "-Wall",
    "verilog.linting.iverilog.includePath": [
        "${workspaceFolder}/include"
    ],
    "verilog.linting.iverilog.verilogHDL.standard": "Verilog-2005",
    "verilog.linting.iverilog.systemVerilog.standard": "SystemVerilog2012"
}
```

#### 2. Verilator (`verilator`)

**Executable:** `verilator`  
**Features:**
- Fast linting
- WSL support
- Include path support

**Configuration Example:**
```json
{
    "verilog.linting.linter": "verilator",
    "verilog.linting.verilator.arguments": "-Wall -Wno-UNOPTFLAT",
    "verilog.linting.verilator.includePath": [
        "${workspaceFolder}/include"
    ],
    "verilog.linting.verilator.useWSL": false
}
```

#### 3. Modelsim (`modelsim`)

**Executable:** `vlog` (Modelsim)  
**Features:**
- Work library support
- Custom arguments

**Configuration Example:**
```json
{
    "verilog.linting.linter": "modelsim",
    "verilog.linting.modelsim.arguments": "-voptargs=+acc",
    "verilog.linting.modelsim.work": "work",
    "verilog.linting.modelsim.runAtFileLocation": false
}
```

#### 4. Xilinx xvlog (`xvlog`)

**Executable:** `xvlog`  
**Features:**
- Xilinx-specific linting
- Include path support

**Configuration Example:**
```json
{
    "verilog.linting.linter": "xvlog",
    "verilog.linting.xvlog.arguments": "-sv",
    "verilog.linting.xvlog.includePath": [
        "${workspaceFolder}/include"
    ]
}
```

### Linting Behavior

- **Automatic Linting:** Runs automatically on file save
- **Manual Linting:** Use `verilog.lint` command
- **Diagnostics:** Errors and warnings appear in VS Code Problems panel
- **File Scope:** By default, linting runs from workspace root; can be configured to run from file location

---

## Language Server API

The extension supports multiple Language Servers for enhanced IDE features like autocomplete, go-to-definition, and semantic analysis.

### Supported Language Servers

#### 1. svls

**Language:** SystemVerilog only  
**Repository:** [dalance/svls](https://github.com/dalance/svls)

**Configuration:**
```json
{
    "verilog.languageServer.svls.enabled": true,
    "verilog.languageServer.svls.path": "svls"
}
```

**Features:**
- Autocomplete
- Go to Definition
- Hover information
- Semantic highlighting

#### 2. veridian

**Language:** SystemVerilog only  
**Repository:** [vivekmalneedi/veridian](https://github.com/vivekmalneedi/veridian)

**Configuration:**
```json
{
    "verilog.languageServer.veridian.enabled": true,
    "verilog.languageServer.veridian.path": "veridian"
}
```

**Features:**
- Advanced SystemVerilog support
- Real-time error checking

#### 3. HDL Checker

**Languages:** Verilog-HDL, SystemVerilog, VHDL  
**Repository:** [suoto/hdl_checker](https://github.com/suoto/hdl_checker)

**Configuration:**
```json
{
    "verilog.languageServer.hdlChecker.enabled": true,
    "verilog.languageServer.hdlChecker.path": "hdl_checker"
}
```

**Features:**
- Multi-language support
- Comprehensive error checking
- Cross-language references

### Language Server Configuration

**Note:** Language Server support is experimental. Multiple servers can be enabled simultaneously.

**Configuration Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `verilog.languageServer.svls.enabled` | `boolean` | `false` | Enable svls Language Server |
| `verilog.languageServer.svls.path` | `string` | `"svls"` | Path to svls binary |
| `verilog.languageServer.veridian.enabled` | `boolean` | `false` | Enable veridian Language Server |
| `verilog.languageServer.veridian.path` | `string` | `"veridian"` | Path to veridian binary |
| `verilog.languageServer.hdlChecker.enabled` | `boolean` | `false` | Enable HDL Checker Language Server |
| `verilog.languageServer.hdlChecker.path` | `string` | `"hdl_checker"` | Path to hdl_checker binary |

---

## Formatting API

The extension provides experimental support for code formatting using external formatters.

### Supported Formatters

#### Verilog-HDL Formatters

1. **verilog-format**
   - Repository: [ericsonj/verilog-format](https://github.com/ericsonj/verilog-format)
   - Configuration file support

2. **iStyle**
   - Repository: [thomasrussellmurphy/istyle-verilog-formatter](https://github.com/thomasrussellmurphy/istyle-verilog-formatter)
   - Multiple style options (ANSI, K&R, GNU, Indent only)

3. **verible-verilog-format**
   - Repository: [chipsalliance/verible](https://github.com/chipsalliance/verible)
   - Google's Verible formatter

#### SystemVerilog Formatters

1. **verible-verilog-format**
   - Same as Verilog-HDL formatter
   - Supports SystemVerilog syntax

### Formatting Configuration

#### Verilog-HDL Formatter Selection

```json
{
    "verilog.formatting.verilogHDL.formatter": "verilog-format"
}
```

**Options:** `"verilog-format"` | `"iStyle"` | `"verible-verilog-format"`

#### SystemVerilog Formatter Selection

```json
{
    "verilog.formatting.systemVerilog.formatter": "verible-verilog-format"
}
```

**Options:** `"verible-verilog-format"`

#### verilog-format Configuration

```json
{
    "verilog.formatting.verilogFormat.path": "verilog-format",
    "verilog.formatting.verilogFormat.settings": "${env:HOME}/.verilog-format.properties"
}
```

#### iStyle Configuration

```json
{
    "verilog.formatting.iStyleVerilogFormatter.path": "iStyle",
    "verilog.formatting.iStyleVerilogFormatter.arguments": "",
    "verilog.formatting.iStyleVerilogFormatter.style": "Indent only"
}
```

**Style Options:** `"ANSI"` | `"K&R"` | `"GNU"` | `"Indent only"`

#### verible-verilog-format Configuration

```json
{
    "verilog.formatting.veribleVerilogFormatter.path": "verible-verilog-format",
    "verilog.formatting.veribleVerilogFormatter.arguments": ""
}
```

### Using Formatting

**Command:** Format Document (`Shift+Alt+F` or `Shift+Option+F` on macOS)

**Note:** Currently supports entire file formatting only. Selected range formatting is not yet supported.

---

## Ctags Integration API

The extension uses Universal Ctags to provide advanced code navigation and completion features.

### Features Provided by Ctags

1. **Autocomplete**
   - Module names
   - Signal names
   - Function names
   - Port names

2. **Document Symbols Outline**
   - Hierarchical view of modules, functions, and signals
   - Quick navigation within files

3. **Hover Information**
   - Variable declarations
   - Module definitions
   - Function signatures

4. **Go to Definition**
   - Jump to symbol definitions
   - Peek definition support

5. **Module Instantiation**
   - Automatic module instantiation code generation

### Ctags Configuration

```json
{
    "verilog.ctags.path": "ctags"
}
```

**Note:** Use Universal Ctags (not Exuberant Ctags) for best SystemVerilog support.

### Installation

- **Windows:** [ctags-win32](https://github.com/universal-ctags/ctags-win32)
- **Linux:** Follow [autotools installation](https://github.com/universal-ctags/ctags/blob/master/docs/autotools.rst)
- **macOS:** `brew install universal-ctags`

### How It Works

1. Extension automatically runs Ctags on workspace files
2. Tags are stored in memory (not as files)
3. Tags are updated when files change
4. Provides IntelliSense-like features for HDL code

---

## Usage Examples

### Example 1: Basic Setup with Icarus Verilog

```json
{
    "verilog.linting.linter": "iverilog",
    "verilog.linting.iverilog.arguments": "-Wall -g2005",
    "verilog.linting.iverilog.includePath": [
        "${workspaceFolder}/include",
        "${workspaceFolder}/src/common"
    ],
    "verilog.ctags.path": "ctags"
}
```

### Example 2: SystemVerilog with Language Server

```json
{
    "verilog.linting.linter": "verilator",
    "verilog.linting.verilator.arguments": "-Wall",
    "verilog.languageServer.svls.enabled": true,
    "verilog.languageServer.svls.path": "svls",
    "verilog.formatting.systemVerilog.formatter": "verible-verilog-format"
}
```

### Example 3: Multi-Language Server Setup

```json
{
    "verilog.languageServer.svls.enabled": true,
    "verilog.languageServer.veridian.enabled": true,
    "verilog.languageServer.hdlChecker.enabled": true
}
```

### Example 4: Formatting Configuration

```json
{
    "verilog.formatting.verilogHDL.formatter": "iStyle",
    "verilog.formatting.iStyleVerilogFormatter.style": "ANSI",
    "verilog.formatting.iStyleVerilogFormatter.arguments": "--indent=4"
}
```

### Example 5: WSL Integration

```json
{
    "verilog.linting.linter": "verilator",
    "verilog.linting.verilator.useWSL": true,
    "verilog.linting.verilator.arguments": "-Wall"
}
```

### Example 6: Workspace-Specific Configuration

Create `.vscode/settings.json` in your workspace:

```json
{
    "verilog.linting.linter": "iverilog",
    "verilog.linting.iverilog.includePath": [
        "./include",
        "./src/common"
    ],
    "verilog.linting.iverilog.runAtFileLocation": true,
    "verilog.ctags.path": "/usr/local/bin/ctags"
}
```

### Example 7: Programmatic Command Execution

```typescript
// In a VS Code extension
import * as vscode from 'vscode';

// Execute lint command
vscode.commands.executeCommand('verilog.lint');

// Execute module instantiation
vscode.commands.executeCommand('verilog.instantiateModule');

// Read configuration
const config = vscode.workspace.getConfiguration('verilog');
const linter = config.get<string>('linting.linter', 'none');
const ctagsPath = config.get<string>('ctags.path', 'none');
```

### Example 8: Listening to Diagnostics

```typescript
// In a VS Code extension
import * as vscode from 'vscode';

const diagnosticCollection = vscode.languages.createDiagnosticCollection('verilog');

// Listen to diagnostic changes
vscode.workspace.onDidChangeTextDocument((event) => {
    // Diagnostics are automatically updated by the extension
    const diagnostics = diagnosticCollection.get(event.document.uri);
    if (diagnostics) {
        console.log(`Found ${diagnostics.length} issues`);
    }
});
```

---

## Logging

The extension outputs logs to VS Code's Output panel.

**To view logs:**
1. Open the **Output** panel (`View` → `Output` or `Ctrl+Shift+U`)
2. Select **Verilog** from the dropdown menu

**Log Channel:** `Verilog`

**Log Levels:** The extension uses VS Code's built-in logging levels (Info, Warning, Error).

---

## Troubleshooting

### Linter Not Working

1. Ensure the linter executable is in your PATH or specify the path in settings
2. Check the Output panel for error messages
3. Verify file paths are correct (relative to workspace or file location)
4. Check linter-specific requirements (e.g., Modelsim needs work library)

### Ctags Not Working

1. Install Universal Ctags (not Exuberant Ctags)
2. Verify Ctags is in PATH or set `verilog.ctags.path`
3. Check Output panel for Ctags errors
4. Ensure workspace files are accessible

### Language Server Issues

1. Language Server support is experimental
2. Try disabling all Language Servers and re-enable one at a time
3. Check Language Server binary paths
4. Review Language Server logs in Output panel

### Formatting Not Working

1. Ensure formatter binary is installed and in PATH
2. Check formatter path configuration
3. Verify file language is supported by formatter
4. Check Output panel for formatter errors

---

## API Reference Summary

### Commands

| Command ID | Description |
|------------|-------------|
| `verilog.instantiateModule` | Instantiate a module in the current file |
| `verilog.lint` | Manually trigger linting |

### Configuration Namespaces

- `verilog.linting.*` - Linting configuration
- `verilog.languageServer.*` - Language Server configuration
- `verilog.formatting.*` - Formatting configuration
- `verilog.ctags.*` - Ctags configuration

### Language IDs

- `verilog` - Verilog-HDL
- `systemverilog` - SystemVerilog
- `bsv` - Bluespec SystemVerilog
- `vhdl` - VHDL
- `ucf` - UCF Constraints
- `sdc` - SDC Constraints
- `xdc` - XDC Constraints
- `verilog-filelist` - Verilog Filelist

---

## Version History

- **1.10.0** - Added xvlog include path support
- **1.9.0** - Added Icarus Verilog and Verilator include path support
- **1.8.0** - Added verible-verilog-format support
- **1.7.0** - Added verilog-format and iStyle formatters
- **1.6.0** - Multiple Language Server support
- **1.5.0** - Bluespec SystemVerilog support

For complete changelog, see `CHANGELOG.md`.

---

## Contributing

For guidelines on contributing to this extension, see `CONTRIBUTING.md` in the repository.

## License

See `LICENSE.txt` in the extension package.

---

**Last Updated:** Based on extension version 1.10.0  
**Documentation Version:** 1.0
