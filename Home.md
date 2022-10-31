# Orbweaver Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)
    * [Class Diagram](#class-diagram)

## Purpose
Describe the design and functionality the iOS Orbweaver networking library provides.

## Description
The Orbweaver library provided HTTP based networking services both for UIKit as well as SwiftUI/Combine applications. It's build on top of the following technologies provided by the iOS SDK:
- [URLSession](https://developer.apple.com/documentation/foundation/urlsession)
- [Operation](https://developer.apple.com/documentation/foundation/operation) (UIKit based networking) 
- [OperationQueue](https://developer.apple.com/documentation/foundation/operationqueue) (UIKit based networking) 
- [URLSession Publisher](https://developer.apple.com/documentation/foundation/urlsession/processing_url_session_data_task_results_with_combine) (Combine based networking)

For UIKit based applications networking, the use of operations gives us a higher degree of control of each task sent to the networking layer, allowing us to cancel an operation or check its current state (`isReady`, `isExecuting`, etcetera). The use of an operations queue allows us to start several operations concurrently or define dependencies among them.

> **Reference Article**  
> Our Networking layer design is strongly based in the one presented in: [Building a Networking Layer With Operations.](https://williamboles.com/building-a-networking-layer-with-operations/)


### Class Diagram
![Orbweaver-class-diagram](https://user-images.githubusercontent.com/19808804/197594208-2ef9dfe9-c8cb-468f-ba4c-b8f6c9f20ee0.png)


As show in the class diagram above the main classes in Orbweaver are:
* UIKit Specific
  * **QueueManager**: Allows clients to enqueue custom operations to be executed.
  * **ConcurrentOperation**: Is the base clase used by clients to create custom operations. Each operation provides a specific HTTP
request. 
* Combine Specific
  * **ReactiveOperation**: Allows to obtain data task publishers, by leveraging the [URLSession addition for the Combine framework](https://developer.apple.com/documentation/foundation/urlsession/processing_url_session_data_task_results_with_combine). 

* General
  * **URLRequestFactory**: Base clase used to create custom URLRequest for each needed HTTP request. 

Typically clients of the Networking Layer will need to:
- Update the **RequestConfig** struct.
- Create either **CustomConcurrentOperations** (for UIKit based networking) or **CustomReactiveOperations** (for SwiftUI / Combine based applications) and custom **URLRequestFactory** subclasses.
- Create the services classes (or other objects) that will consume those custom operations and URLRequest factories.
- Create model objects to be used as part of the request and/or parse the responses received from the backend. These are usually serialized to/from JSON.


