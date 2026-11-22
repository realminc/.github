# Realm Inc.

Realm is a research laboratory and engineering company. We work from first
principles, publish the evidence, and turn difficult systems research into
tools people can build with.

## Projects

### [OA](https://github.com/realminc/oa) — One API, Open Architecture

A GPU-first Rust library with native Python bindings for compute, ML, vision,
audio, media, data, crypto, render, UI, and plot through one explicit Vulkan
runtime. Rust defines the core API; Python runs on the same native runtime —
no second implementation. OA 0.12.0 is a public development preview.

- Rust crate: [`oarust`](https://crates.io/crates/oarust)
- Release: [v0.12.0 development preview](https://github.com/realminc/oa/releases/tag/v0.12.0)
- Source available under [BSL 1.1](https://github.com/realminc/oa/blob/main/LICENSE)

### [VK](https://github.com/realminc/vk)

MIT-licensed Rust Vulkan bindings with cached dispatch and an integrated
allocator — the low-level building blocks for graphics, games, and GPU
compute. The Cargo package is `vkrust`; the library namespace is `vk`.

- Rust crate: [`vkrust`](https://crates.io/crates/vkrust)
- API reference: [docs.rs/vkrust](https://docs.rs/vkrust/latest/vk/)

### [OADS](https://github.com/realminc/oads) — Open Architecture Datasets

Content-addressed dataset packs and loaders for OA — a
TensorFlow-Datasets-style catalog in Rust with native Python bindings.
Every pack records its exact bytes, SHAKE256-256 digest, and mirrors, is
fetched on first use with resumable downloads, and decodes straight to
`oa::Matrix` on the GPU. 23 loaders verified on real packs across image,
audio, text, video, and tabular domains. OADS 0.2.0 is a public
development preview.

- Rust crate: [`oadsrust`](https://crates.io/crates/oadsrust)
- Python package: [`oadspython`](https://pypi.org/project/oadspython/)
- Release: [v0.2.0 development preview](https://github.com/realminc/oads/releases/tag/v0.2.0)

## Links

- Website — [realm.software](https://realm.software)
- Developer documentation — [dev.realm.software](https://dev.realm.software)
- crates.io — [oarust](https://crates.io/crates/oarust) · [vkrust](https://crates.io/crates/vkrust) · [oadsrust](https://crates.io/crates/oadsrust)

---

Built to be verified.
