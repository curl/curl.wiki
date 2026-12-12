# OpenSSL fork situation

curl can be built with many different TLS libraries. The most common choice is OpenSSL, but over the past years, several forks have emerged, each with different goals, features, and trade-offs. Supporting these OpenSSL forks means having to deal with with differences in API stability, feature availability (ex. QUIC and ECH), as well as build environments.

curl supports the following OpenSSL variants:

<!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Fork | Maintained By | Description | QUIC API | ECH Support | Release Model
-- | -- | -- | -- | -- | --
OpenSSL | OpenSSL Project | The official, most widely used TLS library. | New + Original (3.5+) | Yes (4.0+) | Yes, regular
BoringSSL | Google | A streamlined fork for Google's needs; not for general use. | Original | Yes | No releases
AWS-LC | Amazon | A fork of BoringSSL with stable releases and long-term support. | Original | Yes | Yes, regular
QuicTLS | Akamai/Microsoft | A minimal fork of OpenSSL focused on providing the original QUIC API. | Original | Not yet | Planned
LibreSSL | OpenBSD Project | A security-focused fork aiming to modernize and simplify the codebase. | Original | No | Yes, regular
AmiSSL | AmiSSL Project | A fork for AmigaOS that maintains API compatibility with OpenSSL. | New + Original | No | Yes, regular


## AmiSSL

This is a fork done for users on AmigaOS. From an API point of view, this
looks like vanilla OpenSSL.

## AWS-LC

This is a BoringSSL fork done by Amazon. It provides the same API BoringSSL
does.

- offers a OpenSSL 1.1 like API
- makes releases
- features the "original" QUIC API
- supports ECH
- requires a C++ library
- has `SSL_CTX_set_default_read_buffer_len()` but unreliable. Reported [fixed](https://github.com/aws/aws-lc/issues/2650#issuecomment-3294224049) in 1.61.0. [[link]](https://github.com/aws/aws-lc/issues/2650) [[link]](https://github.com/curl/curl/pull/18434)
- requires MSVC for native Windows threading. [Fixed](https://github.com/aws/aws-lc/blob/51cbeccf8ea55db59a5e53f405e17a5468d9f62b/crypto/thread_win.c#L207-L218) for mingw-w64 + clang in 5.6.0 (gcc is unsupported). [[link]](https://github.com/aws/aws-lc/pull/3405) [[link]](https://github.com/aws/aws-lc/commit/8cca33b97eb64be944a3d90406230676e8a7b931)
- symbol hiding issues
- very large source tarball (155+ MB, as of 5.12.0 in October 2026)
- ~~requires Windows 7 minimum with mingw-w64~~ [[link]](https://github.com/aws/aws-lc/blob/6d2eb62ba375ebba7ab20ab277332f5bff9e13f0/CMakeLists.txt#L510) by 5.0.0 this is no longer enforced for clang, and <Win7 support got unlocked for mingw-w64 in source [[link]](https://github.com/aws/aws-lc/pull/2668) [[link]](https://github.com/aws/aws-lc/pull/3239), then by 5.14.0 for gcc [[link]](https://github.com/aws/aws-lc/pull/3660)
- multiple issues when building with gcc on macOS [[link]](https://github.com/curl/curl-for-win/discussions/44#discussioncomment-19164132)
- supports standard build system (cmake)
- contributing: responsive, easy

## BoringSSL

This is a fork run by Google for Google.

- offers a OpenSSL 1.1 like API
- makes no releases
- features the "original" QUIC API
- supports ECH
- requires a C++ library
- requires MSVC for native Windows threading, and ASM support [[link]](https://github.com/curl/curl-for-win/blob/e7a1232f3478a85f1d8e57f75703421e2f958812/boringssl.patch) [[link]](https://boringssl.googlesource.com/boringssl/+/refs/tags/0.20250818.0/crypto/thread_win.cc#149)
- lacks option to disable debug info, reproducibility issues [[link]](https://boringssl.googlesource.com/boringssl/+/refs/tags/0.20250818.0/CMakeLists.txt#138)
- lacks mingw-w64 support [[link]](https://github.com/google/boringssl/pull/32)
- supports standard build systems (bazel, cmake)
- contributing: almost impossible, also requires [CLA](https://cla.developers.google.com/about/google-individual)

## LibreSSL

This is a fork initially done by OpenBSD developers.

- offers a OpenSSL 1.1 like API
- lacks support for ECH [[link]](https://github.com/libressl/portable/issues/546)
- lacks support for TLSv1.3 session tickets/resumption [[link]](https://github.com/libressl/portable/issues/719) [[link]](https://github.com/curl/curl/issues/18031#issuecomment-3144406973) [[breaks FTPS]](https://github.com/curl/curl/discussions/18536)
- lacks support for server certificates signed with ED25519 [[link]](https://github.com/libressl/portable/issues/821) [[link]](https://github.com/curl/curl-for-win/discussions/78) [update 2026-12: less of an issue with P-256 quasi-deprecated]
- lacks support for `SSL_set0_wbio()` function [[link]](https://github.com/libressl/portable/issues/838)
- only supports `SSLKEYLOGFILE` for TLS <= 1.2 [[link]](https://github.com/libressl/openbsd/issues/127) [[link]](https://marc.info/?l=libressl&m=158908819814107) [[link]](https://github.com/curl/curl/issues/18236) [[link]](https://github.com/curl/curl/issues/13672)
- lacks ASM support for arm64
- seems to not provide the proper error queue at all times [[link]](https://github.com/curl/curl/issues/18297)
- symbol hiding issues [[link]](https://github.com/libressl/portable/issues/957)
- supports standard build systems (autotools, cmake)
- contributing: responsive, easy

## OpenSSL

- offers a QUIC implementation (that underperforms)
- offers the "new" QUIC API
- supports ECH (4.0+) [[link]](https://github.com/openssl/openssl/pull/22938)
- Windows vulnerability with configuration [[link]](https://github.com/openssl/openssl/issues/24528)
- performance problems in OpenSSL 3 [[link]](https://www.haproxy.com/blog/state-of-ssl-stacks) [[link]](https://www.memorysafety.org/blog/rustls-server-perf/) [[link]](https://github.com/openssl/openssl/issues/19612)
- large footprint [[link]](https://github.com/curl/curl-for-win/commit/c90c3c1ea5b9ddeed8b0f87afe2aff6dee0adb35)
- depends on Linux kernel headers (`linux/mman.h`). Can be disabled by `no-secure-memory` build-time option.
- throws a GUI `MessageBox()` in default Windows builds in some error cases. [[link]](https://github.com/openssl/openssl/commit/9f2027e56d9e82dc89f079ed285d5571cbee5592) [[link]](https://github.com/openssl/openssl/commit/b2b4dfcca6cf2230107a711f7af1cd8ee3f74229) [[link]](https://github.com/curl/curl-for-win/discussions/44#discussioncomment-19694064) [[workaround]](https://github.com/curl/curl-for-win/commit/aa9c9d77ed7080191c99676972b63865f87f61e5)
- uses non-standard build system
- source code readability issues, API complexity [[talk]](https://youtu.be/RUIguklWwx0) [[article]](https://cryptography.io/en/latest/statements/state-of-openssl/)
- contributing: complicated, also requires [CLA](https://openssl-library.org/policies/cla/)

## QuicTLS

[[Started]](https://github.com/quictls/openssl/releases) as a project run by Akamai and Microsoft with the express goal of
providing an OpenSSL version close to the original but with the original QUIC
API. Now it's a separate fork.

- [[Many modernization changes]](https://github.com/quictls/quictls/blob/main/CHANGES.md)

# QUIC

- 2018: BoringSSL introduced a QUIC API (known as the Original above)
- 2019: a PR for OpenSSL for the same API was offered 
- 2021: OpenSSL rejected the PR
- 2023: OpenSSL introduced their own QUIC implementation, we call it OpenSSL-QUIC
- 2025: OpenSSL released 3.4.1, which is the minimum version curl recommends for OpenSSL-QUIC
- 2025: OpenSSL released 3.5.0 introduced the "New" QUIC API so that other QUIC implementations can use OpenSSL

The OpenSSL-QUIC is **much** slower than the competition (ngtcp2 for example), uses **a lot** more memory and has quite an inefficient API. For these reasons, curl still considers the OpenSSL-QUIC backend *experimental*.

![HTTP_3 for scania,js(2)](https://github.com/user-attachments/assets/6b6bd518-8c06-456a-9776-a43f73796b7e)

# Build times from source compared

Fork               | Version      | Time  |
:----------------- | :----------- | ----: |
AWS-LC             | 1.60.0       |   41s |
BoringSSL          | 0.20250818.0 |  1m8s |
LibreSSL           | 4.1.0        |   27s |
OpenSSL            | 3.5.2        | 2m25s |
quiche + BoringSSL | 0.24.6       |  1m9s |
QuicTLS            | 3.3.0        | 1m46s |

As seen with lib-only (where supported) builds on GHA ubuntu-24.04,
via https://github.com/curl/curl/commit/0455d8772a1af20ce63c46c5738582aa9b1b8441

# Family tree

![OpenSSL-fork-family-tree1](https://github.com/user-attachments/assets/7e77d3d6-5fcb-4dfc-be40-fe59c5444fc0)
