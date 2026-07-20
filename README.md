# Go gRPC Communication Patterns

A simple Go project demonstrating the four core gRPC communication
patterns using Protocol Buffers:

-   Unary RPC
-   Server Streaming RPC
-   Client Streaming RPC
-   Bidirectional Streaming RPC

This repository is intended as a practical reference for learning how
gRPC clients and servers communicate in Go.

## Architecture

``` text
+-------------+        gRPC / HTTP2        +-------------+
|             |  ----------------------->  |             |
|  Go Client  |                            |  Go Server  |
|             |  <-----------------------  |             |
+-------------+                            +-------------+
          \                                  /
           \------ Protocol Buffers --------/
                  greet.proto
```

## Features

### 1. Unary RPC

The client sends one request and receives one response.

``` text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

RPC definition:

``` proto
rpc SayHello(NoParam) returns (HelloResponse);
```

### 2. Server Streaming RPC

The client sends one request and the server returns a stream of
responses.

``` text
Client ---- Request ----> Server
Client <--- Response 1 -- Server
Client <--- Response 2 -- Server
Client <--- Response N -- Server
```

RPC definition:

``` proto
rpc SayHelloServerStreaming(NamesList) returns (stream HelloResponse);
```

### 3. Client Streaming RPC

The client sends a stream of requests and receives one response from the
server.

``` text
Client ---- Request 1 --> Server
Client ---- Request 2 --> Server
Client ---- Request N --> Server
Client <--- Response ---- Server
```

RPC definition:

``` proto
rpc SayHelloClientStreaming(stream HelloRequest) returns (MessageList);
```

### 4. Bidirectional Streaming RPC

The client and server can independently send streams of messages to each
other.

``` text
Client ---- Request 1 ----> Server
Client <--- Response 1 ---- Server
Client ---- Request 2 ----> Server
Client <--- Response 2 ---- Server
```

RPC definition:

``` proto
rpc SayHelloBidirectionalStreaming(stream HelloRequest) returns (stream HelloResponse);
```

## Tech Stack

-   Go
-   gRPC
-   Protocol Buffers
-   HTTP/2

## Project Structure

``` text
golang-grpc/
├── client/
│   ├── main.go
│   ├── unary.go
│   ├── server_stream.go
│   ├── client_stream.go
│   └── bi_stream.go
├── server/
│   ├── main.go
│   ├── unary.go
│   ├── server_stream.go
│   ├── client_stream.go
│   └── bi_stream.go
├── proto/
│   ├── greet.proto
│   ├── greet.pb.go
│   └── greet_grpc.pb.go
├── go.mod
├── go.sum
└── README.md
```

## Prerequisites

Before running the project, install:

-   Go
-   Protocol Buffers compiler (`protoc`)
-   Go Protocol Buffers plugin
-   Go gRPC plugin

Install the Go plugins:

``` bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

Make sure your Go binary directory is available in your `PATH`.

## Generate Go Code from Proto

The service contract is defined in:

``` text
proto/greet.proto
```

Generate the Protocol Buffer and gRPC Go files with:

``` bash
protoc --go_out=. --go-grpc_out=. proto/greet.proto
```

This generates the Go types and gRPC client/server interfaces used by
the application.

## Install Dependencies

From the project root:

``` bash
go mod tidy
```

## Run the Server

Open a terminal in the project root and run:

``` bash
go run ./server
```

The gRPC server starts on:

``` text
localhost:8080
```

## Run the Client

Open another terminal and run:

``` bash
go run ./client
```

The current client entry point calls the bidirectional streaming
example.

To try another communication pattern, update `client/main.go` and enable
the required function:

``` go
callSayHello(client)                       // Unary
callSayHelloServerStream(client, names)    // Server streaming
callSayHelloClientStream(client, names)    // Client streaming
callHelloBidirectionalStream(client, names) // Bidirectional streaming
```

Enable only the example you want to run.

## Service Definition

The project exposes a `GreetService` with four RPC methods:

``` proto
service GreetService {
    rpc SayHello(NoParam) returns (HelloResponse);
    rpc SayHelloServerStreaming(NamesList) returns (stream HelloResponse);
    rpc SayHelloClientStreaming(stream HelloRequest) returns (MessageList);
    rpc SayHelloBidirectionalStreaming(stream HelloRequest) returns (stream HelloResponse);
}
```

## What This Project Demonstrates

This project provides hands-on examples of:

-   Defining gRPC services with Protocol Buffers
-   Generating Go client and server code from `.proto` files
-   Registering a gRPC service in Go
-   Connecting a Go gRPC client to a server
-   Unary request-response communication
-   Server-side streaming
-   Client-side streaming
-   Bidirectional streaming
-   Working with generated Protocol Buffer messages

## Possible Improvements

The project can be extended with:

-   TLS authentication
-   Unary and stream interceptors
-   Request validation
-   Structured logging
-   Error handling with gRPC status codes
-   Deadlines and timeouts
-   Context cancellation
-   Authentication and authorization
-   Health checks
-   Unit and integration tests
-   Docker support
-   Observability with metrics and tracing

## Author

**Sagar S Acharya**

Backend Engineer specializing in Go, microservices, distributed systems,
REST APIs, gRPC, GraphQL, and event-driven architectures.
