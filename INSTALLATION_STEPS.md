# SACToR Installation Steps

This document provides step-by-step instructions for installing all prerequisites for SACToR.

## Current Installation Status

### ✅ Already Installed
- Python 3.10.12
- rustup 1.28.2
- uv 0.9.5 (installed to `~/.local/bin`)

### ❌ Still Needed
- LLVM/Clang development libraries
- C2Rust v0.20.0
- Crown fork (sactor branch)
- Valgrind
- Python dependencies

## Installation Instructions

### Step 1: Install LLVM and Clang (Required for C2Rust)

C2Rust requires LLVM development libraries to compile.

```bash
sudo apt-get update
sudo apt-get install -y llvm-14 llvm-14-dev libclang-14-dev clang-14
```

**Verify installation:**
```bash
llvm-config-14 --version
```

**Create clang symlinks (required for SACToR):**

SACToR expects `clang` to be available without version suffix:

```bash
sudo ln -sf /usr/bin/clang-14 /usr/bin/clang
sudo ln -sf /usr/bin/clang++-14 /usr/bin/clang++
```

**Verify:**
```bash
clang --version
```

### Step 2: Set Environment Variables for C2Rust

Add these to your `~/.bashrc` or `~/.zshrc` for persistence:

```bash
export LLVM_CONFIG=/usr/bin/llvm-config-14
export LIBCLANG_PATH=/usr/lib/llvm-14/lib
export PATH="$HOME/.local/bin:$PATH"
```

**Apply immediately:**
```bash
source ~/.bashrc  # or source ~/.zshrc
```

### Step 3: Install C2Rust (version 0.20.0)

```bash
cargo install c2rust --version 0.20.0 --locked
```

This will take several minutes to compile.

**Verify installation:**
```bash
c2rust --version
```

Expected output: `c2rust 0.20.0`

### Step 4: Install Valgrind (Required for Testing)

```bash
sudo apt-get install -y valgrind
```

**Verify installation:**
```bash
valgrind --version
```

### Step 5: Install Crown Fork (sactor branch)

Crown is used for ownership and mutability analysis of Rust code.

```bash
# Create a directory for third-party tools (optional but recommended)
mkdir -p ~/tools
cd ~/tools

# Clone the Crown repository with sactor branch
git clone --branch sactor https://github.com/qsdrqs/crown.git
cd crown

# Build Crown (this will take 10-15 minutes)
cargo build --release
```

**Important: Crown Runtime Configuration**

Crown requires access to Rust compiler libraries at runtime. You need to set `LD_LIBRARY_PATH`:

Add this to your `~/.bashrc` or `~/.zshrc`:
```bash
# Add Crown to PATH
export PATH="$HOME/tools/crown/target/release:$PATH"

# Set library path for Crown (required!)
export LD_LIBRARY_PATH="$(rustc --print sysroot)/lib:$LD_LIBRARY_PATH"
```

Then apply:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

**Verify installation:**
```bash
crown --version
```

**Note:** Do NOT copy Crown to `/usr/local/bin/` as it needs the `LD_LIBRARY_PATH` to find Rust compiler libraries. Always run it with the environment variable set.

### Step 6: Install Python Dependencies with uv

Navigate to the SACToR project directory:

```bash
cd /home/ferro/c2rust/sactor
```

Install Python dependencies:
```bash
uv sync
```

This will:
- Create a virtual environment in `.venv/`
- Install all required Python packages
- Build the Rust AST parser Python extension

### Step 7: Activate the Virtual Environment

```bash
source .venv/bin/activate
```

You should see `(.venv)` in your prompt.

**Verify Python packages:**
```bash
python -c "import sactor; print('SACToR module loaded successfully')"
```

### Step 8: (Optional) Update the Rust AST Parser

Only needed if you modify code in `rust_ast_parser/`:

```bash
sh update_rust_ast_parser.sh
```

## Configuration

### Step 9: Create Configuration File

Copy the default configuration and customize it:

```bash
cp sactor.default.toml sactor.toml
```

Edit `sactor.toml` to add your LLM API keys:

```toml
[general]
model = "gpt-4o"  # or your preferred model

# Example: OpenAI configuration
[[litellm.model_list]]
model_name = "gpt-4o"
[litellm.model_list.litellm_params]
model = "openai/gpt-4o-2024-08-06"
api_key = "os.environ/OPENAI_API_KEY"  # or your actual key
```

### Step 10: Set API Keys

Add your API keys to your environment (in `~/.bashrc` or `~/.zshrc`):

```bash
export OPENAI_API_KEY="your-api-key-here"
# export ANTHROPIC_API_KEY="your-api-key-here"
# export GEMINI_API_KEY="your-api-key-here"
```

Apply:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

## Verification

Verify all tools are installed correctly:

```bash
echo "=== Checking Prerequisites ==="
python3 --version
rustup --version
uv --version
c2rust --version
crown --version
valgrind --version
llvm-config-14 --version
```

## Testing the Installation

Run a simple translation example:

```bash
# Activate virtual environment if not already active
source .venv/bin/activate

# Navigate to an example
cd tests/c_examples/atoi/

# Run translation (requires API key to be configured)
sactor translate atoi.c ./test_task/test_task.json -r ./result_test --type bin
```

## Troubleshooting

### Issue: `c2rust` command not found
**Solution:** Make sure `~/.cargo/bin` is in your PATH:
```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### Issue: `crown` command not found
**Solution:** Make sure Crown's binary location is in your PATH (see Step 5).

### Issue: Crown error - "error while loading shared libraries: librustc_driver-*.so"
**Solution:** Crown needs access to Rust compiler libraries. Set `LD_LIBRARY_PATH`:
```bash
export LD_LIBRARY_PATH="$(rustc --print sysroot)/lib:$LD_LIBRARY_PATH"
```
Add this to your `~/.bashrc` or `~/.zshrc` to make it permanent.

### Issue: LLVM errors when installing C2Rust
**Solution:** Ensure LLVM_CONFIG and LIBCLANG_PATH are set:
```bash
export LLVM_CONFIG=/usr/bin/llvm-config-14
export LIBCLANG_PATH=/usr/lib/llvm-14/lib
```

### Issue: "FileNotFoundError: [Errno 2] No such file or directory: 'clang'"
**Solution:** SACToR needs `clang` command without version suffix. Create a symlink:
```bash
sudo ln -sf /usr/bin/clang-14 /usr/bin/clang
sudo ln -sf /usr/bin/clang++-14 /usr/bin/clang++
```

### Issue: `uv: command not found`
**Solution:** Add uv to your PATH:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Issue: Python module import errors
**Solution:** Make sure you've activated the virtual environment:
```bash
source .venv/bin/activate
```

### Issue: API key errors
**Solution:** Verify your API keys are set in environment variables and configured in `sactor.toml`.

## Summary of Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.9+ | Main language |
| rustup | Latest | Rust toolchain manager |
| uv | Latest | Python package manager |
| LLVM/Clang | 14+ | C2Rust dependency |
| C2Rust | 0.20.0 | Initial C→Rust translation |
| Crown | sactor branch | Ownership/mutability analysis |
| Valgrind | Latest | Memory testing |

## Next Steps

After installation is complete:
1. Read [CLAUDE.md](CLAUDE.md) for architecture overview
2. Read [README.md](README.md) for usage instructions
3. Explore examples in `tests/c_examples/`
4. Configure your preferred LLM provider in `sactor.toml`
