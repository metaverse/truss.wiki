# Supported protobuf and gRPC features
Services with truss are defined with protobuf and gRPC files (`.proto` files).

truss has various levels of support for different protobuf language features. This page will briefly describe some supported and not currently supported features.

truss uses `proto3`. Check out the [language guide](https://developers.google.com/protocol-buffers/docs/proto3) and [specification](https://developers.google.com/protocol-buffers/docs/reference/proto3-spec). Also check out the [gRPC Overview](https://grpc.io/docs/guides/index.html).

### Supported:
- [Services](https://developers.google.com/protocol-buffers/docs/proto3#services)
- [All scalar value types](https://developers.google.com/protocol-buffers/docs/proto3#scalar)
- [Enumerations](https://developers.google.com/protocol-buffers/docs/proto3#enum)
- [Nested messages](https://developers.google.com/protocol-buffers/docs/proto3#nested)
- [Maps](https://developers.google.com/protocol-buffers/docs/proto3#maps)
- [HTTP 1.1 annotations](https://github.com/googleapis/googleapis/blob/928a151b2f871b4239b7707e1bb59258df3fe10a/google/api/http.proto#L36)
- [HTTP 1.1 headers](): TODO: Add truss link and docs.
- [gRPC metadata](https://grpc.io/docs/guides/concepts.html#metadata): TODO: Add truss link and docs.

### Not Currently Supported (Community Contributions Welcome).

| Not Supported | Issue |
|---|---|
| [oneof](https://developers.google.com/protocol-buffers/docs/proto3#oneof) | [#225](https://github.com/TuneLab/truss/issues/225) |
| [Multiple protobuf packages](https://developers.google.com/protocol-buffers/docs/proto3#importing-definitions) | [#201](https://github.com/TuneLab/truss/issues/201) |
| [Custom http verbs (including `HEAD`)](https://github.com/googleapis/googleapis/blob/928a151b2f871b4239b7707e1bb59258df3fe10a/google/api/http.proto#L263) | [#218](https://github.com/TuneLab/truss/issues/218) |
| HTTP 1.1 forms | [#223](https://github.com/TuneLab/truss/issues/223) |
| [Streaming](https://grpc.io/docs/guides/concepts.html#server-streaming-rpc) | [#125](https://github.com/TuneLab/truss/issues/125) |


If you would like to contribute support for a feature, click the linked issue to find out more.

If you find a feature not supported and not mentioned here, [please create an issue.](https://github.com/TuneLab/truss/issues/new)
