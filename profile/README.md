# Realm Inc.

Realm is a research laboratory and engineering company. We work from first
principles, publish the evidence, and turn difficult systems research into
tools people can build with.

## Projects

### [OA](https://github.com/realminc/oa) · One API, Open Architecture

A Rust library with native Python bindings for GPU compute, machine learning,
vision, audio, media, data, cryptography, rendering, UI, and plotting. Rust and
Python share one Vulkan runtime.

* Rust crate [`oarust`](https://crates.io/crates/oarust)
* Python package [`oapython`](https://pypi.org/project/oapython/)
* [v0.17.0 development preview](https://github.com/realminc/oa/releases/tag/v0.17.0)
* OA v0.20.0 and later are licensed under [Apache License 2.0](https://realminc.github.io/landing/oa-license.txt). See the [third-party notices](https://realminc.github.io/landing/oa-notice.md).

### [OA SDK](https://github.com/realminc/oasdk)

Runnable tutorials, examples, benchmarks, and validation workloads for OA. The
SDK demonstrates how to build on the public OA API, including how to run custom
GPU kernels through the same Vulkan runtime.

* [v0.17.0 release](https://github.com/realminc/oasdk/releases/tag/v0.17.0)

### [OADS](https://github.com/realminc/oads) · Open Architecture Datasets

Dataset packs and loaders for OA in Rust and Python, covering images, audio,
text, video, and tabular data. Loaders fetch packs on first use, verify their
size and digest, and upload decoded samples to the GPU as `oa::Matrix` values.

* Rust crate [`oadsrust`](https://crates.io/crates/oadsrust)
* Python package [`oadspython`](https://pypi.org/project/oadspython/)
* [v0.4.0 development preview](https://github.com/realminc/oads/releases/tag/v0.4.0)

### [VK](https://github.com/realminc/vk)

Rust Vulkan bindings with cached dispatch and an integrated allocator for
graphics, games, and GPU compute. The Cargo package is `vkrust` and the library
namespace is `vk`. Released under the MIT license.

* Rust crate [`vkrust`](https://crates.io/crates/vkrust)
* API reference on [docs.rs](https://docs.rs/vkrust/latest/vk/)

## Links

* [Realm website](https://realminc.github.io/landing/)
* [Developer documentation](https://realminc.github.io/developer/)

***

Built to be verified.
