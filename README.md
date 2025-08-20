# golang-grpc

Here's a **simple "Hello World" example** using **gRPC in Golang**, broken down step-by-step. This includes:

1. Defining the protobuf service
2. Generating Go code from `.proto`
3. Implementing server
4. Implementing client
5. Running everything

---

## 🔧 Step 1: Install Prerequisites

Before you start:

```bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

Add `$GOPATH/bin` to your `$PATH` if it isn't already.

Also, install `protoc` (Protocol Buffers compiler) if not installed.

---

## 📄 Step 2: Create the `.proto` file

`proto/helloworld.proto`

```proto
syntax = "proto3";

package helloworld;

option go_package = "example.com/hello/proto;helloworld";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

---

## ⚙️ Step 3: Generate Go Code

Run this in the root of your project:

```bash
protoc --go_out=. --go-grpc_out=. proto/helloworld.proto
```

This generates:

* `proto/helloworld.pb.go`
* `proto/helloworld_grpc.pb.go`

---

## 🖥️ Step 4: Implement the gRPC Server

`server/main.go`

```go
package main

import (
	"context"
	"log"
	"net"

	pb "example.com/hello/proto"
	"google.golang.org/grpc"
)

type server struct {
	pb.UnimplementedGreeterServer
}

func (s *server) SayHello(ctx context.Context, req *pb.HelloRequest) (*pb.HelloReply, error) {
	log.Printf("Received: %s", req.Name)
	return &pb.HelloReply{Message: "Hello " + req.Name}, nil
}

func main() {
	lis, err := net.Listen("tcp", ":50051")
	if err != nil {
		log.Fatalf("Failed to listen: %v", err)
	}
	s := grpc.NewServer()
	pb.RegisterGreeterServer(s, &server{})
	log.Println("Server is running on port 50051")
	if err := s.Serve(lis); err != nil {
		log.Fatalf("Failed to serve: %v", err)
	}
}
```

---

## 👨‍💻 Step 5: Implement the gRPC Client

`client/main.go`

```go
package main

import (
	"context"
	"log"
	"time"

	pb "example.com/hello/proto"
	"google.golang.org/grpc"
)

func main() {
	conn, err := grpc.Dial("localhost:50051", grpc.WithInsecure())
	if err != nil {
		log.Fatalf("Did not connect: %v", err)
	}
	defer conn.Close()

	c := pb.NewGreeterClient(conn)

	ctx, cancel := context.WithTimeout(context.Background(), time.Second)
	defer cancel()

	r, err := c.SayHello(ctx, &pb.HelloRequest{Name: "World"})
	if err != nil {
		log.Fatalf("Could not greet: %v", err)
	}
	log.Printf("Greeting: %s", r.Message)
}
```

---

## ▶️ Step 6: Run it

1. Start the server:

```bash
go run server/main.go
```

2. In another terminal, run the client:

```bash
go run client/main.go
```

---

## ✅ Output

Server logs:

```
Server is running on port 50051
Received: World
```

Client output:

```
Greeting: Hello World
```


