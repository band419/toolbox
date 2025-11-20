# Code Snippets Documentation

This document provides a comprehensive reference for all code snippets available in the Verilog-HDL/SystemVerilog extension.

## Table of Contents

1. [Verilog-HDL Snippets](#verilog-hdl-snippets)
2. [SystemVerilog Snippets](#systemverilog-snippets)
3. [Bluespec SystemVerilog Snippets](#bluespec-systemverilog-snippets)
4. [Usage Instructions](#usage-instructions)

---

## Verilog-HDL Snippets

### Module Definitions

#### `module` - Module without parameters
**Prefix:** `module`  
**Description:** Insert a module without parameter

```verilog
module ${1:moduleName} (
	${2:ports}
);
	$0
endmodule
```

**Usage:** Type `module` and press Tab

#### `paramod` or `module #` - Module with parameters
**Prefix:** `paramod`, `module #`  
**Description:** Insert a module with parameter

```verilog
module ${1:moduleName} #(
	${2:parameters}
) (
	${3:ports}
);
	$0
endmodule
```

**Usage:** Type `paramod` or `module #` and press Tab

### Module Instantiation

#### `set module` or `instantiate module`
**Prefix:** `set module`, `instantiate module`  
**Description:** Instantiate a module

```verilog
${1:mod_name} ${2:instance_name} (${3:.*}$0);
```

**Usage:** Type `set module` or `instantiate module` and press Tab

### Procedural Blocks

#### `always` or `al`
**Prefix:** `always`, `al`  
**Description:** Insert an always block

```verilog
always @($1) begin
	$2
end
```

**Usage:** Type `always` or `al` and press Tab

#### `alwaysposclk` or `alclk`
**Prefix:** `alwaysposclk`, `alclk`  
**Description:** Always block with positive edge clock

```verilog
always @(posedge clk $1) begin
	$2
end
```

**Usage:** Type `alwaysposclk` or `alclk` and press Tab

#### `alwaysnegclk` or `alnegclk`
**Prefix:** `alwaysnegclk`, `alnegclk`  
**Description:** Always block with negative edge clock

```verilog
always @(negedge clk $1) begin
	$2
end
```

**Usage:** Type `alwaysnegclk` or `alnegclk` and press Tab

### Case Statements

#### `case`
**Prefix:** `case`  
**Description:** Insert a case statement

```verilog
case ($1)
	$2: $3
	default: $4
endcase
```

**Usage:** Type `case` and press Tab

#### `casex`
**Prefix:** `casex`  
**Description:** Insert a casex statement

```verilog
casex ($1)
	$2: $3
	default: $4
endcase
```

**Usage:** Type `casex` and press Tab

#### `casez`
**Prefix:** `casez`  
**Description:** Insert a casez statement

```verilog
casez ($1)
	$2: $3
	default: $4
endcase
```

**Usage:** Type `casez` and press Tab

### Data Types

#### `wire`
**Prefix:** `wire`  
**Description:** Wire declaration

```verilog
wire ${1:wire_name};
```

**Usage:** Type `wire` and press Tab

#### `reg`
**Prefix:** `reg`  
**Description:** Register declaration

```verilog
reg ${1:reg_name};
```

**Usage:** Type `reg` and press Tab

#### `parameter`
**Prefix:** `parameter`  
**Description:** Parameter declaration

```verilog
parameter ${1:PARAM_NAME} = ${2:value};
```

**Usage:** Type `parameter` and press Tab

#### `localparam`
**Prefix:** `localparam`  
**Description:** Local parameter declaration

```verilog
localparam ${1:PARAM_NAME} = ${2:value};
```

**Usage:** Type `localparam` and press Tab

### Compiler Directives

#### `timescale`
**Prefix:** `timescale`  
**Description:** Timescale directive

```verilog
`timescale ${1:1}ns / ${2:1}ps
```

**Usage:** Type `timescale` and press Tab

#### `define`
**Prefix:** `define`  
**Description:** Define directive

```verilog
`define ${1:MACRO_NAME} ${2:value}
```

**Usage:** Type `define` and press Tab

#### `include`
**Prefix:** `include`  
**Description:** Include directive

```verilog
`include "${1:file.v}"
```

**Usage:** Type `include` and press Tab

#### `ifdef`
**Prefix:** `ifdef`  
**Description:** Ifdef directive

```verilog
`ifdef ${1:MACRO_NAME}
	$2
`endif
```

**Usage:** Type `ifdef` and press Tab

#### `ifndef`
**Prefix:** `ifndef`  
**Description:** Ifndef directive

```verilog
`ifndef ${1:MACRO_NAME}
	$2
`endif
```

**Usage:** Type `ifndef` and press Tab

### Testbench Template

#### `testbench` or `tb`
**Prefix:** `testbench`, `tb`  
**Description:** Basic testbench template

```verilog
`timescale 1ns / 1ps

module ${1:testbench_name};
	// Inputs
	reg ${2:clk};
	reg ${3:rst};
	
	// Outputs
	wire ${4:out};
	
	// Instantiate the Unit Under Test (UUT)
	${5:module_name} uut (
		.clk(clk),
		.rst(rst),
		.out(out)
	);
	
	initial begin
		// Initialize Inputs
		clk = 0;
		rst = 0;
		
		// Wait 100 ns for global reset to finish
		#100;
		
		// Add stimulus here
		$0
	end
	
	always #5 clk = ~clk;
	
endmodule
```

**Usage:** Type `testbench` or `tb` and press Tab

---

## SystemVerilog Snippets

### Procedural Blocks

#### `always_ff`
**Prefix:** `always_ff`  
**Description:** Insert an always_ff block

```systemverilog
always_ff @( ${1:clock} ) begin : ${2:blockName}
	$0
end
```

**Usage:** Type `always_ff` and press Tab

#### `always_comb`
**Prefix:** `always_comb`  
**Description:** Insert an always_comb block

```systemverilog
always_comb begin : ${1:blockName}
	$0
end
```

**Usage:** Type `always_comb` and press Tab

#### `always_latch`
**Prefix:** `always_latch`  
**Description:** Insert an always_latch block

```systemverilog
always_latch begin : ${1:blockName}
	$0
end
```

**Usage:** Type `always_latch` and press Tab

### Data Types

#### `bit`
**Prefix:** `bit`  
**Description:** Bit type declaration

```systemverilog
bit ${1:bit_name} = ${2:value};
```

**Usage:** Type `bit` and press Tab

#### `int`
**Prefix:** `int`  
**Description:** Integer type declaration

```systemverilog
int ${1:int_name} = ${2:value};
```

**Usage:** Type `int` and press Tab

#### `shortint`
**Prefix:** `shortint`  
**Description:** Short integer type declaration

```systemverilog
shortint ${1:name} = ${2:value};
```

**Usage:** Type `shortint` and press Tab

#### `longint`
**Prefix:** `longint`  
**Description:** Long integer type declaration

```systemverilog
longint ${1:name} = ${2:value};
```

**Usage:** Type `longint` and press Tab

#### `byte`
**Prefix:** `byte`  
**Description:** Byte type declaration

```systemverilog
byte ${1:byte:_name} = ${2:value};
```

**Usage:** Type `byte` and press Tab

#### `logic`
**Prefix:** `logic`  
**Description:** Logic type declaration

```systemverilog
logic ${1:logic_name};
```

**Usage:** Type `logic` and press Tab

### Classes

#### `class`
**Prefix:** `class`  
**Description:** Class definition

```systemverilog
class ${1:ClassName};
	$0
endclass
```

**Usage:** Type `class` and press Tab

### Packages

#### `package`
**Prefix:** `package`  
**Description:** Package definition

```systemverilog
package ${1:PackageName};
	$0
endpackage : ${1:PackageName}
```

**Usage:** Type `package` and press Tab

### Interfaces

#### `interface`
**Prefix:** `interface`  
**Description:** Interface definition

```systemverilog
interface ${1:InterfaceName};
	$0
endinterface
```

**Usage:** Type `interface` and press Tab

### Constraints

#### `constraint`
**Prefix:** `constraint`  
**Description:** Constraint block

```systemverilog
constraint ${1:constraint_name} {
	$0
}
```

**Usage:** Type `constraint` and press Tab

### Tasks and Functions

#### `task`
**Prefix:** `task`  
**Description:** Task definition

```systemverilog
task ${1:task_name}();
	$0
endtask
```

**Usage:** Type `task` and press Tab

#### `function`
**Prefix:** `function`  
**Description:** Function definition

```systemverilog
function ${1:return_type} ${2:function_name}();
	$0
endfunction
```

**Usage:** Type `function` and press Tab

---

## Bluespec SystemVerilog Snippets

### Package

#### `package`
**Prefix:** `package`  
**Description:** Package definition

```bsv
package $0
endpackage : $0
```

**Usage:** Type `package` and press Tab

### Rules

#### `rule`
**Prefix:** `rule`  
**Description:** Rule definition

```bsv
rule $0 ( $1 );
endrule : $0
```

**Usage:** Type `rule` and press Tab

### Import

#### `import`
**Prefix:** `import`  
**Description:** Import statement

```bsv
import $0 :: *;
```

**Usage:** Type `import` and press Tab

### Interfaces

#### `interface`
**Prefix:** `interface`  
**Description:** Interface definition

```bsv
interface ${1:IfcCounter} #(${2:type} $3);
	method ${4:type} ${5:readCounter};
endinterface
```

**Usage:** Type `interface` and press Tab

### Example Module

#### `module ex`
**Prefix:** `module ex`  
**Description:** Example module template

```bsv
module ${0:mkExample}(${1:Empty});

   rule ${2:rl_print_answer};
      $display ("Deep Thought says: Hello, World! The answer is 42.");
      $finish;
   endrule
endmodule
```

**Usage:** Type `module ex` and press Tab

---

## Usage Instructions

### How to Use Snippets

1. **Type the prefix** in your editor
2. **Press Tab** or **Enter** to expand the snippet
3. **Navigate** between placeholders using Tab
4. **Edit** placeholder values (marked with `${n:default}`)
5. **Press Tab** to move to the next placeholder

### Placeholder Syntax

- `${1:default}` - First placeholder with default text
- `${2:default}` - Second placeholder with default text
- `$0` - Final cursor position after all placeholders are filled

### Tips

- **Multiple prefixes:** Some snippets have multiple prefixes (e.g., `always` or `al`)
- **Case sensitive:** Prefixes are case-sensitive
- **Language specific:** Snippets are only available in their respective language files
- **Customization:** You can modify snippets by editing the snippet JSON files

### Accessing Snippets

1. **IntelliSense:** Type the prefix and select from the autocomplete dropdown
2. **Command Palette:** `Ctrl+Shift+P` → "Insert Snippet" → Select snippet
3. **Snippet picker:** `Ctrl+Shift+P` → "Insert Snippet" → Type snippet name

### Snippet File Locations

- Verilog-HDL: `snippets/verilog.json`
- SystemVerilog: `snippets/systemverilog.json`
- Bluespec SystemVerilog: `snippets/bsv.json`

---

## Complete Snippet List

### Verilog-HDL Snippets Summary

| Prefix | Description |
|--------|-------------|
| `module` | Module without parameters |
| `paramod`, `module #` | Module with parameters |
| `set module`, `instantiate module` | Module instantiation |
| `always`, `al` | Always block |
| `alwaysposclk`, `alclk` | Always block with posedge clock |
| `alwaysnegclk`, `alnegclk` | Always block with negedge clock |
| `case` | Case statement |
| `casex` | Casex statement |
| `casez` | Casez statement |
| `wire` | Wire declaration |
| `reg` | Register declaration |
| `parameter` | Parameter declaration |
| `localparam` | Local parameter declaration |
| `timescale` | Timescale directive |
| `define` | Define directive |
| `include` | Include directive |
| `ifdef` | Ifdef directive |
| `ifndef` | Ifndef directive |
| `testbench`, `tb` | Testbench template |

### SystemVerilog Snippets Summary

| Prefix | Description |
|--------|-------------|
| `always_ff` | Always_ff block |
| `always_comb` | Always_comb block |
| `always_latch` | Always_latch block |
| `bit` | Bit type |
| `int` | Integer type |
| `shortint` | Short integer type |
| `longint` | Long integer type |
| `byte` | Byte type |
| `logic` | Logic type |
| `class` | Class definition |
| `package` | Package definition |
| `interface` | Interface definition |
| `constraint` | Constraint block |
| `task` | Task definition |
| `function` | Function definition |

### Bluespec SystemVerilog Snippets Summary

| Prefix | Description |
|--------|-------------|
| `package` | Package definition |
| `rule` | Rule definition |
| `import` | Import statement |
| `interface` | Interface definition |
| `module ex` | Example module template |

---

**Last Updated:** Based on extension version 1.10.0
