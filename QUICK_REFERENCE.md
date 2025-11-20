# Quick Reference Guide

A quick reference guide for the Verilog-HDL/SystemVerilog extension.

## Commands

| Command | Shortcut | Description |
|---------|----------|-------------|
| `verilog.instantiateModule` | - | Instantiate a module |
| `verilog.lint` | - | Rerun lint tool |

## Configuration Quick Reference

### Linting

```json
{
    "verilog.linting.linter": "iverilog|verilator|modelsim|xvlog|none",
    "verilog.linting.path": "/path/to/linter"
}
```

### Icarus Verilog

```json
{
    "verilog.linting.iverilog.arguments": "-Wall",
    "verilog.linting.iverilog.includePath": ["${workspaceFolder}/include"],
    "verilog.linting.iverilog.verilogHDL.standard": "Verilog-2005",
    "verilog.linting.iverilog.systemVerilog.standard": "SystemVerilog2012",
    "verilog.linting.iverilog.runAtFileLocation": false
}
```

### Verilator

```json
{
    "verilog.linting.verilator.arguments": "-Wall",
    "verilog.linting.verilator.includePath": ["${workspaceFolder}/include"],
    "verilog.linting.verilator.runAtFileLocation": false,
    "verilog.linting.verilator.useWSL": false
}
```

### Modelsim

```json
{
    "verilog.linting.modelsim.arguments": "",
    "verilog.linting.modelsim.work": "work",
    "verilog.linting.modelsim.runAtFileLocation": false
}
```

### Xvlog

```json
{
    "verilog.linting.xvlog.arguments": "-sv",
    "verilog.linting.xvlog.includePath": ["${workspaceFolder}/include"]
}
```

### Ctags

```json
{
    "verilog.ctags.path": "ctags"
}
```

### Language Servers

```json
{
    "verilog.languageServer.svls.enabled": false,
    "verilog.languageServer.svls.path": "svls",
    "verilog.languageServer.veridian.enabled": false,
    "verilog.languageServer.veridian.path": "veridian",
    "verilog.languageServer.hdlChecker.enabled": false,
    "verilog.languageServer.hdlChecker.path": "hdl_checker"
}
```

### Formatting

```json
{
    "verilog.formatting.verilogHDL.formatter": "verilog-format|iStyle|verible-verilog-format",
    "verilog.formatting.systemVerilog.formatter": "verible-verilog-format",
    "verilog.formatting.verilogFormat.path": "verilog-format",
    "verilog.formatting.verilogFormat.settings": "${env:HOME}/.verilog-format.properties",
    "verilog.formatting.iStyleVerilogFormatter.path": "iStyle",
    "verilog.formatting.iStyleVerilogFormatter.arguments": "",
    "verilog.formatting.iStyleVerilogFormatter.style": "ANSI|K&R|GNU|Indent only",
    "verilog.formatting.veribleVerilogFormatter.path": "verible-verilog-format",
    "verilog.formatting.veribleVerilogFormatter.arguments": ""
}
```

## Language IDs

- `verilog` - Verilog-HDL
- `systemverilog` - SystemVerilog
- `bsv` - Bluespec SystemVerilog
- `vhdl` - VHDL
- `ucf` - UCF Constraints
- `sdc` - SDC Constraints
- `xdc` - XDC Constraints
- `verilog-filelist` - Verilog Filelist

## File Extensions

| Language | Extensions |
|----------|------------|
| Verilog-HDL | `.v`, `.vh`, `.vl` |
| SystemVerilog | `.sv`, `.svh`, `.SV` |
| Bluespec SystemVerilog | `.bsv`, `.BSV` |
| VHDL | `.vhd`, `.vhdl`, `.vho` |
| UCF | `.ucf` |
| SDC | `.sdc` |
| XDC | `.xdc` |
| Verilog Filelist | `.f` |

## Common Snippets

### Verilog-HDL

| Type | Prefix |
|------|--------|
| Module | `module` |
| Module with params | `paramod` |
| Always block | `always` |
| Testbench | `testbench` |

### SystemVerilog

| Type | Prefix |
|------|--------|
| Always_ff | `always_ff` |
| Always_comb | `always_comb` |
| Class | `class` |
| Package | `package` |

### Bluespec SystemVerilog

| Type | Prefix |
|------|--------|
| Package | `package` |
| Rule | `rule` |
| Interface | `interface` |

## Troubleshooting Quick Fixes

### Linter not working
1. Check PATH or set `verilog.linting.path`
2. Check Output panel → Verilog
3. Verify file paths

### Ctags not working
1. Install Universal Ctags
2. Set `verilog.ctags.path`
3. Check Output panel

### Formatting not working
1. Install formatter binary
2. Check formatter path
3. Verify file language

## Logs

**View logs:** Output panel → Select "Verilog" from dropdown

## Resources

- **Repository:** https://github.com/mshr-h/vscode-verilog-hdl-support
- **Marketplace:** https://marketplace.visualstudio.com/items/mshr-h.VerilogHDL
- **Open VSX:** https://open-vsx.org/extension/mshr-h/veriloghdl

---

**Version:** 1.10.0  
**Last Updated:** Based on extension version 1.10.0
