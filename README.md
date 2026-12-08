# Leafra SDK

**Cross-platform SDK for on-device LLM inference and Retrieval-Augmented Generation (RAG).**

## Overview

Leafra SDK is a cross-platform development framework for building
applications powered by on-device Large Language Models (LLMs).

The core SDK is implemented in C++, leveraging carefully selected
cross-platform open-source libraries to provide a portable and
reusable foundation for AI-powered applications.

### Key Capabilities

- On-device LLM inference
- Conversational AI and chat
- Document-based question answering
- Retrieval-Augmented Generation (RAG)
- Text and PDF document processing
- Embedding generation
- Vector similarity search
- Cross-platform C++ API
- React Native integration

The SDK includes **DokuChat**, a sample React Native application
built with Expo that demonstrates its capabilities.

## Platform Support

| Platform | SDK | React Native | Native Bindings | CLI |
|---|---|---|---|---|
| iOS | Supported | Supported | Planned (Swift) | — |
| macOS | Supported | Not tested | — | Supported |
| Android | In development | Planned | Planned (Kotlin) | — |
| Linux | Planned | — | — | Planned |
| Windows | Planned | — | — | Planned |

The SDK and its example applications have been tested on iOS
and macOS, where applicable. Other platforms are part of the
development roadmap.

---

## Design Principles

### Separation of Applications and SDK

Example applications and the core SDK are maintained as
independent components.

- `example/` — Example applications and SDK usage demonstrations.
- `sdk/` — Core SDK implementation and supporting libraries.

All applications interact with the SDK through its public API.
Application-specific logic should remain outside the core SDK.

This separation enables the same SDK to be integrated into
mobile, desktop, and command-line applications.

### Cross-Platform Portability

The core SDK is designed to minimize platform-specific
dependencies.

Cross-platform C++ libraries are preferred wherever possible.
Platform-specific implementations are isolated from the
main SDK logic.

The primary exception is Apple's Core ML integration for
embedding generation, implemented through an Objective-C++
adapter for iOS and macOS.

### Open-Source Dependencies

Third-party libraries are maintained under:

` sdk/corecpp/third_party/ `

Dependencies are managed using Git submodules to maintain
explicit version control and reproducible builds.

All third-party dependencies must use approved permissive
licenses, such as MIT or Apache 2.0.

GPL, LGPL, AGPL, and other copyleft licenses are excluded
from the dependency policy.

Dependency sources, versions, and build procedures should
be documented separately.

---

## System Architecture

Leafra SDK follows a layered architecture that separates
application interfaces, platform bindings, core AI
functionality, and underlying inference and data libraries.

```mermaid
flowchart TD
    subgraph APP["Application Layer"]
        RN["DokuChat<br/>React Native / Expo"]
        CLI["Command-line Application"]
        NA["Native Applications"]
    end

    subgraph BRIDGE["Platform Bindings"]
        RNB["React Native Bridge"]
        NB["Swift / Kotlin Bindings<br/>Planned"]
    end

    subgraph SDK["Core C++ SDK"]
        CORE["Leafra SDK API"]
        CHAT["Chat"]
        RAG["RAG Pipeline"]
        PARSE["Document Parsing"]
        CHUNK["Document Chunking"]

        CORE --> CHAT
        CORE --> RAG
        RAG --> PARSE
        PARSE --> CHUNK
    end

    subgraph DEPS["Inference and Data Layer"]
        LLAMA["llama.cpp<br/>LLM Inference"]
        ML["Core ML<br/>Embeddings"]
        FAISS["FAISS<br/>Vector Search"]
        SP["SentencePiece<br/>Tokenization"]
        SQL["SQLite<br/>Persistent Storage"]
    end

    RN --> RNB
    NA -.-> NB
    RNB --> CORE
    NB -.-> CORE
    CLI --> CORE

    CHAT --> LLAMA
    RAG --> ML
    RAG --> FAISS
    RAG --> SQL
    CHUNK --> SP

    classDef planned stroke-dasharray: 5 5
    class NB,NA planned
```

Dashed connections indicate planned functionality.

---

## Language Bindings and Development Environments

### Mobile Applications

The SDK is designed to support both cross-platform and
platform-native mobile application development.

| Application Framework | Target | Development Environment | Status |
|---|---|---|---|
| React Native | iOS | macOS, Xcode, Expo | Supported |
| React Native | Android | Android Studio, Expo | Planned |
| Swift | iOS | macOS, Xcode | Planned |
| Kotlin | Android | Android Studio | Planned |

Applications integrate with the compiled SDK libraries
through their respective language bindings.

Native Swift and Kotlin bindings are planned but have not
yet been implemented.

### Command-Line Applications

The SDK includes a C++ command-line application for
development, testing, and experimentation.

The CLI provides a lightweight interface for exercising
SDK functionality without requiring a graphical application.

- **macOS:** Supported and tested.
- **Linux:** Planned.

---

## Getting Started

### Prerequisites

Install the following tools before building the SDK:

- Git
- Git LFS
- CMake
- C++ compiler and platform-specific build tools

For iOS and React Native development, the following tools
are also required:

- macOS
- Xcode and Xcode Command Line Tools
- Node.js and npm
- CocoaPods

### Clone the Repository

```bash
git clone https://github.com/Leafra-ai/LeafraSDK.git
cd LeafraSDK
git submodule update --init --recursive
```

Third-party dependencies are maintained as Git submodules.

---

## Build System

The SDK uses **CMake** as its primary build system.

A top-level build script orchestrates platform-specific
configuration, dependency compilation, SDK compilation,
and build artifact distribution.

### Build Components

| Component | Build System |
|---|---|
| Core C++ SDK | CMake / Shell |
| Command-line application | CMake |
| React Native application | Expo / Xcode |
| Native iOS application | Xcode (planned) |
| Native Android application | Android Studio (planned) |

### Build Order

The core SDK must be built before any application that
depends on it.

```mermaid
flowchart LR
    A["Third-Party Dependencies"]
    B["Core C++ SDK"]
    C["Build Artifacts"]
    D["CLI Application"]
    E["React Native Application"]
    F["Native Applications - Planned"]

    A --> B --> C
    C --> D
    C --> E
    C -.-> F
```

---

## Building the Core SDK

### Quick Start

From the repository root:

```bash
cd sdk
./build.sh
```

### Platform Selection

Select a target platform using the appropriate build option.

| Command | Target |
|---|---|
| `./build.sh --ios` | iOS device |
| `./build.sh --ios --simulator` | iOS simulator |
| `./build.sh --macos` | macOS |
| `./build.sh --android` | Android (experimental) |

> [!IMPORTANT]
> Android support is under development and has not yet
> been validated.

### Build Targets

```bash
./build.sh core
./build.sh bindings
./build.sh all
```

| Target | Description |
|---|---|
| `core` | Build the core C++ SDK |
| `bindings` | Build platform bindings |
| `all` | Build all configured targets |

### Development Options

Perform a clean debug build:

```bash
./build.sh --clean --debug
```

Enable verbose build output:

```bash
./build.sh --verbose
```

### Validated Build Configurations

The following configurations have been tested using
Core ML as the embedding framework.

**iOS**

```bash
./build.sh --clean --ios --embedding-fw=coreml
```

**macOS**

```bash
./build.sh --clean --macos --embedding-fw=coreml
```

### Build Artifacts

The build generates the following frameworks:

| Artifact | Description |
|---|---|
| `LeafraCore.framework` | Core SDK implementation and API |
| `llama.framework` | LLM inference runtime |

Generated artifacts are copied to:

- `sdk/install/`
- `sdk/reactnative/ios/`

---

## Building and Running the CLI Application

### 1. Build the SDK for macOS

From the SDK directory:

```bash
./build.sh --clean --macos --embedding-fw=coreml
```

### 2. Build the CLI Application

From the repository root:

```bash
cd example/sdkcmdapp
mkdir -p build
cd build
cmake .. -DLEAFRA_EMBEDDING_FRAMEWORK=coreml
make
```

### 3. Run the Application

```bash
./sdkcmdline
```

Display the available command-line options:

```bash
./sdkcmdline --help
```

---

## Building and Running DokuChat

DokuChat is the reference React Native application for
Leafra SDK, built using Expo.

The core SDK must be compiled before building the
application.

### 1. Navigate to the Application Directory

From the repository root:

```bash
cd example/Leafra
```

### 2. Build and Install the iOS Application

To build and install the application on an iOS simulator:

```bash
npx expo run:ios
```

To build and install on a physical iOS device:

```bash
npx expo run:ios --device
```

A native application build is typically required when:

- Building the application for the first time.
- Installing the application on a new simulator or device.
- Modifying native code or SDK bindings.
- Updating native dependencies or CocoaPods configuration.

### 3. Start the Development Server

Once the application has been installed, start the
Metro development server:

```bash
npm start
```

Alternatively:

```bash
npx expo start
```

JavaScript and TypeScript changes can be applied through
Fast Refresh without rebuilding the native application.

### CocoaPods

The SDK build script may require CocoaPods dependencies
to be installed or updated.

When required, run the following command from the React
Native application's `ios/` directory:

```bash
pod install
```

Updating the compiled `.framework` files alone does not
normally require another `pod install`, provided the
podspec and dependency configuration remain unchanged.

### Development and Troubleshooting

| Command | Description |
|---|---|
| `npm start` | Start the Metro development server |
| `npx expo start` | Start the Expo development server |
| `npx expo start --clear` | Start with a cleared bundler cache |
| `open -a Simulator` | Launch the iOS simulator |
| `npx expo run:ios --no-build-cache` | Rebuild without the native build cache |

> [!TIP]
> For JavaScript and TypeScript development, keep the
> development server running and use Fast Refresh.
> Rebuild the native application when modifying native
> code, SDK frameworks, or platform bindings.

---

## Repository Structure

<!-- Insert the repository directory tree here. -->

---

## Development Roadmap

- [x] Core cross-platform C++ SDK
- [x] On-device LLM inference
- [x] Chat and question answering
- [x] Retrieval-Augmented Generation (RAG)
- [x] PDF and text document parsing
- [x] Core ML embedding integration
- [x] macOS command-line application
- [x] iOS React Native integration
- [x] DokuChat reference application
- [ ] Android SDK port
- [ ] Android React Native integration
- [ ] Native Swift bindings
- [ ] Native Kotlin bindings
- [ ] Linux support and validation
- [ ] Windows support and validation
- [ ] Microsoft Word document parsing
- [ ] Microsoft Excel document parsing
- [ ] ExecuTorch integration
