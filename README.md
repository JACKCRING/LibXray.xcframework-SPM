# LibXray

Swift Package for [LibXray](https://github.com/XTLS/libXray) - an Xray-core wrapper for Apple platforms.

## Supported Platforms

- iOS 15.0+ (arm64)
- iOS Simulator (arm64, Apple Silicon Mac only)
- macOS 12.0+ (arm64, Apple Silicon)

## Installation

### Swift Package Manager

Add this package to your Xcode project:

1. File → Add Package Dependencies
2. Enter the repository URL
3. Select version/branch and add

Or add to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/YOUR_USERNAME/LibXray-spm.git", from: "1.0.0")
]
```

## Usage

```swift
import LibXray

// Get Xray version
let version = LibXrayXrayVersion()

// Run Xray with JSON config
let request = LibXrayNewXrayRunFromJSONRequest(datDir, configJSON)
let result = LibXrayRunXrayFromJSON(request)

// Stop Xray
LibXrayStopXray()
```

## API Reference

| Function                                         | Description                               |
| ------------------------------------------------ | ----------------------------------------- |
| `LibXrayXrayVersion()`                           | Get Xray version                          |
| `LibXrayRunXray(base64Text)`                     | Run Xray with config file path            |
| `LibXrayRunXrayFromJSON(base64Text)`             | Run Xray with JSON config                 |
| `LibXrayStopXray()`                              | Stop Xray instance                        |
| `LibXrayGetXrayState()`                          | Get running state                         |
| `LibXraySetTunFd(fd)`                            | Set TUN file descriptor (call before Run) |
| `LibXrayTestXray(base64Text)`                    | Test Xray config                          |
| `LibXrayPing(base64Text)`                        | Ping and get delay                        |
| `LibXrayQueryStats(base64Text)`                  | Query traffic stats                       |
| `LibXrayGetFreePorts(count)`                     | Get available ports                       |
| `LibXrayInitDns(base64Text)`                     | Initialize DNS                            |
| `LibXrayResetDns()`                              | Reset DNS                                 |
| `LibXrayConvertShareLinksToXrayJson(base64Text)` | Convert share links to Xray JSON          |
| `LibXrayConvertXrayJsonToShareLinks(base64Text)` | Convert Xray JSON to share links          |
| `LibXrayCountGeoData(base64Text)`                | Count geo data entries                    |
| `LibXrayReadGeoFiles(base64Text)`                | Read geo files                            |

## Build Info

Built with optimizations:

- `-ldflags="-s -w"` (stripped debug symbols)
- `-trimpath` (removed local paths)
- arm64 only (no x86_64)
