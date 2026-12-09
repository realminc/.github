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
* [OA documentation](https://dev.realm.ws/oa)
* [v0.20.0 source](https://github.com/realminc/oa/tree/v0.20.0)
* OA v0.20.0 and later are licensed under [Apache License 2.0](https://realm.ws/oa-license.txt). See the [third-party notices](https://realm.ws/oa-notice.md).

### [ALM](https://github.com/realminc/alm)

On-device audio model training, local Vulkan GPU enhancement, and Studio
tooling built on OA. Ships a native cross-platform runtime (`alm`), 48 kHz
speech denoising weights, and a local-first Studio interface. Released under
the [Apache License 2.0](https://github.com/realminc/alm/blob/main/LICENSE).

* [ALM Studio](https://alm.realm.ws/)
* [v0.10.0 release](https://github.com/realminc/alm/releases/tag/v0.10.0)

### [OA SDK](https://github.com/realminc/oasdk)

Runnable tutorials, examples, benchmarks, and validation workloads for OA. The
SDK demonstrates how to build on the public OA API, including how to run custom
GPU kernels through the same Vulkan runtime.

* [SDK documentation](https://dev.realm.ws/oa/reference/sdk)
* [v0.21.0 release](https://github.com/realminc/oasdk/releases/tag/v0.21.0)

### [OADS](https://github.com/realminc/oads) · Open Architecture Datasets

Dataset packs and loaders for OA in Rust and Python, covering images, audio,
text, video, and tabular data. Loaders fetch packs on first use, verify their
size and digest, and upload decoded samples to the GPU as `oa::Matrix` values.

* Rust crate [`oadsrust`](https://crates.io/crates/oadsrust)
* Python package [`oadspython`](https://pypi.org/project/oadspython/)
* [OADS documentation](https://dev.realm.ws/oads)
* [v0.6.0 release](https://github.com/realminc/oads/releases/tag/v0.6.0)

### [VK](https://github.com/realminc/vk)

Rust Vulkan bindings with cached dispatch and an integrated allocator for
graphics, games, and GPU compute. The Cargo package is `vkrust` and the library
namespace is `vk`. Released under the MIT license.

* Rust crate [`vkrust`](https://crates.io/crates/vkrust)
* [VK documentation](https://dev.realm.ws/vk)
* API reference on [docs.rs](https://docs.rs/vkrust/latest/vk/)

## Links

* [Realm website](https://realm.ws/)
* [Developer documentation](https://dev.realm.ws/)
* [ALM Studio](https://alm.realm.ws/)

***

Built to be verified.
