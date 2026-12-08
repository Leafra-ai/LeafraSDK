# Leafra SDK Documentation

## What's Leafra SDK?

Leafra is a cross platform on device LLM engineering solution SDK. Most of core SDK is written in C++ with carefully selected cross platform C++ libraries. It's designed to run on iOS/Android/Linux/MacOS/Windows. It supports Chat, Question Answering and RAG scenarios for text. Leafra SDK comes with a sample react native app called "Dokuchat".

SDK and DokuChat is tested on iOS/MacOS. Android/Linux/Windows support is under development.


---

# Design Principles

## Principles: “Leafra SDK Package”
Consists of:
- example apps (`example/`)
- the core sdk (`sdk/`)

### Apps and SDK clearly separated
Example apps (be it command line or GUI based) are clearly separated from the core of the sdk.  
The sdk’s entry points form the Leafra SDK API—this is also the entry point for iOS/Android apps and MacOS/Linux command line apps.

### Cross platformness
We try to keep `sdk/` as cross platform as possible, using cross-platform C++ libraries when needed.  
The only exception so far is CoreML support for embeddings — which uses a single Objective-C file for iOS/macOS targets.

### Open Source
The libraries `sdk/` depends on are under `sdk/corecpp/thirdparty/`,  
where I got them from / how they were built will be indicated separately.  
All libraries must be MIT or Apache 2.0 licensed — **no GPL or derivatives**.


---

# Language bindings / build environments for actual mobile apps

## Goal
- iOS Apps (RN or Swift) can be built on MacOS with XCode using RN/Swift bindings.
- Android Apps (RN or Kotlin) can be built on MacOS/Windows/Linux with Android Studio via RN/Kotlin bindings.

## Current Status
- iOS Apps (RN) can be built on MacOS with XCode using RN bindings.
- No Swift bindings or Swift example app yet.  
- **SDK is not ported to Android yet.**

iOS apps are built on macOS via XCode (RN/Swift).  
Android apps can be built via Android Studio (RN/Kotlin).

3rd-party apps (RN, Swift, Kotlin) are expected to link to libraries output from `sdk/`.  
We will support iOS and Android (and potentially MacOS/Windows/Linux in the future — references may exist in code, but Windows/Linux are not tested).


---

# Language bindings / build environments for command line apps

## Goal
Command line apps can be built using our build system and used on Linux/MacOS.

## Current Status
Command line apps can be built using our build system and used on MacOS.

These CLI apps are used internally for development, but can be used by customers for quick experimentation.

MacOS is supported for commandline `example/` already; supporting Linux is desirable.


---

# High Level Leafra SDK Structure

```mermaid
flowchart TD
    subgraph APP["Application Layer"]
        RN["Leafra App<br/>React Native / Expo"]
        CLI["Command-line App<br/>sdkcmdapp/"]
        NA["Native Applications"]
    end

    subgraph BRIDGE["Platform Bridge Layer"]
        RNB["React Native Bridge<br/>react-native/"]
        NB["Swift / Kotlin Bridge<br/>native/ — Planned"]
    end

    subgraph SDK["Core C++ SDK — sdk/corecpp/"]
        CORE["Leafra Core API"]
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


---

# Building SDK and Example Apps

## Prerequisites
Install git and git-lfs.

### Cloning the git repository

```bash
git clone https://github.com/Leafra-ai/LeafraSDK.git
cd LeafraSDK
git submodule update --init --recursive
```

We keep 3rd-party libs as submodules.


---

# Build System High-Level View

## Core SDK
We use CMake as the build system for core SDK.

The core SDK uses a top-level script (`sdk/build.sh`) as the entry point.  
This script and CMakeLists files should be actively maintained.

## Commandline Apps
CMake is also used.

Build on MacOS:

```bash
cd build/
cmake ../
make
```

## RN/Swift/Kotlin Apps
- RN apps on iOS/Android can be built using Expo CLI.  
- GUI-based builds possible via XCode (iOS).  
- Swift/Kotlin GUIs planned.

## Build Order
1. Build core SDK first  
2. Build CLI app **or** GUI apps (RN/Swift/Kotlin)


---

# How to Build the Core SDK

## Build the native C++ SDK:

```bash
cd LeafraSDK/sdk
./build.sh
```

## Build for specific platforms:

```bash
./build.sh --ios
./build.sh --ios --simulator
./build.sh --macos
./build.sh --android
```

## Build specific targets:

```bash
./build.sh core
./build.sh bindings
./build.sh all
```

## Development options:

```bash
./build.sh --clean --debug
./build.sh --verbose
```

## Tested lines:

Do a clean build for iOS target using CoreML for embeddings:

```bash
./build.sh --clean --ios --embedding-fw=coreml
./build.sh --clean --macos --embedding-fw=coreml
```

This builds:
- LeafraCore.framework  
- llama.framework  

And copies them to:
- `sdk/install/`
- `sdk/reactnative/ios/`


---

# Pod Install Notes (iOS RN)

`build.sh` may ask for `pod install`.  
This is usually needed once during dev unless the RN podspec changes.

Changes to `.framework` files **do not** require pod install.


---

# How to Build and Run the Command Line App

First build the SDK for macOS:

```bash
./build.sh --clean --macos --embedding-fw=coreml
```

Then:

```bash
cd example/sdkcmdapp
mkdir -p build && cd build
cmake .. -DLEAFRA_EMBEDDING_FRAMEWORK=coreml
make
./sdkcmdline
```

Get help:

```bash
sdkcmdline --help
```


---

# How to Build and Run the RN App

## Start development

Use when:
- first time running the app  
- after changing native code  
- after pod install  
- app not installed on simulator  

```bash
cd ../example/Leafra
npx expo run:ios
```

Run on device:

```bash
npx expo run:ios --device
```

After install, JS-only changes hot-reload.

Start bundler:

```bash
npm start
```

## Fast iteration (JS-only changes)

```bash
npm start
# or
npx expo start
```

Useful:

```bash
npx expo start --clear
open -a Simulator
npx expo run:ios --no-build-cache
```


---
