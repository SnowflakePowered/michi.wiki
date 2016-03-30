# Michi

Michi is a lightweight (~300 LOC), dependency free transport-agnostic framework for implementing inter-process communication.

# Getting Started

Michi does not come with a transport by itself. Implement `Michi.Handlers.IRemoteHandler` using your transport of choice: Snowflake uses JSON over WebSockets. You can subclass `AsyncRemoteHandler` or `RemoteHandler` to implement a common pattern; use `AsyncRemoteHandler` if you don't want remote method calls to block the main thread.

Your handler should deserialze the payload into a `RemoteRequest`, call the specified function with the `RemoteFunctionParameters` using `RemoteFunctionCollection.Invoke`, and return a `RemoteResponse` with the result. Make sure that each parameter is serialized to the correct type. How this is done is left to an exercise to the reader.

## Initialize the `RemoteFunctionCollection`

A `RemoteFunctionCollection` must be used to contain invokable `RemoteFunction`.

## Add functions to the `RemoteFunctionCollection`.

Your CLR method must be wrapped into a `RemoteFunction`, as a request always expects a response. voids and actions will return null, and functions will return the result of the function.

Simply call `RemoteFunction.Make(this.MyFunction);`, and add the resulting `RemoteFunction` to the container. 

## RemoteFunctionAttribute

It is best practice to mark your function with a `RemoteFunctionAttribute`. Doing so allows you to specify a namespace for your method as well as a friendly name. Should you not specify this attribute, the CLR name of your method (which may be unpredictable) will be used, and `@` (the default namespace) as the namespace. This means that while lambda expressions can be added and exposed, they can not be reliably referred back to and called by the consumer.

## Passing parameters

Parameters inside a `RemoteFunctionParameters` must have the same name as the method that consumes them. Just write your functions normally, and the parameters will be passed to the correct order.

## Overloads

Overloads are not supported, and will never be due to performance concerns. Each exported function must have a unique method name, or the latest added function with the same name will be used. 

## Performance

Michi is designed to be extremely fast. The necessary reflection is done only once when the `RemoteFunction` is created using `Make`. The overhead of calling a function using `RemoteFunctionContainer.Invoke` is negligible, similar to the cost of a virtual function. Real-world performance dependent of the RemoteHandler.