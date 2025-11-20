# Verilog-HDL/SystemVerilog VS Code Extension – Public API & Usage Guide

This guide documents every user-facing API, command, configuration surface, and component that ships inside the `mshr-h.veriloghdl` extension package (`extension/version 1.10.0`). Use it as a single reference when you need to wire the extension into a larger toolchain, standardize workspace settings, or teach teammates how to use the features consistently.

---

## 1. Overview & Dependencies

- **Feature families**: syntax highlighting, Markdown code-block injection, snippets, linting, formatting, Universal Ctags–powered IntelliSense (document symbols, completion, hover, go-to-definition, module instantiation), experimental language server integration, and diagnostics logging.
- **Key runtime dependencies** (install separately and make sure they are on `PATH`, unless you configure full paths in `settings.json`):
  - Universal Ctags (recommended) for IntelliSense-powered features.
  - One or more HDL linters: `iverilog`, `modelsim`, `verilator`, `xvlog`.
  - Optional formatters: `verilog-format`, `iStyle` (`istyle-verilog-formatter`), `verible-verilog-format`.
  - Optional language servers: `svls`, `veridian`, `hdl_checker`.
- **Activation triggers**: opening any file with the supported language IDs automatically activates the extension, as defined in `package.json`.

---

## 2. Activation Targets & File Associations

| Language / Component            | VS Code language id      | File extensions                         | Configuration source |
|---------------------------------|--------------------------|-----------------------------------------|----------------------|
| Verilog-HDL                     | `verilog`                | `.v`, `.vh`, `.vl`                      | `configs/verilog.configuration.json` |
| SystemVerilog                   | `systemverilog`          | `.sv`, `.svh`, `.SV`                    | `configs/systemverilog.configuration.json` |
| Bluespec SystemVerilog          | `bsv`                    | `.bsv`, `.BSV`                          | `configs/BSV.configuration.json` |
| VHDL                            | `vhdl`                   | `.vhd`, `.vhdl`, `.vho`                 | `configs/vhdl.configuration.json` |
| Vivado UCF constraints          | `ucf`                    | `.ucf`                                  | `configs/ucfconstraints.configuration.json` |
| Synopsys/Xilinx Design Constraints | `sdc` / `xdc`        | `.sdc`, `.xdc`                          | `configs/sdc.configuration.json` |
| Verilog filelists (`*.f`)       | `verilog-filelist`       | `.f`                                    | `configs/verilog-filelist.configuration.json` |
| Markdown code blocks            | `markdown.verilog.codeblock` | fenced ```verilog``` & ```systemverilog``` blocks | `syntaxes/codeblock.json` |

**Highlights**
- Matching TextMate grammars live in `extension/syntaxes/*.tmLanguage.json`.
- BSV support additionally bundles `syntaxes/bsv.g4` and `syntaxes/bsc-lib/*.bsv` so ANTLR-generated parsers can understand Prelude APIs, enabling hover/definition for the standard library.

---

## 3. Syntax Highlighting & Markdown Injection

- **HDL editors**: Each language definition ships indentation rules, bracket/region folding pairs, and comment settings (see `configs/*.configuration.json`), so auto-closing pairs and folding markers match HDL idioms (`begin`/`end`, `case`/`endcase`, etc.).
- **Markdown**: `syntaxes/codeblock.json` injects Verilog/SystemVerilog scopes into Markdown when you use triple backticks. Example:

```markdown
```systemverilog
always_ff @(posedge clk) begin
  // ...
end
```
```

---

## 4. Snippet Libraries

### 4.1 General Usage

1. Open a supported HDL file.
2. Type one of the prefixes listed below (you can view them from IntelliSense by typing part of the prefix).
3. Press `Tab` to expand the template and tab through placeholders.

### 4.2 Verilog Snippets (`snippets/verilog.json`)

| Category | Prefixes | Description / Expansion Highlights |
|----------|----------|------------------------------------|
| Module shells | `paramod`, `module #` | Module with parameter list stub, includes parameter and port sections. |
| Module shells | `module` | Module without parameters. |
| Instantiation | `set module`, `instantiate module` | One-line module instantiation `mod inst (/* ... */);`. |
| Sequential logic | `al`, `always` | Generic `always @()` block. |
| Sequential logic | `alclk`, `alwaysposclk`; `alnegclk`, `alwaysnegclk` | Clocked `always @(posedge clk ...)` / `@(negedge clk ...)`. |
| Blocks | `begin`, `end` | Inserts `begin ... end` pairs. |
| Initialization | `initial` | `initial begin ... end` scaffold. |
| Case statements | `case`, `casex`, `casez` | Multi-branch case templates with default clause. |
| Registers & nets | `reg`, `regarray`, `regmemory`, `wire`, `wirearray`, `array` | Insert declarations with bit ranges or memories. |
| Parameters | `parameter`, `localparam` | Parameter/localparam lines. |
| Scalars | `integer`, `signed`, `genvar`, `function`, `generate`, `testbench` | Various declarations including `generate`, `function`, `testbench` skeleton that drops in `$dumpfile/$dumpvars`. |
| Preprocessor | `` `include``, `` `define``, `` `ifdef``, `` `ifndef``, `` `elsif``, `` `endif``, `` `undef``, `` `timescale``, `` `default_nettype`` | All major preprocessor directives with placeholder macros. |
| Flow control | `if`, `ifelse`, `for`, `while`, `forever`, `ternary` | Conditionals and loop scaffolds. |
| Misc utilities | `testbench`, `generate`, `function`, `default_nettype`, `timescale` | Boilerplate for frequently repeated patterns. |

**Example** – expanding `tb`:

```verilog
`include "my_core.v"
`default_nettype none

module tb_my_core;
  reg clk;
  reg rst_n;

  my_core dut (
    .rst_n (rst_n),
    .clk (clk)
  );
  // ...
endmodule
`default_nettype wire
```

### 4.3 SystemVerilog Snippets (`snippets/systemverilog.json`)

| Prefix | Purpose |
|--------|---------|
| `always_ff`, `always_comb`, `always_latch` | Template sequential/combinational always blocks with named labels. |
| `bit`, `logic`, `int`, `shortint`, `longint`, `byte` | Typed scalar declarations with initialization. |
| `typedef struct packed` | Packed struct template. |
| `class`, `class extends` | OO scaffolds with `function new`. |
| `task` | Task definition with `automatic` placeholder. |
| `package`, `import` | Package definition/import statements. |
| `interface`, `modport` | Interface shells and modport templates. |
| `display` | `$display` call. |
| `typedef enum`, `enum` | Enum typedef/inline definitions. |
| `queue`, `mailbox`, `AA` | Dynamic data structure declarations (queue, mailbox, associative array). |
| `assert` | `assert (...) else ...` block. |
| `fork join` | Parallel block skeleton. |

### 4.4 Bluespec SystemVerilog Snippets (`snippets/bsv.json`)

| Prefix | Expansion |
|--------|-----------|
| `package` | `package ... endpackage : ...`. |
| `rule` | `rule name (condition); ... endrule`. |
| `import` | `import Foo :: *;`. |
| `interface` | Interface definition with method placeholder. |
| `module ex` | Example module that prints a greeting and calls `$finish`. |

---

## 5. Commands & Palette Actions

### 5.1 `Verilog: Instantiate Module` (`verilog.instantiateModule`)

1. **Prerequisite**: install Universal Ctags and set `verilog.ctags.path` if it is not on `PATH`.
2. Run via `Ctrl+Shift+P` → *Verilog: Instantiate Module*.
3. Step through the Quick Pick:
   - Select a directory or HDL file within the workspace; you can traverse folders until you pick the file that contains the module you want to instantiate.
   - If the file contains multiple modules, choose the module name from the next Quick Pick.
4. The command scans ctags symbols for the module’s ports and parameters, then inserts a snippet into the active editor with:
   - Parameter override block (when parameters exist).
   - Port list stub with every port ready for alignment.
5. Tab through placeholders to wire signals.

### 5.2 `Verilog: Rerun lint tool` (`verilog.lint`)

1. Configure at least one linter in `settings.json` (see Section 7).
2. Run the command to force the currently selected linter to execute immediately—useful after external code changes or generator scripts.
3. Diagnostics are reported to VS Code’s Problems panel and highlighted inline. Errors and warnings include the CLI’s original text.

---

## 6. Ctags-Powered IntelliSense Components

These features share a ctags-backed in-memory symbol table. You only need to generate tags when you open or edit files; the extension takes care of invoking Ctags automatically in the background.

| Component | Public behavior | Tips |
|-----------|-----------------|------|
| **Document Symbols / Outline** | `View → Outline` or `@` navigation shows modules, ports, tasks, classes, etc. Works for Verilog and SystemVerilog (provider registered for both). | Keep files small when possible—ctags runs per file to stay responsive. |
| **Completion Provider** | Typing `.`, `(`, or `=` triggers context-aware suggestions built from the ctags symbol table. Works in Verilog/SystemVerilog and BSV (BSV completions come from the ANTLR parser). | Install Universal Ctags for SystemVerilog awareness. |
| **Hover Provider** | Hovering over identifiers shows declaration snippets and scope. Works for Verilog/SystemVerilog as well as BSV. | Combine with Go to Definition for deep dives. |
| **Definition / Peek Definition** | `F12` / `Alt+F12` jumps to the declaration by leveraging ctags (Verilog/SystemVerilog) or the BSV parser. | The feature understands hierarchical scopes, so nested module definitions resolve correctly. |
| **Module Instantiation** | Covered in Section 5. | Works best after running ctags once per workspace. |

**Configuration**

```jsonc
{
  // Use a custom Universal Ctags binary if it is not on PATH.
  "verilog.ctags.path": "/usr/local/bin/ctags"
}
```

Logs from these components are written to the `Verilog` Output channel (View → Output → choose *Verilog*).

---

## 7. Linting API & Settings

### 7.1 Global Lint Settings

| Setting | Type / Default | Description |
|---------|----------------|-------------|
| `verilog.linting.path` | `string` (default `""`) | Absolute path to the linter installation root (optional helper for wrapper scripts). |
| `verilog.linting.linter` | `enum` (`"none"`, default) | Selects which backend runs automatically (`xvlog`, `iverilog`, `verilator`, `modelsim`, `none`). |

Set `verilog.linting.linter` to `none` to disable automatic linting while keeping configuration on disk.

### 7.2 Icarus Verilog (`iverilog`)

| Setting | Type / Default | Notes |
|---------|----------------|-------|
| `verilog.linting.iverilog.arguments` | `string` (`""`) | Extra CLI flags appended to `iverilog`; `-t null` auto-added. |
| `verilog.linting.iverilog.includePath` | `string[]` | Each entry becomes `-I<path>`. Paths may be absolute or workspace-relative. |
| `verilog.linting.iverilog.verilogHDL.standard` | enum (`Verilog-2005`) | `Verilog-95` / `2001` / `2005`, mapped to `-g1995`, `-g2001`, `-g2005`. |
| `verilog.linting.iverilog.systemVerilog.standard` | enum (`SystemVerilog2012`) | Maps to `-g2005-sv`, `-g2009`, `-g2012`. |
| `verilog.linting.iverilog.runAtFileLocation` | boolean (`false`) | Runs the CLI from the file’s directory (instead of workspace root) so `` `include`` paths can be relative to the file. |

### 7.3 Modelsim

| Setting | Default | Description |
|---------|---------|-------------|
| `verilog.linting.modelsim.arguments` | `""` | Extra `vlog`/`modelsim` flags. |
| `verilog.linting.modelsim.work` | `""` | Work library name passed via `-work`. |
| `verilog.linting.modelsim.runAtFileLocation` | `false` | Mirrors Icarus behavior for relative includes. |

### 7.4 Verilator

| Setting | Default | Description |
|---------|---------|-------------|
| `verilog.linting.verilator.arguments` | `""` | Extra CLI args appended to the built-in `--lint-only -I<document-folder>`. |
| `verilog.linting.verilator.includePath` | `string[]` | Additional `-I<path>` entries (absolute or workspace-relative). |
| `verilog.linting.verilator.runAtFileLocation` | `false` | Run CLI next to the file. |
| `verilog.linting.verilator.useWSL` | `false` | Runs Verilator inside WSL; paths generated by the extension are translated via `wslpath`. |

### 7.5 Xilinx Vivado Logical Simulation (`xvlog`)

| Setting | Default | Description |
|---------|---------|-------------|
| `verilog.linting.xvlog.arguments` | `""` | Extra args; `--nolog` is appended by default. |
| `verilog.linting.xvlog.includePath` | `string[]` | Converted to repeated `-i <dir>` switches. |

### 7.6 Usage Example (`settings.json`)

```jsonc
{
  "verilog.linting.linter": "iverilog",
  "verilog.linting.iverilog.arguments": "-Wall -Winfloop",
  "verilog.linting.iverilog.includePath": [
    "rtl/include",
    "/opt/vendor-ip/common"
  ],
  "verilog.linting.iverilog.runAtFileLocation": true
}
```

**Workflow**

- Lint runs automatically when documents are saved or updated in the workspace for the selected language.
- Use the `Verilog: Rerun lint tool` command to force a re-run.
- Check the Problems panel for diagnostics; double-click an entry to jump to the offending line.

---

## 8. Experimental Language Server Integration

The extension can launch external language servers per the settings under `verilog.languageServer.*`. Changing a setting automatically stops/starts the relevant client.

| Server | Languages | Settings | Notes |
|--------|-----------|----------|-------|
| `svls` | SystemVerilog | `verilog.languageServer.svls.enabled` (bool), `verilog.languageServer.svls.path` (string, default `svls`) | Debug mode automatically appends `--debug` when VS Code launches with debugging. |
| `veridian` | SystemVerilog | `verilog.languageServer.veridian.enabled`, `.path` (default `veridian`) | Pass extra args by writing wrapper scripts at the target path. |
| `hdl_checker` | Verilog, SystemVerilog, VHDL | `verilog.languageServer.hdlChecker.enabled`, `.path` (default `hdl_checker`) | The client adds `--lsp` for both run and debug transports. |

**Example**

```jsonc
{
  "verilog.languageServer.svls.enabled": true,
  "verilog.languageServer.svls.path": "/usr/local/bin/svls",
  "verilog.languageServer.hdlChecker.enabled": false
}
```

Use language servers when you need semantic diagnostics beyond what ctags/linting provide. They complement—rather than replace—CLI linters.

---

## 9. Formatting Providers (Experimental)

Formatting is available through VS Code’s standard `Format Document` action (`Shift+Alt+F` or `Ctrl+Shift+P → Format Document`). The extension chooses a formatter based on language-specific settings.

### 9.1 Verilog-HDL (`verilog.formatting.verilogHDL`)

| Setting | Default | Description |
|---------|---------|-------------|
| `verilog.formatting.verilogHDL.formatter` | `"verilog-format"` | Pick one of: `verilog-format`, `iStyle`, `verible-verilog-format`. |
| `verilog.formatting.verilogFormat.path` | `"verilog-format"` | CLI to execute. |
| `verilog.formatting.verilogFormat.settings` | `"${env:HOME}/.verilog-format.properties"` | Passed as `-s/--settings`. File must exist for custom styles. |
| `verilog.formatting.iStyleVerilogFormatter.path` | `"iStyle"` | Path to `istyle-verilog-formatter`. |
| `verilog.formatting.iStyleVerilogFormatter.arguments` | `""` | Extra CLI args appended before the filename. |
| `verilog.formatting.iStyleVerilogFormatter.style` | `"Indent only"` | Choose from `ANSI`, `K&R`, `GNU`, `Indent only`. |
| `verilog.formatting.veribleVerilogFormatter.path` | `"verible-verilog-format"` | Path to Verible formatter. |
| `verilog.formatting.veribleVerilogFormatter.arguments` | `""` | Extra CLI args appended before the filename. |

### 9.2 SystemVerilog (`verilog.formatting.systemVerilog`)

| Setting | Default | Description |
|---------|---------|-------------|
| `verilog.formatting.systemVerilog.formatter` | `"verible-verilog-format"` | Currently only Verible is supported for SystemVerilog. |

**Example**

```jsonc
{
  "verilog.formatting.verilogHDL.formatter": "verible-verilog-format",
  "verilog.formatting.veribleVerilogFormatter.path": "/opt/verible/bin/verible-verilog-format",
  "verilog.formatting.veribleVerilogFormatter.arguments": "--indentation_spaces=2"
}
```

Formatting works on full documents (range formatting is not yet implemented).

---

## 10. Diagnostics & Logging

- **Problems panel**: All linters and language servers report diagnostics via VS Code’s standard interface.
- **Verilog Output channel**: Open *View → Output* and pick *Verilog* to inspect:
  - Command lines issued for linting/formatting/language servers.
  - Errors surfaced by external tools (missing binaries, non-zero exit codes).
  - Module instantiation logs (selected module, ports found, etc.).
- **Changelog notification**: On upgrades, a toast offers to open `CHANGELOG.md`.

---

## 11. Example Workflows

### 11.1 Stand up Icarus linting with per-file include paths

```jsonc
{
  "verilog.linting.linter": "iverilog",
  "verilog.linting.iverilog.includePath": [
    "${workspaceFolder}/rtl",
    "${workspaceFolder}/rtl/include"
  ],
  "verilog.linting.iverilog.runAtFileLocation": true
}
```

- Save `alu.sv` → the extension runs `iverilog -t null` in the file’s directory, appends `-I` flags, and streams diagnostics back into Problems.
- Use *Verilog: Rerun lint tool* after regenerating RTL to refresh diagnostics without editing files.

### 11.2 Enable Verible formatting for SystemVerilog

```jsonc
{
  "verilog.formatting.systemVerilog.formatter": "verible-verilog-format",
  "verilog.formatting.veribleVerilogFormatter.path": "/usr/bin/verible-verilog-format",
  "editor.formatOnSave": true
}
```

- Press `Shift+Alt+F` (or rely on Format on Save) inside a `.sv` file to rewrite it in place; the extension uses a temporary file behind the scenes, so no partial edits are left over if formatting fails.

### 11.3 Instantiate a module with autogenerated wiring

1. Run `Verilog: Instantiate Module`.
2. Navigate to `rtl/cache/cache_controller.sv`.
3. Pick `cache_controller`.
4. A snippet is inserted with:

```verilog
cache_controller #(
  .LINE_WIDTH (),
  .WAYS ()
) u_cache_controller (
  .clk (),
  .rst_n (),
  .req_i (),
  .rsp_o ()
);
```

5. Fill in the placeholders, confident you captured every port and parameter defined in the source file.

---

## 12. Tips & Best Practices

- **Keep tools discoverable**: If your HDL tools live outside `PATH`, set the relevant `*.path` settings; otherwise diagnostics will mention “command not found”.
- **Use workspace settings**: Commit `.vscode/settings.json` to standardize linter arguments, language server toggles, and formatting styles across the team.
- **Combine lint + LSP**: Run a fast CLI linter (for syntax) and add a language server for semantic/property checks—they complement each other.
- **Monitor logs**: When a feature misbehaves, open the *Verilog* output channel before filing an issue; it already contains the command invocations and exit codes needed for debugging.

---

### Further Reading

- Main README (`extension/README.md`) for installation links and compatibility charts.
- CHANGELOG for release-by-release highlights.
- VS Code Marketplace listing: <https://marketplace.visualstudio.com/items?itemName=mshr-h.VerilogHDL>

