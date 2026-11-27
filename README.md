# AMARFIDReadRegula

Regula-based NFC chip reading provider for TRNSDK.

## Requirements

- iOS 15.0+
- Xcode 26.2+ with a Swift 6.2 toolchain
- A device with NFC and a Regula licence for your app's bundle identifier
- Depends on the Regula `DocumentReader` and `DocumentReaderOCRRFID` packages, resolved automatically

## Installation

Add the package to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/vbmobile/AMARFIDReadRegula", .upToNextMinor(from: "2.2.0"))
]
```

Then add the `AMARFIDReadRegula` product to your target:

```swift
.product(name: "AMARFIDReadRegula", package: "AMARFIDReadRegula")
```

In Xcode, use **File > Add Package Dependencies** with the repository URL above. Use the provider version that matches your TRNSDK release; the compatible versions are listed in the TRN documentation.
