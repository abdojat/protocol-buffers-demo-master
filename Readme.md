# Protocol Buffers demos

This Java/Python lab shows how a `Book` or a list of students is serialized and read back.

## Compare the same book as Protobuf and JSON

Use JDK 25 (as configured in [pom.xml](pom.xml)) and Maven. The generated Java
classes are checked in, so `protoc` is not needed to run the example. From the
repository root:

```sh
mvn -q "-Duser.language=en" "-Duser.country=US" compile org.codehaus.mojo:exec-maven-plugin:3.5.0:java "-Dexec.mainClass=org.ds.BookDemo"
```

[BookDemo.java](src/main/java/org/ds/BookDemo.java) serializes and reads back the
`Book` defined in [book.proto](src/proto/book.proto). It also measures the UTF-8
bytes of this minified JSON for the **same values** (excluding the line break):

```json
{"title":"Distributed Systems","author":"John Smith","isbn":"9781234567890","year":2024,"category":"TECHNOLOGY"}
```

| Representation | Payload size |
| --- | ---: |
| Protobuf binary | 53 bytes |
| Minified UTF-8 JSON | 112 bytes |
| Difference | 59 bytes |

These are payload sizes for this fixture, not an HTTP/gRPC framing, compression,
or speed comparison. Different inputs and JSON formatting can change the result.
The demo builds JSON from known fixture values; use a JSON serializer for arbitrary
text that may need escaping.

## Student example: debug text is not JSON

The [student demo](src/main/java/org/ds/Main.java) serializes two students as
**24 Protobuf bytes** and prints the parsed list as Java/Protobuf debug text.
A display such as `[name: "Mohamad" …]` is not JSON and is not used as a size
baseline.

```sh
mvn -q compile org.codehaus.mojo:exec-maven-plugin:3.5.0:java "-Dexec.mainClass=org.ds.Main"
```

## Regenerate Java message classes (optional)

Use [protoc](https://protobuf.dev/programming-guides/proto3/#generating) compatible
with the project's Protobuf Java runtime (the checked-in code was generated with
28.2):

```sh
protoc --proto_path=src/proto --java_out=src/main/java src/proto/book.proto src/proto/student.proto
```

See the [Java Generated Code Guide](https://protobuf.dev/reference/java/java-generated/#invocation).
