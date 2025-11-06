# Homebrew Tap for Diffa

This is the official Homebrew tap for [Diffa](https://github.com/codelynx/diffa) - a fast file system comparison, patching, and synchronization tool for macOS and Linux.

## Installation

### Via Tap

```bash
brew tap codelynx/diffa
brew install diffa
```

### Direct Install

```bash
brew install codelynx/diffa/diffa
```

## Usage

After installation, verify it's working:

```bash
diffa --version
diffa --help
```

Get started with creating a snapshot:

```bash
diffa snapshot /path/to/directory -o snapshot.sqlite
```

## What is Diffa?

Diffa is a Swift-based CLI tool that provides:

- **Snapshot**: Create SQLite-based snapshots of directory structures
- **Compare**: Fast comparison between directories or snapshots
- **Patch**: Create and apply patches between directory states
- **Sync**: Unidirectional and bidirectional directory synchronization
- **Verify**: Verify directory integrity against snapshots

## Documentation

- [Main Repository](https://github.com/codelynx/diffa)
- [Getting Started Guide](https://github.com/codelynx/diffa/blob/main/GETTING_STARTED.md)
- [CLI Design](https://github.com/codelynx/diffa/blob/main/docs/cli-design.md)

## Requirements

- macOS 13.0 (Ventura) or later
- Xcode 14.0 or later (for building from source)

## Issues

If you encounter any issues with the formula or installation, please report them at:
- Formula issues: [homebrew-diffa/issues](https://github.com/codelynx/homebrew-diffa/issues)
- Application issues: [diffa/issues](https://github.com/codelynx/diffa/issues)

## License

This tap is released under the MIT License. See the main [Diffa repository](https://github.com/codelynx/diffa) for application license details.
