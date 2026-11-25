# NetInspect

Native HTTP inspection and structured logging for Swift applications.

NetInspect is a Swift Package for capturing requests made by explicitly configured `URLSession` instances, viewing sanitized events in an in-app monitor, and optionally exporting them to a telemetry backend. It uses public Apple APIs only—there is no method swizzling or global interception.

> NetInspect can capture sensitive application data. Review the [privacy and security guide](docs/privacy-and-security.md) before enabling it outside development builds.

## Features

- HTTP/HTTPS request and response inspection through `URLProtocol`
- Bounded in-memory storage by event count and byte size
- Header, URL query, and recursive JSON redaction
- SwiftUI/UIKit monitor with search, filters, copy, JSON formatting, and cURL export
- Structured application logs and an explicit `print` bridge
- JSON export and optional batched telemetry
- No third-party runtime dependencies

## Screenshots

<img src="docs/screenshots/network-events.png" alt="NetInspect monitor listing captured HTTP requests" width="280">
<img src="docs/screenshots/request-detail.png" alt="NetInspect request detail showing an HTTP response" width="280">

The [iOS demo](Examples/NetInspectDemo/README.md) shows captured requests in the Network tab. Tap a row to inspect the request and response.

## Requirements

- Swift 5.9+
- Xcode 15+
- iOS 15+
- macOS 12+ for the core, URLSession, and transport modules

`NetInspectUI` uses UIKit and SwiftUI and is intended for iOS applications.

## Installation

In Xcode, select **File > Add Package Dependencies…** and enter:

```text
https://github.com/haduong825/NetInspect.git
```

For the iOS quick start, add `NetInspectCore`, `NetInspectURLSession`, and `NetInspectUI` to your app target.

Or add the repository to `Package.swift`:

```swift
dependencies: [
    .package(
        url: "https://github.com/haduong825/NetInspect.git",
        from: "0.1.3"
    )
]
```

Then add only the products your target uses:

```swift
.target(
    name: "MyApp",
    dependencies: [
        .product(name: "NetInspectCore", package: "NetInspect"),
        .product(name: "NetInspectURLSession", package: "NetInspect"),
        .product(name: "NetInspectUI", package: "NetInspect")
    ]
)
```

## Quick start on iOS

Create a SwiftUI iOS app, replace its generated app entry point with the example below, and run a Debug build. The app starts the recorder once and reuses one instrumented session.

```swift
import Foundation
import NetInspectCore
import NetInspectUI
import NetInspectURLSession
import SwiftUI

@main
struct MyApp: App {
    init() {
        #if DEBUG
        NetInspect.start(configuration: NetInspectConfiguration(redaction: .commonSecrets))
        #endif
    }

    var body: some Scene {
        WindowGroup { InspectorDemoView() }
    }
}

struct InspectorDemoView: View {
    #if DEBUG
    private static let session = NetInspectURLSession.makeSession()
    #endif
    @State private var status = "Ready"

    var body: some View {
        VStack(spacing: 16) {
            Button("Send request") {
                Task { await sendRequest() }
            }
            Text(status)

            #if DEBUG
            Button("Open Network Inspector") {
                NetInspectUI.present()
            }
            #endif
        }
        .padding()
    }

    @MainActor
    private func sendRequest() async {
        #if DEBUG
        let session = Self.session
        #else
        let session = URLSession.shared
        #endif
        let url = URL(string: "https://jsonplaceholder.typicode.com/posts/1")!
        status = "Sending…"

        do {
            let (_, response) = try await session.data(from: url)
            if let response = response as? HTTPURLResponse {
                status = "HTTP \(response.statusCode)"
            }
        } catch {
            status = error.localizedDescription
        }
    }
}
```

1. Tap **Send request** and wait for the HTTP status.
2. Tap **Open Network Inspector**, choose **Network**, and select the request.
3. Read the JSON in **Response body**. Collapse **Response headers** if they fill the screen.

NetInspect captures requests from sessions you configure explicitly. To add capture to a custom `URLSessionConfiguration`, pass it to `NetInspectURLSession.configuration(basedOn:)` before creating the session. Use the [monitoring UI guide](docs/monitoring-ui.md) for UIKit and shake-to-present.

### Alamofire

Applications that already depend on Alamofire can pass a NetInspect-enabled configuration when creating their session:

```swift
import Alamofire
import NetInspectURLSession

let session = Session(
    configuration: NetInspectURLSession.configuration(basedOn: .default)
)

session.request("https://jsonplaceholder.typicode.com/posts/1")
    .validate()
    .responseData { response in
        print(response.result)
    }
```

Pass the same configuration when using Alamofire customization:

```swift
let session = Session(
    configuration: NetInspectURLSession.configuration(basedOn: appURLSessionConfiguration),
    interceptor: authenticationInterceptor,
    serverTrustManager: trustManager,
    eventMonitors: eventMonitors
)
```

Route calls through your configured `Session` to capture them in NetInspect.

## Products

| Product | Use it for |
| --- | --- |
| `NetInspectCore` | Configuration, events, storage, redaction, logs, and JSON export |
| `NetInspectURLSession` | Capturing HTTP traffic from configured sessions |
| `NetInspectUI` | The iOS SwiftUI/UIKit monitor and shake-to-present integration |
| `NetInspectTransport` | Sending sanitized event batches to an HTTP endpoint |

## Documentation

- [Documentation index](docs/README.md)
- [Getting started](docs/getting-started.md)
- [Configuration reference](docs/configuration.md)
- [Monitoring UI](docs/monitoring-ui.md)
- [Logging and export](docs/logging-and-export.md)
- [Telemetry](docs/telemetry.md)
- [Privacy and security](docs/privacy-and-security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Architecture decisions](docs/architecture/README.md)

## Demo

Open `Examples/NetInspectDemo/NetInspectDemo.xcodeproj`, select the `NetInspectDemo` scheme, and run it on an iOS 15+ Simulator or device. See the [demo guide](Examples/NetInspectDemo/README.md).

## Development

Run package tests from the repository root:

```bash
swift test
```

Build the demo without code signing:

```bash
xcodebuild \
  -project Examples/NetInspectDemo/NetInspectDemo.xcodeproj \
  -scheme NetInspectDemo \
  -sdk iphonesimulator \
  -configuration Debug \
  -derivedDataPath /tmp/NetInspectDemoDerivedData \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## Project status

NetInspect is currently pre-release. Public APIs may change before the first stable version. Issues and focused pull requests are welcome through GitHub.
