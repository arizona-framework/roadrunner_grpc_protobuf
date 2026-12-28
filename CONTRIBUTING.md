# Contributing to roadrunner_grpc_protobuf

How to report a bug, request a feature and submit your changes is in the
[contributing guide of arizona-framework](https://github.com/arizona-framework/.github/blob/main/CONTRIBUTING.md).
This page has what is special here.

## Setup

See `.tool-versions` for the required Erlang/OTP and rebar3 versions
(install via [mise](https://mise.jdx.dev/) or
[asdf](https://asdf-vm.com/)).

```bash
git clone https://github.com/arizona-framework/roadrunner_grpc_protobuf.git
cd roadrunner_grpc_protobuf
rebar3 compile
```

## Workflow

One command covers day-to-day development:

- **`rebar3 precommit`** -- run before every commit and before pushing.
  Checks the formatting, compiles, runs xref, hank and dialyzer, builds the
  docs, runs the eunit and Common Test suites with cover, and fails if line
  coverage drops below 100 %. CI runs the same command.

See `rebar.config` for the full alias list.

`./scripts/grpc_interop.sh` runs gRPC's own interop client against the
adapter over plaintext (h2c) and TLS, and grpcurl over plaintext. It needs Go. gRPC has no
interop client for HTTP/3, so the Common Test suites cover that. CI runs the
script, and the test suites, on every OTP release the package supports.
