# Deployment and Testing Guide

This document describes how to build, test, package, and deploy
SecureVault v2.x.

Target framework: **.NET 8 (Windows WPF)**\
Supported platform: **Windows 10/11 x64**

------------------------------------------------------------------------

## Development Prerequisites

### Required Software

1.  **.NET 8 SDK** (SDK, not only Runtime)\
    Download: https://dotnet.microsoft.com/download/dotnet/8.0\
    Minimum version: 8.0.0

    Verify installation:

    ``` bash
    dotnet --version
    ```

2.  **Visual Studio 2022** (recommended)

    -   Community Edition or higher\
    -   Workload: ".NET Desktop Development"

    Alternative: Visual Studio Code + C# extension

3.  **Windows 10/11 (64-bit)**\
    Required for WPF execution

------------------------------------------------------------------------

## Project Setup

### 1. Prepare Workspace

``` bash
cd SecureVault
dir
```

Expected structure: - SecureVault.sln - SecureVault.csproj - *.cs
files - *.xaml files - README.md

------------------------------------------------------------------------

### 2. Restore Dependencies

``` bash
dotnet restore
```

------------------------------------------------------------------------

### 3. Build Project

**Debug build (development):**

``` bash
dotnet build --configuration Debug
```

**Release build (distribution):**

``` bash
dotnet build --configuration Release
```

------------------------------------------------------------------------

### 4. Run Application

``` bash
dotnet run
```

Or:

``` bash
cd bin\Release\net8.0-windows
SecureVault.exe
```

------------------------------------------------------------------------

# Functional Testing

## Basic Encryption Test (Password Mode)

1.  Launch the application\
2.  Select a test file (e.g. `test.txt`)\
3.  Enable "Use Password"\
4.  Enter password: `TestPassword123!`\
5.  Select "Encrypt File"\
6.  Click "Execute"\
7.  Verify `.svlt` file is created

------------------------------------------------------------------------

## Decryption Test

1.  Select the `.svlt` file\
2.  Enter the same password\
3.  Select "Decrypt File"\
4.  Click "Execute"\
5.  Verify original file is restored

------------------------------------------------------------------------

## Secure Deletion Test

1.  Create a test file\
2.  Enable "Securely delete original file"\
3.  Execute encryption\
4.  Verify original file no longer exists

------------------------------------------------------------------------

# Build for Distribution

## Self-Contained Publish (Recommended)

``` bash
dotnet publish --configuration Release ^
  --output ./publish ^
  --self-contained true ^
  --runtime win-x64 ^
  -p:PublishSingleFile=true ^
  -p:IncludeNativeLibrariesForSelfExtract=true
```

Output:

    publish\SecureVault.exe

------------------------------------------------------------------------

# Packaging for Distribution

``` bash
mkdir SecureVault-Release
copy publish\SecureVault.exe SecureVault-Release\
copy README.md SecureVault-Release\
Compress-Archive -Path SecureVault-Release -DestinationPath SecureVault-Release.zip
```

------------------------------------------------------------------------

# Versioning Strategy

Semantic Versioning (SemVer):

-   MAJOR.MINOR.PATCH\
-   2.0.0 → First stable production release\
-   2.0.1 → Security and stability improvements

------------------------------------------------------------------------

# Documentation

-   README.md → User Guide\
-   SECURITY_WHITEPAPER.md → Cryptographic and architectural details

------------------------------------------------------------------------

For issues, open a GitHub Issue in the repository.
