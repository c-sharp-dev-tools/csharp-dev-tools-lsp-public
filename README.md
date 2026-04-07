# C# Dev Tools - Language Server Releases

This repository hosts pre-built binary releases of the C# Dev Tools Language Server.

Binaries are automatically built from the private source repository and published here as GitHub Releases.

## Platforms

Each release includes zip archives for the following platforms:

| Archive | Platform |
|---------|----------|
| `csharp-dev-tools-lsp-win-x64.zip` | Windows x64 |
| `csharp-dev-tools-lsp-win-arm64.zip` | Windows ARM64 |
| `csharp-dev-tools-lsp-linux-x64.zip` | Linux x64 |
| `csharp-dev-tools-lsp-linux-arm64.zip` | Linux ARM64 |
| `csharp-dev-tools-lsp-osx-x64.zip` | macOS x64 |
| `csharp-dev-tools-lsp-osx-arm64.zip` | macOS ARM64 |

## Usage

These binaries are automatically downloaded by the [C# Dev Tools](https://marketplace.visualstudio.com/items/?itemName=JakubKozera.csharp-dev-tools) VS Code extension at runtime. No manual installation is required.

## Contents

Each archive contains:

- **LanguageServer/** — Roslyn-based C# language server (self-contained .NET)
- **DebuggerMono/** — Mono/Unity debug adapter
- **DevHost/** — Development host for debugger installation, project queries, and test discovery
- **NotebookHost/** — Interactive C# notebook execution engine
