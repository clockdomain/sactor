# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SACToR (Structure-Aware C to Rust Translator) is a tool that translates C code to Rust using Large Language Models (LLMs). It produces two variants:
- **Unidiomatic Rust**: Direct C-like translation with `repr(C)` and pointers
- **Idiomatic Rust**: Safe, modern Rust using `Vec`, `String`, references, etc.

The system uses C2Rust for initial translation, Crown for ownership/mutability analysis, and LLMs for intelligent refinement.

## Development Setup

### Prerequisites
- Python 3.9+ (tested on 3.12)
- rustup
- uv (https://github.com/astral-sh/uv)
- C2Rust 0.20.0 (https://github.com/immunant/c2rust)
- Crown fork on `sactor` branch (https://github.com/qsdrqs/crown/tree/sactor)
- valgrind (for testing)

### Installation
```bash
# Install Python dependencies
uv sync

# Activate virtual environment
source .venv/bin/activate

# Update Rust AST parser (only needed if modifying rust_ast_parser/)
sh update_rust_ast_parser.sh
```

### Configuration
Copy `sactor.default.toml` to `sactor.toml` and configure:
- LLM API keys (OpenAI, Anthropic, Azure, etc.)
- Model selection and routing strategy
- Translation parameters (max attempts, timeouts)

Configuration precedence: `sactor.default.toml` < `./sactor.toml` < `--config FILE`

## Common Commands

### Running Translation
```bash
# Translate a C file to Rust
sactor translate <input.c> <test_task.json> --type {bin|lib} -r <result_dir>

# Example: translate atoi.c
cd tests/c_examples/atoi/
sactor translate atoi.c ./test_task/test_task.json -r ./result --type bin

# Unidiomatic translation only (skip idiomatic)
sactor translate input.c test_task.json --type bin --unidiomatic-only

# Idiomatic translation only (skip unidiomatic)
sactor translate input.c test_task.json --type bin --idiomatic-only

# Continue despite incomplete unidiomatic translation
sactor translate input.c test_task.json --type bin --continue-run-when-incomplete

# For library translation (not executable)
sactor translate lib.c test_task.json --type lib --executable-object func1,func2
```

### Generating Tests
```bash
# Generate N test cases for a C program
sactor generate-tests <input.c> <N> --type bin --executable <path_to_c_binary>

# Example: generate 10 tests for atoi
sactor generate-tests atoi.c 10 --type bin --executable ./atoi
```

### Running Tests
```bash
# Run Python unit tests
pytest tests/

# Run specific test file
pytest tests/test_config_sanitizer.py

# Run with coverage
pytest --cov=sactor tests/
```

### Building Rust Components
```bash
# Build the Rust AST parser
cargo build --manifest-path rust_ast_parser/Cargo.toml

# Build with Python bindings
maturin develop --manifest-path rust_ast_parser/Cargo.toml

# Run after modifying rust_ast_parser
sh update_rust_ast_parser.sh
```

## Architecture Overview

### Translation Pipeline

```
C Code Input
    ↓
[CParser] - Extract structs, functions, enums, dependencies (uses libclang)
    ↓
[Divider] - Topological sort for translation order
    ↓
[C2Rust] - Generate base repr(C) Rust code
    ↓
    ├─────────────────────┬──────────────────────┐
    ↓                     ↓                      ↓
[Unidiomatic Path]  [Crown Analysis]  [Idiomatic Path]
    ↓                     ↓                      ↓
Unsafe Rust         Ownership/Mut          Safe Rust
+ Verifier          Analysis               + SPEC + Verifier
    ↓                                            ↓
[Combiner]                              [Combiner]
    ↓                                            ↓
combined.rs (unidiomatic)               combined.rs (idiomatic)
```

### Key Components

**sactor/c_parser/** - C code parsing using libclang
- Extracts structs, functions, global variables, enums
- Builds dependency graph
- Filters to only used types

**sactor/divider/** - Dependency ordering
- Topological sort with cycle detection
- Produces ordered translation sequence
- Ensures dependencies are translated first

**sactor/thirdparty/** - External tool integration
- `c2rust.py`: Wrapper for C2Rust transpiler
- `crown.py`: Wrapper for Crown ownership/mutability analyzer

**sactor/translator/** - LLM-driven translation
- `translator.py`: Base class with dependency tracking
- `unidiomatic_translator.py`: Direct C→Rust translation
- `idiomatic_translator.py`: Safe Rust with Crown analysis + SPEC generation

**sactor/combiner/** - Code assembly
- Combines individual function/struct files into single `combined.rs`
- Merges use statements, deduplicates items
- Runs end-to-end verification

**sactor/verifier/** - Correctness verification
- `UnidiomaticVerifier`: Compilation checks
- `IdiomaticVerifier`: Roundtrip verification using SPEC harnesses
- `E2EVerifier`: User-provided test execution
- SPEC system: Machine-readable transformation specifications

**sactor/llm/** - LLM integration
- Uses litellm for multi-provider support (OpenAI, Anthropic, Azure, Gemini, etc.)
- Token counting and prompt truncation
- Request routing and retry logic
- Statistics tracking (`llm_stat.json`)

**rust_ast_parser/** - Rust code manipulation (Rust+PyO3)
- Parse Rust AST using syn
- Extract functions, structs, enums
- Transform code (add attributes, cleanup, deduplication)
- Exposed to Python via PyO3

### Dual Translation Paths

**Unidiomatic**: Maintains C semantics
- Uses `repr(C)`, `libc` types, raw pointers
- extern "C" functions
- Minimal safety improvements over C2Rust output
- Verification: Compilation only

**Idiomatic**: Modern safe Rust
- `Vec<T>` instead of pointer+length
- `String` instead of `*mut c_char`
- References (`&`, `&mut`) instead of raw pointers
- Removes unsafe blocks where possible
- Generates SPEC files for roundtrip verification
- Verification: Compilation + roundtrip tests (C ↔ Rust ↔ C)

### SPEC System

SPECs are JSON files that describe unidiomatic→idiomatic transformations:
- Map C-style fields to Rust-style fields
- Specify pointer semantics (slice, cstring, ref, etc.)
- Enable automatic harness generation for verification
- Support struct→enum transformations

Example SPEC location: `result_dir/translated_code_idiomatic/specs/{structs,functions}/name.json`

## Output Structure

```
result_dir/
├── llm_stat.json                          # LLM usage statistics
├── logs/                                  # Execution logs
│   ├── sactor-{timestamp}.log
│   └── sactor-{timestamp}.jsonl
├── translated_code_unidiomatic/
│   ├── combined.rs                        # Final assembled code
│   ├── functions/                         # Individual function files
│   │   └── function_name.rs
│   ├── structs/                           # Individual struct files
│   │   └── struct_name.rs
│   ├── enums/                             # Individual enum files
│   │   └── enum_name.rs
│   └── global_vars/                       # Global variable definitions
│       └── global_vars.rs
└── translated_code_idiomatic/
    ├── combined.rs                        # Final idiomatic code
    ├── functions/
    │   └── function_name_idiomatic.rs
    ├── structs/
    │   └── struct_name_idiomatic.rs
    ├── enums/
    │   └── enum_name_idiomatic.rs
    └── specs/                             # SPEC files for verification
        ├── structs/
        │   └── struct_name_idiomatic.json
        └── functions/
            └── function_name_idiomatic.json
```

## Test Task Format

Test tasks are JSON files specifying end-to-end tests:

```json
[
    {
        "command": "command_to_run %t",
        "arbitrary_key": "arbitrary_value"
    },
    {
        "command": ["command_to_run", "%t"]
    }
]
```

- `%t` is replaced with path to the test executable
- Commands run in the same directory as the JSON file
- Only `command` key is required; other keys are optional

## Key Design Patterns

**Dependency Tracking**: All translators track dependencies and block translation until dependencies are satisfied. Use `continue_run_when_incomplete` to translate partially even when some items fail.

**Retry Logic**: LLM translations retry up to `max_translation_attempts` (default: 6) times with error feedback on compilation/verification failures.

**Failure Info**: Detailed failure tracking in JSON includes:
- Translation status (success/failure/blocked/waiting_for_dependency)
- Error messages and types
- Blocking dependencies
- Number of attempts per run

**Incremental Translation**: Each struct/function is translated individually and saved to its own file, then combined at the end. This enables:
- Parallel translation opportunities
- Fine-grained failure tracking
- Easier debugging of individual items

## Important Conventions

**File Naming**:
- Unidiomatic files: `{item_name}.rs`
- Idiomatic files: `{item_name}_idiomatic.rs`
- SPEC files: `{item_name}_idiomatic.json`

**Code Markers**: LLM prompts expect specific output delimiters:
- Functions: `----FUNCTION----` ... `----END FUNCTION----`
- Structs: `----STRUCT----` ... `----END STRUCT----`
- Enums: `----ENUM----` ... `----END ENUM----`
- SPECs: `----SPEC----` ... `----END SPEC----`

**Crown Analysis Results**: Crown produces three JSON files:
- `fatness.json`: Memory allocation patterns
- `mutability.json`: Field mutability analysis
- `ownership.json`: Ownership transfer analysis

## Working with Examples

Examples are in `tests/c_examples/`:
- `atoi/`: Simple integer parsing
- `add/`: Basic arithmetic
- `add_scanf/`: I/O operations
- `course_manage/`: Complex data structures
- `enum/`: Enum handling
- `typedef/`: Type aliasing
- `const_global/`: Global constant variables

Each example includes:
- `.c` source file
- `test_task/test_task.json` with test commands
- Sometimes: compile_commands.json, Makefile, test samples

## Debugging Tips

**Check logs**: `result_dir/logs/sactor-*.log` contains detailed execution logs including LLM prompts/responses (if `prompt_trace = true`)

**Inspect individual files**: Check `functions/`, `structs/`, etc. directories to see translation results before combining

**Review failure info**: Each run creates failure tracking JSON with detailed error information

**SPEC validation**: Check generated SPEC files against `sactor/verifier/spec/schema.json`

**Crown analysis**: When idiomatic translation fails, check Crown analysis output in build directory

## Configuration Reference

Key configuration sections in `sactor.toml`:

```toml
[general]
max_translation_attempts = 6           # Retry limit per item
max_verifier_harness_attempts = 6      # Retry limit for verification harness
timeout_seconds = 60                   # Execution timeout
max_llm_input_tokens = 20480          # Token limit before truncation
model = "gpt-4o"                      # Default LLM model

[litellm]
# Multi-provider LLM configuration
# See: https://docs.litellm.ai/docs/providers

[logging]
console_level = "DEBUG"               # Console log level
file_level = "DEBUG"                  # File log level
prompt_trace = false                  # Log LLM prompts/responses

[verifier.selftest]
enabled = true                        # Enable roundtrip verification
```
