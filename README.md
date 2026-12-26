# api-styles-patterns

Seven small demos of common API styles and delivery patterns, each built around the same Orders domain, so you can compare how pagination, RPC, GraphQL batching, push, webhooks, BFFs and SOAP behave.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`rest-pagination`](./rest-pagination) | Offset vs cursor pagination when a row is inserted between pages | `java Main.java` |
| [`grpc-streaming`](./grpc-streaming) | gRPC unary call with a deadline, plus a server stream (in-process) | `mvn -q compile exec:java` |
| [`graphql-dataloader`](./graphql-dataloader) | N+1 queries collapsed into one batch by a hand-written DataLoader | `java Main.java` |
| [`websocket-sse`](./websocket-sse) | Server-Sent Events pushing order status over one HTTP response | `java Main.java` |
| [`webhooks-signed`](./webhooks-signed) | HMAC-signed webhook with replay window and sender retries | `java Main.java` |
| [`bff`](./bff) | One mobile endpoint fanning out to two services and trimming the result | `java Main.java` |
| [`soap-jaxws-legacy`](./soap-jaxws-legacy) | A SOAP 1.1 request and response built by hand over HTTP | `java Main.java` |

## Prerequisites

- Java 21 (all folders except `grpc-streaming` run with the JDK alone: no build tool, no network).
- Maven and access to Maven Central for `grpc-streaming` (gRPC 1.68.1, protobuf 3.25.5).

## Repository layout

```
.
├── rest-pagination/       Main.java + README.md
├── grpc-streaming/        pom.xml, src/main/proto/orders.proto, src/main/java/lab/Demo.java, README.md
├── graphql-dataloader/    Main.java + README.md
├── websocket-sse/         Main.java + README.md   (SSE only, no WebSocket code)
├── webhooks-signed/       Main.java + README.md
├── bff/                   Main.java + README.md
├── soap-jaxws-legacy/     Main.java + README.md
├── LICENSE
└── .gitignore
```

Every folder has its own README with the goal, the exact command, the expected output, what the demo proves, its trade-offs and when not to use it.

## Choosing a style (what these demos suggest)

| Need | Look at | Why |
| --- | --- | --- |
| Stable paging over data that changes | `rest-pagination` | Keyset cursor gave 0 duplicates where offset gave 1 |
| Typed, low-latency service-to-service calls, streaming | `grpc-streaming` | Unary + server stream, with deadlines |
| Many nested lookups behind one query | `graphql-dataloader` | 10 lookups collapse into 1 batch |
| Server-to-browser updates, one direction | `websocket-sse` | Plain HTTP `text/event-stream` |
| Notifying external systems of events | `webhooks-signed` | HMAC signature, replay window, retries (at-least-once) |
| One screen-shaped response for a client | `bff` | Parallel fan-out, trimmed fields |
| Integrating an existing SOAP service | `soap-jaxws-legacy` | What SOAP 1.1 looks like on the wire |

## Run everything

From the repository root, this runs the six JDK-only demos and stops at the first failure. Each one prints `OK` as its last line when its checks pass:

```bash
for d in rest-pagination graphql-dataloader websocket-sse webhooks-signed bff soap-jaxws-legacy; do
  (cd "$d" && java Main.java) || break
done
```

`grpc-streaming` is run separately with Maven (see its README).

## How to read it

Start with `rest-pagination`, which is the shortest, then follow the table. Each folder is standalone; run its command from inside the folder. The six JDK-only demos were re-run and print the outputs documented in their READMEs; only `grpc-streaming` has not been run end to end (it needs Maven Central, see its README).

## Further reading

- [gRPC Java basics](https://grpc.io/docs/languages/java/basics/) and [deadlines](https://grpc.io/docs/guides/deadlines/)
- [GraphQL: solving N+1 with DataLoader](https://github.com/graphql/dataloader)
- [MDN: Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [SOAP 1.1 note (W3C)](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/)
- [Use the Index, Luke: paging through results](https://use-the-index-luke.com/no-offset)
