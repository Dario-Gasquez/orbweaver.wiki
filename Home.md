# Orbweaver Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)
    * [Class Diagram](#class-diagram)

    * [Appendix A: Troubleshooting](#appendix-a-troubleshooting)

## Purpose
Describe the design and functionality the iOS Orbweaver networking library provides.

## Description
The Orbweaver library provided HTTP based networking services. It's build on top of the following native technologies provided by the iOS SDK:
- [URLSession](https://developer.apple.com/documentation/foundation/urlsession)
- [Operation](https://developer.apple.com/documentation/foundation/operation) (UIKit based networking) 
- [OperationQueue](https://developer.apple.com/documentation/foundation/operationqueue) (UIKit based networking) 
- [URLSession Publisher](https://developer.apple.com/documentation/foundation/urlsession/processing_url_session_data_task_results_with_combine) (Combine based networking)

For UIKit based applications networking, the use of operations gives us a higher degree of control of each task sent to the networking layer, allowing us to cancel an operation or check its current state (`isReady`, `isExecuting`, etcetera). The use of an operations queue allows us to enqueue several operations to be processed in a concurrent manner.
