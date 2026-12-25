## Open-Source Contributions

### Code

#### OpenSearch Project
- [https://github.com/opensearch-project/security/pull/4071] Log details for password verification requirements on plugin startup
- [https://github.com/opensearch-project/OpenSearch/pull/11816]: Fix `painless` scripting language parsing of single-line comments
- [https://github.com/opensearch-project/opensearch-js/pull/378]: Fix type definition of BulkOperation in OpenSearch JS client
- [https://github.com/opensearch-project/opensearch-migrations/pull/1335]: Describe how to use snapshot cli tooling for SigV4 protected OpenSearch Services
- [<https://github.com/opensearch-project/opensearch-rs/pull/245>]: Add Rust client constructors for bulk create operations without an explicit `_id`

#### Amazon

#### Other Projects
- [https://github.com/aws/aws-cdk/pull/36150]: Add build-time validation for Policy Documents
- [https://github.com/earthly/earthly/pull/1244]: implement `--required` ARGS in Earthfile
- [https://github.com/amzn/ion-cli/pull/22]: implement CLI tests and build workflow
- [https://github.com/amzn/ion-cli/pull/13]: add Dockerfile to build Rust, C FFI project
- [https://github.com/oracle/helidon/pull/860]: fix error handling in project example error handling
- [https://github.com/metalbear-co/mirrord/pull/182]: select container for mirrord to impersonate in k8s pod

### Reports and reproductions

- [<https://github.com/opensearch-project/OpenSearch/issues/18245#issuecomment-7853570301>]: Independently benchmark the [scroll header fix by `jwils`](https://github.com/opensearch-project/OpenSearch/pull/24005) on OpenSearch 2.19 and report search latency comparable to disabling task resource tracking
- [<https://github.com/opensearch-project/OpenSearch/issues/23162>]: Show that `max_clause_count` affects keyword-sort latency even for a single-clause query starting in OpenSearch 2.12.0
- [<https://github.com/opensearch-project/opensearch-java/issues/2145>]: Use a local HTTP fixture to reproduce a parsing failure in Java clients 3.9.0 and 3.10.0 when a successful `searchShards` response omits `attributes` and `transport_address`

### Documentation

- [<https://github.com/opensearch-project/documentation-website/pull/9706>]: Document how deleting an in-progress OpenSearch snapshot stops the operation and removes the partial snapshot
- [https://github.com/MicrosoftDocs/windows-uwp/pull/2998]: add context for `?` in Windows UMP Rust tutorial
- [https://github.com/MicrosoftDocs/terminal/pull/193]: better details for Windows Terminal ssh profile creation
- [https://github.com/aws-amplify/docs/pull/3128]: add notes on papercuts when using structured types with AWS Lambda Go Runtime
- [https://github.com/rust-lang/this-week-in-rust/pull/2865]: add Prime Video WASM/Rust blog post from Amazon Science
- [https://github.com/cncf/contribute/pull/93]: fix containerd contributing link
- [https://github.com/awsdocs/aws-go-developer-guide/pull/37]: improve Go example rendering for S3 Glacier examples
- [https://github.com/docker/docker.github.io/pull/13495]: fix Windows path troubleshooting link
- [https://github.com/ethereum/ethereum-org-website/pull/7679]: fix deep link in wiki's glossary
- [https://github.com/NixOS/nixpkgs/pull/224335]: upgrade earthly CLI version nixpkgs
