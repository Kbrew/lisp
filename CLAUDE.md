# CLAUDE.md - AI Assistant Guide for Lisp Interpreter Project

## Project Overview

**Name**: Bootstrap Scheme Interpreter
**Language**: C
**Status**: ⚠️ **Currently Broken** - In the middle of refactoring (see Known Issues)
**Purpose**: Educational/experimental Lisp/Scheme interpreter with planned LLVM compilation backend
**Size**: ~683 lines of custom C code + external libraries
**Last Activity**: February 22, 2017 (frozen mid-refactoring)

### Project Goals
1. Build a working Scheme interpreter from scratch
2. Implement hygienic macros using Racket-style syntax objects
3. Add LLVM backend for native code compilation
4. Explore language implementation concepts

## Current State

### What Works ✅
- **S-expression parser**: Complete, robust implementation supporting:
  - Booleans: `#t`, `#f`
  - Integers: `42`, `-123`
  - Strings: `"hello world"` with escape sequences
  - Symbols: `foo`, `bar`, `+`, `-`, etc.
  - Lists: `(1 2 3)`, `[]`, `{}`
  - Comments: `; comment text`
- **Pretty printer**: Full S-expression output with proper escaping
- **REPL**: Read-Print loop (eval is a stub)
- **Build system**: redo-based build configured for LLVM

### What's Broken ❌
- **Build fails**: Incomplete refactoring in commit 30b8a68
- **No evaluator**: Cannot execute code, only echo input
- **No environment**: Symbol tables not implemented
- **No built-ins**: No arithmetic, list operations, etc.
- **No special forms**: No `if`, `lambda`, `define`, etc.

### Known Issues

**Critical Build Issue**:
The last commit split `types.h` into three files but didn't update all includes:
- `types.h` was split into: `object.h`, `syntax.h`, `parse_stream.h`
- Multiple files still `#include "types.h"`
- `lisp.do` references non-existent `types.o`

**To Fix Build**:
1. Replace all `#include "types.h"` with `#include "object.h"`
2. Update `lisp.do` dependencies to remove `types.o`
3. Add includes for `syntax.h` and `parse_stream.h` where needed

## Architecture

### Module Organization

```
lisp/
├── Core Object System
│   ├── object.h, object.c       # Lisp object types (tagged unions)
│   ├── make.h, make.c           # Object construction/factories
│   └── syntax.h, syntax.c       # Syntax objects for macros
├── Parser/Reader
│   ├── read.h, read.c           # S-expression parser (largest module, 4505 bytes)
│   └── parse_stream.h, parse_stream.c  # Input stream abstraction
├── Printer
│   └── print.h, print.c         # S-expression serializer
├── REPL
│   └── lisp.c                   # Main entry point
├── Build System
│   ├── *.do files               # redo build scripts
│   └── bin/redo                 # Build tool (included)
├── Examples/Tests
│   ├── sum.c, sum.llisp         # LLVM codegen examples
│   └── llvm_test.c              # LLVM sanity check
└── External Dependencies
    └── uthash.h                 # Hash table library (unused)
```

### Data Model

**Tagged Union Pattern**: All Lisp objects use a discriminated union:

```c
typedef union Object {
    ObjectType type;      // Discriminator tag
    Integer integer;      // Integer variant
    Boolean boolean;      // Boolean variant
    Symbol symbol;        // Symbol variant
    String string;        // String variant
    Cons cons;           // Cons cell (pair) variant
    Nil nil;             // Nil/empty list variant
} Object;
```

**Type Tags** (from `object.h`):
- `BOOLEAN`: True/false values
- `INTEGER`: Signed integers
- `SYMBOL`: Identifiers/names
- `STRING`: Text strings
- `CONS`: Pairs/lists
- `NIL`: Empty list
- `PRIMATIVE_FORM`: Special forms (placeholder)

**Important**: Each variant struct has `type` as its first member, allowing type checking through the union's `type` field.

### Module Responsibilities

| Module | Purpose | Lines | Status |
|--------|---------|-------|--------|
| `read.c` | Parse S-expressions from text | 4505 | ✅ Complete |
| `print.c` | Serialize objects to text | 1732 | ✅ Complete |
| `make.c` | Construct objects, manage memory | 1348 | ✅ Complete |
| `object.c` | Type definitions | Stub | ⚠️ Minimal |
| `syntax.c` | Syntax object metadata | Stub | 📋 Planned |
| `parse_stream.c` | Input stream with location tracking | ~500 | ✅ Complete |
| `lisp.c` | REPL and evaluator | 1004 | ⚠️ Eval stub only |

## Build System

### Tool: redo

**Build tool**: `redo` (DJB-inspired declarative build system)
**Version**: 1.2.4 (Nils Dagsson Moskopp)
**Location**: `./bin/redo` (bundled, not system-installed)
**License**: AGPL v3+

### Build Scripts

| File | Purpose |
|------|---------|
| `config.do` | Generate build configuration (compiler, LLVM flags) |
| `compile.do` | Create C compiler wrapper script |
| `link-exe.do` | Create C++ linker wrapper (for LLVM) |
| `default.o.do` | Compile `.c` → `.o` with dependency tracking |
| `lisp.do` | Build main `lisp` executable (⚠️ broken) |
| `clean.do` | Remove build artifacts |
| `sum.do`, `llvm_test.do` | Build LLVM test programs |

### Build Commands

```bash
# Setup environment (adds bin/ to PATH)
./shell.sh

# Build the interpreter (currently broken)
redo lisp

# Clean build artifacts
redo clean

# Build LLVM examples
redo sum
redo llvm_test
```

### Build Configuration

- **C Compiler**: `gcc`
- **C++ Compiler**: `g++` (for linking LLVM libraries)
- **LLVM**: Configured via `llvm-config` command
- **Dependency Tracking**: Automatic via GCC's `-MD` flag and `.d` files
- **Incremental Builds**: redo tracks dependencies and rebuilds only what changed

## Code Conventions

### Style Guide

**Configuration**: `.clang-format` (LLVM base style)

```
BasedOnStyle: llvm
IndentWidth: 4
TabWidth: 4
UseTab: ForIndentation
```

**Key Rules**:
- **Indentation**: Tabs (displayed as 4 spaces)
- **Braces**: Opening brace on same line for functions
- **Spacing**: Space before opening paren in control structures
- **Line length**: No strict limit (LLVM style default ~80)

### Naming Conventions

| Element | Convention | Examples |
|---------|-----------|----------|
| Functions | `snake_case` | `read_object()`, `make_integer()`, `skip_whitespace()` |
| Types | `PascalCase` | `Object`, `Integer`, `ParseStream`, `Cons` |
| Enums | `SCREAMING_SNAKE_CASE` | `BOOLEAN`, `INTEGER`, `CONS`, `NIL` |
| Constants | `SCREAMING_SNAKE_CASE` | `BUFFER_MAX` |
| Variables | `snake_case` | `parse_stream`, `object_type`, `char_count` |

### File Organization

```c
// Header file pattern (.h)
#pragma once                    // Modern include guard

#include <system.h>             // System headers first
#include "local.h"              // Then local headers

// Type definitions
typedef struct Foo { ... } Foo;

// Function declarations
void foo_init(Foo* foo);

// Implementation file pattern (.c)
#include "foo.h"                // Own header first
#include <system.h>             // System headers
#include "other_local.h"        // Other local headers

// Static helpers
static void helper() { ... }

// Public functions
void foo_init(Foo* foo) { ... }
```

### Memory Management

**Strategy**: Manual allocation, **no garbage collection**

```c
// All allocations use custom wrapper
Object* alloc_object() {
    Object* object = malloc(sizeof(Object));
    if (!object) {
        fprintf(stderr, "Out of memory\n");
        exit(1);
    }
    return object;
}

// Factory pattern for construction
Object* make_integer(int value) {
    Object* object = alloc_object();
    object->integer.type = INTEGER;
    object->integer.value = value;
    return object;
}
```

**Important**:
- **No freeing**: Objects are never freed (acceptable for REPL prototype)
- **Memory leaks**: Expected behavior in current implementation
- **Strings**: Always duplicated with `strcpy()` into new allocation
- **Error handling**: Immediate `exit(1)` on allocation failure

### Error Handling

**Current approach**: Fail-fast with error messages

```c
// Parse errors
fprintf(stderr, "Unexpected character: %c\n", c);
exit(1);

// Allocation errors
if (!ptr) {
    fprintf(stderr, "Out of memory\n");
    exit(1);
}
```

**Note**: This is **not production-ready**. A real interpreter would:
- Use error return codes or exception-like mechanisms
- Provide detailed error messages with source location
- Allow error recovery in the REPL

## Development Workflow

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone <repo-url>
cd lisp

# 2. Verify prerequisites
gcc --version          # Need C compiler
g++ --version          # Need C++ compiler (for LLVM linking)
llvm-config --version  # Need LLVM development files

# 3. Enter development shell
./shell.sh             # Adds bin/ to PATH

# 4. Build (currently broken - see Known Issues)
redo lisp
```

### Fixing the Current Build

Before you can work on features, fix the broken build:

```bash
# 1. Update all source files
#    Replace: #include "types.h"
#    With: #include "object.h"
#    In files: lisp.c, read.c, print.c, make.c, syntax.c

# 2. Fix lisp.do dependencies
#    Remove: types.o
#    Add object.o and syntax.o if needed

# 3. Add missing includes
#    Files using ParseStream need: #include "parse_stream.h"
#    Files using Syntax need: #include "syntax.h"

# 4. Test build
redo clean
redo lisp
```

### Making Changes

**Recommended workflow**:

1. **Read relevant code first**: Use `Read` tool to examine files
2. **Understand module boundaries**: Don't mix concerns
3. **Follow existing patterns**: Match the codebase style
4. **Test in REPL**: Run `./lisp` and manually test
5. **Use clang-format**: Format code before committing

**Example development cycle**:
```bash
# Edit code
vim make.c

# Format (if clang-format installed)
clang-format -i make.c

# Rebuild
redo lisp

# Test
./lisp
> (1 2 3)
(1 2 3)
```

### Git Workflow

**Branch**: `claude/claude-md-mhzc7me9phyviul8-01SqmC122rQ48dZpfLqLean2`

```bash
# Make changes
git add <files>
git commit -m "Clear description of changes"

# Push to feature branch
git push -u origin claude/claude-md-mhzc7me9phyviul8-01SqmC122rQ48dZpfLqLean2
```

**Commit message style** (inferred from history):
- Lowercase, concise descriptions
- Present tense or gerund forms
- Examples: "added format file for clang-format", "working on adding syntax objects"

## Dependencies

### External Libraries

| Library | Version | License | Status | Purpose |
|---------|---------|---------|--------|---------|
| **uthash** | 2.0.1 | BSD-style | Included, unused | Hash tables for environments |
| **LLVM** | System | Apache 2.0 | Configured, minimal use | Code generation backend |

### System Requirements

- **C Compiler**: GCC (C99 or later)
- **C++ Compiler**: G++ (for linking LLVM)
- **LLVM**: Development files and `llvm-config` tool
- **OS**: Linux (primary), likely works on macOS/BSD

### Standard Library Usage

- `stdio.h`: I/O operations (printf, fprintf, FILE*)
- `stdlib.h`: Memory (malloc), process (exit)
- `string.h`: String ops (strcmp, strcpy, strlen)
- `stdbool.h`: Boolean type
- `ctype.h`: Character tests (isdigit, isspace)
- `stdint.h`: Fixed-width integer types

## Testing

### Current State: No Test Suite

**Testing approach**: Manual REPL interaction only

```bash
./lisp
> 42
42
> #t
#t
> "hello"
"hello"
> (1 2 3)
(1 2 3)
> (+ 1 2)
(+ 1 2)        # No evaluation yet - just echoes
```

### Test Programs

**LLVM Examples** (not integration tests):

1. **`llvm_test.c`**: Verifies LLVM linking
   - Creates LLVM module
   - Prints address
   - Confirms LLVM works

2. **`sum.c`**: LLVM code generation demo
   - Generates: `int sum(int a, int b) { return a + b; }`
   - Writes bitcode to `sum.bc`
   - Shows LLVM C API usage

3. **`sum.llisp`**: Proposed syntax for LLVM IR generation
   ```lisp
   (module "module_name"
       (define-function void "sum" ((i32 x) (i32 y))
           (return (add x y))))
   ```

### Testing Recommendations for AI Assistants

When making changes:

1. **Build test**: Ensure `redo lisp` succeeds
2. **REPL test**: Run `./lisp` and test parsing:
   - Numbers: `42`, `-100`
   - Booleans: `#t`, `#f`
   - Strings: `"test"`, `"with\nnewline"`
   - Symbols: `foo`, `+`, `lambda`
   - Lists: `(1 2 3)`, `(a (b c) d)`
   - Empty: `()`, `nil`
3. **Edge cases**:
   - Empty input
   - Mismatched parens: `(1 2`
   - Invalid syntax: `"unclosed string`
   - Comments: `; this is ignored`

## Key Files Reference

### Core Implementation Files

#### `object.h` (815 bytes)
**Purpose**: Core type system definitions
**Contains**: `Object` union, type tags, variant structs
**When to edit**: Adding new Lisp data types
**Dependencies**: None (foundation of system)

#### `make.h/c` (1,348 bytes)
**Purpose**: Object construction and memory allocation
**Functions**:
- `make_integer(int)` - Create integer object
- `make_boolean(bool)` - Create boolean object
- `make_string(char*)` - Create string (copies input)
- `make_symbol(char*)` - Create symbol
- `make_cons(Object*, Object*)` - Create pair/list node
- `make_nil()` - Create nil/empty list
- `alloc_object()` - Low-level allocator

**When to edit**: Adding new object types, changing allocation

#### `read.h/c` (4,505 bytes)
**Purpose**: S-expression parser
**Main function**: `Object* read_object(ParseStream*)`
**Complexity**: Largest module, recursive descent parser
**Features**:
- Multiple paren types: `()`, `[]`, `{}`
- String escapes: `\n`, `\t`, `\r`, `\\`, `\"`
- Comments: `; to end of line`
- Whitespace handling
- Number parsing
- Symbol/keyword recognition

**When to edit**:
- Adding new literal syntax
- Changing parsing rules
- Adding reader macros

**Key functions**:
- `skip_whitespace()` - Skip spaces and comments
- `read_integer()` - Parse numbers
- `read_string()` - Parse quoted strings
- `read_symbol()` - Parse identifiers
- `read_list()` - Parse parenthesized lists

#### `print.h/c` (1,732 bytes)
**Purpose**: Serialize objects to text
**Main function**: `void print_object(Object*)`
**Features**:
- Pretty printing
- String escaping
- Dotted pair notation: `(a . b)`
- Proper list printing: `(a b c)` not `(a . (b . (c . nil)))`

**When to edit**: Changing output format, adding new types

#### `parse_stream.h/c`
**Purpose**: Input stream abstraction with source location tracking
**Features**:
- File, line, column tracking
- Character-at-a-time reading
- Ungetc/peek support
- Error location reporting

**When to edit**: Adding source location to error messages

#### `syntax.h/c`
**Purpose**: Racket-style syntax objects for hygienic macros
**Status**: Stub implementation, largely unused
**Types**:
- `Scope` - Lexical scope identifier
- `ScopeSet` - Set of scopes for hygiene
- `SourceLocation` - File/line/column info
- `Syntax` - Wrapper around Object with metadata

**When to edit**: Implementing macro system

#### `lisp.c` (1,004 bytes)
**Purpose**: Main REPL and evaluator
**Status**: Eval is stub (just returns input)
**Structure**:
```c
Object* eval(Object* object) {
    return object;  // TODO: Implement!
}

int main() {
    while (true) {
        printf("> ");
        Object* input = read_object(stream);
        Object* result = eval(input);
        print_object(result);
        printf("\n");
    }
}
```

**When to edit**: Implementing evaluator, adding built-ins

### Build Files

#### `lisp.do`
**Purpose**: Build main executable
**Current dependencies**: `lisp.o`, `types.o` (⚠️ broken), `read.o`, `make.o`, `print.o`
**Fix needed**: Remove `types.o`, add `object.o` and `syntax.o`

#### `default.o.do`
**Purpose**: Default rule for compiling `.c` → `.o`
**Features**: Automatic dependency tracking via `.d` files
**Rarely needs editing**

### Configuration Files

#### `.clang-format`
**Purpose**: Code formatting rules
**Tool**: clang-format
**Usage**: `clang-format -i <file>.c`

#### `shell.sh`
**Purpose**: Development environment setup
**What it does**: Adds `bin/` to PATH
**Usage**: `./shell.sh` then run `redo` commands

## Future Development Directions

Based on code structure and comments, the intended roadmap is:

### Phase 1: Complete Basic Interpreter ⚠️ Current
- [x] S-expression reader
- [x] Pretty printer
- [x] Basic types (int, bool, string, symbol, list)
- [ ] Fix build (update includes)
- [ ] Implement environment (using uthash)
- [ ] Implement evaluator
- [ ] Add special forms: `if`, `lambda`, `define`, `quote`
- [ ] Add built-in functions: `+`, `-`, `*`, `/`, `cons`, `car`, `cdr`, etc.

### Phase 2: Advanced Features
- [ ] Implement syntax objects
- [ ] Add hygienic macro system (`syntax-rules` or similar)
- [ ] Add proper error handling with source locations
- [ ] Add garbage collection
- [ ] Add more data types (vectors, hash tables)

### Phase 3: LLVM Backend
- [ ] Design IR for compiled code
- [ ] Implement code generator using LLVM C API
- [ ] Support compiling Lisp to native code
- [ ] Integrate with evaluator (JIT or AOT)

## Common Tasks for AI Assistants

### Task: Fix the Build

**Issue**: Incomplete refactoring broke includes

**Steps**:
1. Replace `#include "types.h"` with `#include "object.h"` in:
   - `lisp.c`
   - `read.c`
   - `print.c`
   - `make.c`
   - `syntax.c` (if it exists and includes types.h)
2. Update `lisp.do`: Change dependencies from `types.o` to `object.o parse_stream.o syntax.o`
3. Add `#include "parse_stream.h"` where `ParseStream` is used
4. Add `#include "syntax.h"` where `Syntax` is used
5. Test: `redo clean && redo lisp`

### Task: Add a New Built-in Function

**Example**: Adding `+` for addition

**Steps**:
1. **Create evaluator** if not exists (in `lisp.c`):
   ```c
   Object* eval(Object* object, Environment* env);
   ```

2. **Detect function call** in evaluator:
   ```c
   if (object->type == CONS) {
       Object* fn = eval(object->cons.car, env);
       // Check if fn is a built-in
   }
   ```

3. **Add built-in type** to `object.h`:
   ```c
   typedef struct BuiltIn {
       ObjectType type;
       Object* (*func)(Object* args);
       char* name;
   } BuiltIn;
   ```

4. **Implement the function**:
   ```c
   Object* builtin_add(Object* args) {
       int sum = 0;
       while (args->type == CONS) {
           sum += args->cons.car->integer.value;
           args = args->cons.cdr;
       }
       return make_integer(sum);
   }
   ```

5. **Register in environment**:
   ```c
   env_bind(global_env, "+", make_builtin(builtin_add, "+"));
   ```

### Task: Add a New Data Type

**Example**: Adding floating-point numbers

**Steps**:
1. **Add type tag** to `object.h`:
   ```c
   typedef enum ObjectType {
       // ... existing types ...
       FLOAT
   } ObjectType;
   ```

2. **Define struct** in `object.h`:
   ```c
   typedef struct Float {
       ObjectType type;
       double value;
   } Float;
   ```

3. **Add to union** in `object.h`:
   ```c
   typedef union Object {
       ObjectType type;
       // ... existing variants ...
       Float float_val;
   } Object;
   ```

4. **Add constructor** in `make.h/c`:
   ```c
   Object* make_float(double value) {
       Object* obj = alloc_object();
       obj->float_val.type = FLOAT;
       obj->float_val.value = value;
       return obj;
   }
   ```

5. **Update reader** in `read.c`:
   - Detect decimal point in number parsing
   - Call `make_float()` instead of `make_integer()`

6. **Update printer** in `print.c`:
   ```c
   case FLOAT:
       printf("%f", object->float_val.value);
       break;
   ```

### Task: Improve Error Messages

**Current state**: Generic errors with `exit(1)`

**Better approach**:
1. **Use source locations** from `ParseStream`
2. **Create error object type** or return NULL
3. **Print context**:
   ```c
   fprintf(stderr, "%s:%d:%d: error: unexpected character '%c'\n",
           stream->filename, stream->line, stream->column, c);
   ```

4. **Don't exit in REPL** - catch errors and continue

### Task: Add Environment/Symbol Tables

**Use uthash.h for hash table implementation**:

1. **Define entry structure**:
   ```c
   typedef struct EnvEntry {
       char* key;              // Symbol name
       Object* value;          // Bound value
       UT_hash_handle hh;      // uthash handle
   } EnvEntry;
   ```

2. **Create environment type**:
   ```c
   typedef struct Environment {
       EnvEntry* bindings;     // Hash table (uthash)
       struct Environment* parent;  // Lexical parent
   } Environment;
   ```

3. **Implement operations**:
   ```c
   Environment* env_new(Environment* parent);
   void env_bind(Environment* env, char* name, Object* value);
   Object* env_lookup(Environment* env, char* name);
   ```

4. **Use in evaluator**:
   ```c
   Object* eval(Object* expr, Environment* env) {
       if (expr->type == SYMBOL) {
           return env_lookup(env, expr->symbol.value);
       }
       // ...
   }
   ```

## Troubleshooting

### Build fails with "types.h: No such file"
**Cause**: Incomplete refactoring
**Fix**: Replace `#include "types.h"` with `#include "object.h"`

### Build fails with "undefined reference to types_*"
**Cause**: `lisp.do` references `types.o`
**Fix**: Update `lisp.do` to remove `types.o` dependency

### redo: command not found
**Cause**: `bin/` not in PATH
**Fix**: Run `./shell.sh` first or use `./bin/redo`

### LLVM errors during linking
**Cause**: LLVM not installed or wrong version
**Fix**: Install LLVM development files: `sudo apt-get install llvm-dev`

### Segmentation fault in REPL
**Cause**: Likely parser bug or memory corruption
**Debug**: Run under gdb: `gdb ./lisp`, then `run`

## Resources

### Documentation
- **redo**: https://redo.readthedocs.io/
- **uthash**: http://troydhanson.github.com/uthash/userguide.html
- **LLVM C API**: https://llvm.org/doxygen/group__LLVMC.html

### Learning Resources
- **SICP**: Structure and Interpretation of Computer Programs (classic Scheme book)
- **Crafting Interpreters**: http://craftinginterpreters.com/
- **Racket Guide**: https://docs.racket-lang.org/guide/ (for syntax objects)

### Similar Projects
- **Chibi Scheme**: Small Scheme implementation in C
- **s7 Scheme**: Embeddable Scheme interpreter
- **tcc**: Tiny C Compiler (for LLVM backend inspiration)

## Summary for AI Assistants

### Quick Start Checklist
- [ ] Understand the build is currently broken
- [ ] Know how to use redo build system
- [ ] Recognize the tagged union pattern for objects
- [ ] Understand eval() is not implemented yet
- [ ] Remember: tabs for indentation, LLVM style
- [ ] No garbage collection - memory leaks are expected
- [ ] Test manually in REPL - no test suite exists

### Best Practices
1. **Always fix the build first** before adding features
2. **Match existing code style** - use clang-format
3. **Follow the factory pattern** for object construction
4. **Update both .h and .c files** when adding types
5. **Test in the REPL** after changes
6. **Don't exit() in REPL errors** - allow recovery
7. **Use source locations** from ParseStream for errors
8. **Consider memory** - add GC eventually
9. **Read before writing** - understand existing patterns
10. **Keep modules focused** - one responsibility per file

### Red Flags to Avoid
- ❌ Don't mix tabs and spaces
- ❌ Don't skip the factory functions (make_*)
- ❌ Don't forget to update the printer when adding types
- ❌ Don't use malloc directly - use alloc_object()
- ❌ Don't modify uthash.h (external library)
- ❌ Don't commit without testing REPL
- ❌ Don't break the modular architecture
- ❌ Don't use C++ features (this is pure C)

---

**Last Updated**: 2025-11-14
**Repository Status**: Frozen since 2017-02-22, mid-refactoring
**AI Assistant Version**: Designed for Claude Code
