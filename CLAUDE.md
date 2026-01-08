# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Bitcoin Core is the reference implementation of Bitcoin, written in C++. It's a peer-to-peer digital currency system with no central authority. The codebase implements the full Bitcoin protocol including the P2P network, transaction validation, block mining, and wallet functionality.

## Build System

Bitcoin Core uses autotools for building:

```bash
# Initial setup (run once)
./autogen.sh

# Configure build (see ./configure --help for options)
./configure

# Build
make

# Run unit tests
make check
```

### Common configure options:
- `--disable-wallet` - Build without wallet support (no BerkeleyDB dependency)
- `--without-gui` - Build without Qt GUI
- `--with-incompatible-bdb` - Use system BerkeleyDB (breaks wallet compatibility)
- `--enable-debug` - Build with debug symbols
- `--help` - Show all available options

### Building dependencies:
```bash
# Ubuntu/Debian dependencies
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

# BerkeleyDB 4.8 (for wallet)
./contrib/install_db4.sh `pwd`
```

## Testing

### Unit Tests
- Location: `src/test/`
- Framework: Boost.Test
- Run all: `make check` or `src/test/test_bitcoin`
- Run specific test: `src/test/test_bitcoin --run_test=<test_suite>/<test_case>`
- Run with verbose output: `src/test/test_bitcoin --log_level=all --run_test=<test_name>`
- After modifying test files: `make` then rerun tests
- After modifying non-test files: `make -C src/test` then rerun tests

### Functional Tests (Integration Tests)
- Location: `test/functional/`
- Language: Python
- Run all: `test/functional/test_runner.py`
- Run specific test: `test/functional/test_runner.py <test_name>`
- Run individual test directly: `test/functional/<test_name>.py`
- Extended test suite: `test/functional/test_runner.py --extended`
- Parallel execution: `test/functional/test_runner.py --jobs=N`
- Keep test data after failure: Use `--nocleanup` flag
- Test logging: All logs go to `test_framework.log`

### Benchmarks
- Location: `src/bench/`
- Run: `src/bench/bench_bitcoin` (must be enabled in configure)

## Code Architecture

### Core Components

**Validation & Consensus** (`src/validation.cpp`, `src/consensus/`)
- Main validation logic for blocks and transactions
- Consensus rules enforcement
- Chain state management
- The `validation.cpp` file (~7000+ lines) is the heart of the validation system

**Networking** (`src/net.cpp`, `src/net_processing.cpp`)
- P2P protocol implementation
- Peer management and connection handling
- Message processing and relay

**Primitives** (`src/primitives/`)
- `block.h/cpp` - Block structure
- `transaction.h/cpp` - Transaction structure
- Core data types used throughout the codebase

**Script Engine** (`src/script/`)
- Bitcoin scripting language interpreter
- Signature verification
- Script standard templates
- `bitcoinconsensus` library for external validation

**Wallet** (`src/wallet/`)
- Wallet management (optional component)
- Key storage using BerkeleyDB
- Transaction creation and signing
- Can be disabled with `--disable-wallet`

**RPC Interface** (`src/rpc/`)
- JSON-RPC server for external control
- REST interface also available
- Key files: `blockchain.cpp`, `rpcwallet.cpp`, `mining.cpp`, `net.cpp`, `rawtransaction.cpp`

**Policy** (`src/policy/`)
- Transaction standardness rules
- Fee estimation
- Replace-by-fee (RBF) logic
- Policy is separate from consensus

**Mining** (`src/miner.cpp`)
- Block template creation
- Mining logic
- Transaction selection for blocks

**Qt GUI** (`src/qt/`)
- Optional graphical interface
- Built only if Qt dependencies are met

### Key Files

- `src/init.cpp` - Initialization and startup logic
- `src/validation.cpp` - Block and transaction validation
- `src/chain.h` - Blockchain data structures
- `src/coins.h/cpp` - UTXO set management
- `src/txmempool.h/cpp` - Memory pool for unconfirmed transactions
- `src/chainparams.cpp` - Network parameters (mainnet, testnet, regtest)

### Data Storage

The system uses LevelDB for most data:
- `blocks/index/*` - Block index database
- `chainstate/*` - UTXO set database
- `wallet.dat` - BerkeleyDB wallet file (when wallet enabled)

## Coding Standards

From `doc/developer-notes.md`:

**Style**
- Use clang-format (config in `src/.clang-format`)
- 4 space indentation (no tabs)
- Braces on new lines for classes/functions/namespaces
- Braces on same line for conditionals/loops

**Naming**
- Variables/namespaces: snake_case
- Class members: `m_` prefix
- Globals: `g_` prefix
- Constants: UPPER_CASE
- Classes/functions: UpperCamelCase (no `C` prefix for classes)

**C++ Practices**
- Prefer `++i` over `i++`
- Use `nullptr` not `NULL`
- Prefer `static_assert` over `assert`
- Prefer compile-time checking over run-time checking

## Common Development Workflows

### Adding a new unit test
1. Create or modify test file in `src/test/` (naming: `<source>_tests.cpp`)
2. Add to `src/Makefile.test.include` if new file
3. Use `BOOST_AUTO_TEST_CASE` for test cases
4. Wrap in `BOOST_AUTO_TEST_SUITE`
5. Run `make` then `src/test/test_bitcoin` to test

### Adding a new RPC command
1. Add handler function in appropriate `src/rpc/*.cpp` file
2. Register in `src/rpc/register.h` and corresponding `.cpp`
3. Add documentation in help text
4. Add functional test in `test/functional/`

### Modifying consensus code
- Consensus code is in `src/consensus/` and parts of `src/validation.cpp`
- Extreme care required - any bugs affect the entire network
- Must be compatible with existing blockchain
- Requires extensive testing and review

### Working with the wallet
- Ensure built with wallet support (don't use `--disable-wallet`)
- Wallet tests in `src/wallet/test/`
- RPC commands in `src/wallet/rpcwallet.cpp`

## Configuration

Bitcoin Core can be configured via:
- Command line arguments
- `bitcoin.conf` file in the data directory
- For testing, use `-regtest` mode for full control

## Additional Resources

- Main documentation: `doc/` directory
- Developer notes: `doc/developer-notes.md`
- Build instructions: `doc/build-*.md` for different platforms
- RPC interface: `doc/REST-interface.md`
- Contributing: `CONTRIBUTING.md`
