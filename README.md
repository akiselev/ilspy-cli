# ilspy-cli

> **Experimental.** The CLI and output schema may change while the command surface is still being developed.

A Rust CLI for .NET decompilation using ILSpy (`ICSharpCode.Decompiler`), with method-level queries and structured JSON output.

## Why this exists

- **ILSpy decompilation**: produce C# source for managed assemblies
- **Single-method decompilation**: query one method without decompiling an entire assembly
- **Structured JSON output**: consume results without parsing terminal text
- **In-process execution**: host the .NET bridge without a separate decompiler subprocess
- **.NET detection**: classify managed and native binaries without loading the target runtime

## Requirements

- .NET 8 SDK (build time)
- .NET 8 runtime (run time)
- Rust toolchain

## Build

```bash
cargo build
```

The build script automatically runs `dotnet publish` on the C# bridge project.

## Usage

```bash
# Detect .NET vs native
ilspy detect MyApp.dll
ilspy detect "C:\Program Files\MyApp" --recursive

# List types
ilspy list types MyLib.dll
ilspy list types MyLib.dll --filter Controller --kind class

# List methods
ilspy list methods MyLib.dll --type MyNamespace.MyClass

# Decompile
ilspy decompile MyLib.dll                                    # Full assembly
ilspy decompile MyLib.dll --type MyNamespace.MyClass         # Single type
ilspy decompile MyLib.dll --type MyNamespace.MyClass --method DoWork  # Single method

# Search decompiled source
ilspy search MyLib.dll "ConnectionString"

# Assembly metadata
ilspy info MyLib.dll

# Check setup
ilspy doctor
```

## Output formats

| Flag | Format | Best for |
|------|--------|----------|
| (default) | Table/Compact | Interactive terminal use |
| `--json` | JSON (minified) | Piping to tools |
| `--pretty` | JSON (indented) | Reading JSON |
| `--compact` | One line per item | Line-oriented processing |

## Architecture

```
┌─────────────┐    netcorehost/hostfxr     ┌──────────────────────┐
│  Rust CLI    │ ◄────── FFI calls ──────► │  C# Bridge DLL       │
│  (clap)      │    [UnmanagedCallersOnly]  │  (IlSpyBridge.dll)   │
│              │                            │                      │
│  - cli.rs    │    JSON strings via        │  - ICSharpCode       │
│  - format/   │    IntPtr/len pairs        │    .Decompiler       │
│  - commands/ │                            │  - Wrapper methods   │
└─────────────┘                            └──────────────────────┘
```

## License

GPL-3.0
