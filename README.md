# Scala (Native) Binding Foundation

This project aims to bring foundational bindings to the Scala (Native) ecosystem. Developers can use these bindings to build higher-level bindings for libraries and frameworks.

Once these ideas mature, we can consider submitting them as formal Scala Native Improvement Proposals to [scala-native/improvement-proposals](https://github.com/scala-native/improvement-proposals).

> [!NOTES]
>
> Naming things is indeed hard. Or should we call it Scala Native Foundation instead? Feel free to suggest better names or improvements as the project evolves.

## Project status and scope

The project is still in the proposal and early development stages.

The project has three goals:

1. Introduce mature, well-tested bindings for widely used libraries such as SQLite, zlib, OpenSSL, and libuv.
2. Develop tools and conventions for generating, versioning, and releasing Scala Native bindings for C libraries.
3. Document best practices and patterns for creating and **maintaining** bindings as native libraries evolve.

The project does not aim to cover every native library. The same principles and techniques apply to C bindings for Scala WebAssembly (Wasm) targets, so adapting the generated bindings is one possible extension. Another one is support for Scala on the JVM through the Foreign Function and Memory (FFM) API, but it might not be the primary focus at this stage.

## Initial ideas and proposals

These proposals are preliminary and can change as the project evolves:

- Define a clear structure for foundational bindings
- Establish guidelines for versioning and releasing bindings
- Identify commonly used native libraries to prioritize for bindings
- Develop tooling to automate binding generation and maintenance
- Create examples and documentation to demonstrate best practices

The proposed practices use the designated bindgen tool at the core of the binding generation and maintenance process, ensuring that bindings are consistently generated and updated over time. The workflow is also designed to rely primarily on human oversight, with the help of agents and automated checks to ensure correctness.

> [!NOTE]
>
> I also plan to study how the [Rust-C++ Interoperability Initiative](https://rustfoundation.org/interop-initiative/) and Haskell's [`hs-bindgen`](https://github.com/well-typed/hs-bindgen) handle similar challenges. I will use what I learn to guide this project.
>
> Work in progress.

### Core principles

#### Compile-time type safety with no runtime overhead

The C application programming interface (API) describes what source code can use. The application binary interface (ABI) defines how compiled code exchanges data and calls functions. A binding needs information from both.

At compile time, the compiler uses the C headers and the target ABI to determine calling conventions and memory layouts. It does not need to inspect a shared object (`.so`) or query the linker for this information.

The following examples show C constructs that bindings must account for at compile time:

- Structs
  ```c
  typedef struct ssl_conn_close_info_st {
    uint64_t error_code, frame_type;
    const char *reason;
    size_t reason_len;
    uint32_t flags;
  } SSL_CONN_CLOSE_INFO;
  ```
- Enums
  ```c
  /* enum for the different supported SSL backends */
  typedef enum {
    CURLSSLBACKEND_NONE = 0,
    CURLSSLBACKEND_OPENSSL = 1,
    CURLSSLBACKEND_GNUTLS = 2,
    CURLSSLBACKEND_NSS                    CURL_DEPRECATED(8.3.0, "") = 3,
    CURLSSLBACKEND_OBSOLETE4 = 4,  /* Was QSOSSL. */
    CURLSSLBACKEND_GSKIT                  CURL_DEPRECATED(8.3.0, "") = 5,
    CURLSSLBACKEND_POLARSSL               CURL_DEPRECATED(7.69.0, "") = 6,
    CURLSSLBACKEND_WOLFSSL = 7,
    CURLSSLBACKEND_SCHANNEL = 8,
    CURLSSLBACKEND_SECURETRANSPORT        CURL_DEPRECATED(8.15.0, "") = 9,
    CURLSSLBACKEND_AXTLS                  CURL_DEPRECATED(7.61.0, "") = 10,
    CURLSSLBACKEND_MBEDTLS = 11,
    CURLSSLBACKEND_MESALINK               CURL_DEPRECATED(7.82.0, "") = 12,
    CURLSSLBACKEND_BEARSSL                CURL_DEPRECATED(8.15.0, "") = 13,
    CURLSSLBACKEND_RUSTLS = 14
  } curl_sslbackend;
  ```
- Typedefs
  ```c
  typedef void CURL;
  typedef void CURLSH;
  ```
- Constants
  ```c
  #define SSL_VERIFY_PEER 0x01
  ```
- Macros
  ```c
  #ifdef OPENSSL_ENGINE_STUBS
  #define OPENSSL_INIT_ENGINE_RDRAND 0
  #define OPENSSL_INIT_ENGINE_DYNAMIC 0
  #define OPENSSL_INIT_ENGINE_OPENSSL 0
  #define OPENSSL_INIT_ENGINE_CRYPTODEV 0
  #define OPENSSL_INIT_ENGINE_CAPI 0
  #define OPENSSL_INIT_ENGINE_PADLOCK 0
  #define OPENSSL_INIT_ENGINE_AFALG 0
  #endif
  ```

By contrast, a function declaration describes how to call a function. The linker or dynamic loader must resolve the corresponding symbol before the call can proceed.

- Function declarations for symbols that `libssl` exports
  ```c
  const SSL_METHOD *TLS_method(void);
  SSL_CTX *SSL_CTX_new(const SSL_METHOD *meth);
  void SSL_CTX_free(SSL_CTX *);
  ```

The linker can resolve the three function names in `libssl`.

| C construct               | Scala Native representation             | What to check                                                     |
| ------------------------- | --------------------------------------- | ----------------------------------------------------------------- |
| Exported function         | An `@extern` declaration                | Symbol name, calling convention, parameter types, and return type |
| Typedef                   | A type alias or a distinct opaque type  | Width and signedness of the underlying type on each target        |
| Struct with public fields | A `CStruct` layout with named accessors | Size, alignment, and field offsets                                |
| Opaque struct             | A pointer to a distinct handle type     | Which function creates the handle and which function releases it  |
| Enum or flag set          | A typed set of constants                | Numeric representation and which values callers can combine       |

> [!WARNING]
>
> This table does not cover every C construct. Some constructs, such as macros, can require a different representation in Scala Native.

We plan to explore two ways to represent C constructs accurately in Scala Native while preserving ABI compatibility with the shared library:

- At compile time, expand C macros and convert their values to Scala Native constants. Account for `#ifdef` and `#undef` directives and macro definitions from the environment, configuration files, and compiler flags.
- For symbols that the linker resolves at link time, use `@extern` declarations in Scala Native. Match the symbol names, calling conventions, and types in the C declarations.

#### File and module organization

We propose the following conventions for organizing Scala Native bindings and defining their public API:

- Organize binding projects by upstream project.
- Use each shared object (`.so`) as the boundary for a public module and its ABI.
- Organize internal modules by header file (`.h`) within each public module.

For example, OpenSSL ships shared objects such as `libssl.so` and `libcrypto.so` and headers such as `x509.h`, `ssl.h`, `asn1.h`, and `crypto.h`. In this layout, `libcrypto.so` corresponds to the public `libcrypto` module. Headers such as `asn1.h` and `crypto.h` correspond to its internal modules.

For a binding project named `snbf-openssl`, we propose this directory structure:

```tree
. openssl/                    // root of the module
|-- resources                 // resource files for the module
|-- src/
|   \-- openssl
|       |-- _libcrypto        // internal module for <libcrypto.so>
|       |-- _libssl           // internal module for <libssl.so>
|       |-- libcrypto.scala   // public module interface for <libcrypto.so>
|       \-- libssl.scala      // public module interface for <libssl.so>
\-- tests                     // test files for the module
```

Each internal module has a directory for its header. For example, `_libssl/ssl` groups the Scala files for `ssl.h` by the kind of C construct they represent:

```tree
.
|-- _libcrypto/
|   |-- asn1     // Corresponding to <asn1.h>
|   |-- x509     // Corresponding to <x509.h>
|   |   |-- Constants.scala
|   |   |-- Structs.scala
|   |   |-- Enumerations.scala
|   |   |-- Functions.scala
|   |   \-- Types.scala
|   |-- pkcs12   // Corresponding to <pkcs12.h>
|   \-- ...
\-- _libssl/
    \-- ssl      // Corresponding to <ssl.h>
        |-- Constants.scala
        |-- Structs.scala
        |-- Enumerations.scala
        |-- Functions.scala
        \-- Types.scala
```

Within each library, the source layout follows the upstream headers so maintainers can compare changes across releases.

`libssl` exports `SSL_CTX_new`, while `libcrypto` exports `X509_free`. A header can refer to types from both libraries. The two Scala modules must share one definition of each common type so callers can pass pointers between them.

##### Internal module layout

The following examples show how separate Scala files represent enumerations, constants, types, and functions from `ssl.h`.

```scala
// openssl/_libssl/ssl/Enumerations.scala
package snbf.openssl._libssl.ssl

private[ssl] object Enumerations:

  opaque type SSL_VERIFY = CInt
  object SSL_VERIFY extends _BindgenEnumCInt[SSL_VERIFY]:
    given _tag: Tag[SSL_VERIFY] = Tag.Int

    inline def define(inline a: Int): SSL_VERIFY = a.toInt

    extension (a: SSL_VERIFY)
      inline def &(b: SSL_VERIFY): SSL_VERIFY = a & b
      inline def |(b: SSL_VERIFY): SSL_VERIFY = a | b
      inline def is(b: SSL_VERIFY): Boolean   = (a & b) == b

    val NONE                 = define(0x00)
    val PEER                 = define(0x01)
    val FAIL_IF_NO_PEER_CERT = define(0x02)
    val CLIENT_ONCE          = define(0x04)
    val POST_HANDSHAKE       = define(0x08)
```

```scala
// openssl/_libssl/ssl/Constants.scala
package snbf.openssl._libssl.ssl

import scala.scalanative.unsafe.*
import scala.scalanative.unsigned.UnsignedRichInt

private[openssl] object Constants:
  // Some values depend on how the C preprocessor expands macros in the headers.
  // This example uses final vals. The generator should evaluate the macros at compile time.


  final val SSL_CT_VALIDATION_PERMISSIVE: CUnsignedInt = 0.toUInt
  final val SSL_CT_VALIDATION_STRICT: CUnsignedInt = 1.toUInt

  /* Maximum plaintext length: defined by SSL/TLS standards */
  final val SSL3_RT_MAX_PLAIN_LENGTH = 16384
  /* Maximum compression overhead: defined by SSL/TLS standards */
  final val SSL3_RT_MAX_COMPRESSED_OVERHEAD = 1024
  /* Maximum block size used in all ciphersuites. Currently 16 for AES.   */
  final val SSL_RT_MAX_CIPHER_BLOCK_SIZE = 16

  /**
   * This is the maximum MAC (digest) size used by the SSL library. Currently maximum of 20 is used
   * by SHA1, but we reserve for future extension for 512-bit hashes.
   */
  final val SSL3_RT_MAX_MD_SIZE = 64

  /**
   * The standards give a maximum encryption overhead of 1024 bytes. In practice the value is lower
   * than this. The overhead is the maximum number of padding bytes (256) plus the mac size.
   */
  final val SSL3_RT_MAX_ENCRYPTED_OVERHEAD = 256 + SSL3_RT_MAX_MD_SIZE

  final val SSL3_RT_HEADER_LENGTH = 5
  final val SSL3_RT_MAX_COMPRESSED_LENGTH = SSL3_RT_MAX_PLAIN_LENGTH
  final val SSL3_RT_MAX_ENCRYPTED_LENGTH = SSL3_RT_MAX_ENCRYPTED_OVERHEAD + SSL3_RT_MAX_COMPRESSED_LENGTH
  final val SSL3_RT_MAX_PACKET_SIZE = SSL3_RT_MAX_ENCRYPTED_LENGTH + SSL3_RT_HEADER_LENGTH
  final val SSL3_RT_SEND_MAX_ENCRYPTED_OVERHEAD = SSL_RT_MAX_CIPHER_BLOCK_SIZE + SSL3_RT_MAX_MD_SIZE
```

```scala
// openssl/_libssl/ssl/Types.scala
package snbf.openssl._libssl.ssl

/// Header bindings for OpenSSL <openssl/ssl.h>
///
/// References:
///
/// 1. https://github.com/openssl/openssl/blob/master/include/openssl/ssl.h.in
private[openssl] object Types:
  opaque type SSL_CONN_CLOSE_INFO = CStruct5[ULong, ULong, CString, USize, UInt]

  object SSL_CONN_CLOSE_INFO:
    given _tag: Tag[SSL_CONN_CLOSE_INFO] =
      Tag.materializeCStruct5Tag[ULong, ULong, CString, USize, UInt]

    // Allocates SSL_CONN_CLOSE_INFO on the heap without initializing or zeroing its fields.
    def apply()(using Zone): Ptr[SSL_CONN_CLOSE_INFO] =
      scala.scalanative.unsafe.alloc[SSL_CONN_CLOSE_INFO](1)
    def apply(
        error_code: ULong,
        frame_type: ULong,
        reason: CString,
        reason_len: USize,
        flags: UInt,
    )(using Zone): Ptr[SSL_CONN_CLOSE_INFO] =
      val _ptr = apply()
      (!_ptr).error_code = error_code
      (!_ptr).frame_type = frame_type
      (!_ptr).reason = reason
      (!_ptr).reason_len = reason_len
      (!_ptr).flags = flags
      _ptr

    extension (struct: SSL_CONN_CLOSE_INFO)
      def error_code: ULong = struct._1
      def error_code_=(value: ULong): Unit = !struct.at1 = value
      def frame_type: ULong = struct._2
      def frame_type_=(value: ULong): Unit = !struct.at2 = value
      def reason: CString = struct._3
      def reason_=(value: CString): Unit = !struct.at3 = value
      def reason_len: USize = struct._4
      def reason_len_=(value: USize): Unit = !struct.at4 = value
      def flags: UInt = struct._5
      def flags_=(value: UInt): Unit = !struct.at5 = value
```

```scala
// openssl/_libssl/ssl/Functions.scala
package snbf.openssl._libssl.ssl

@extern
private[openssl] trait Functions extends MacroFunctions:

  def SSL_CTX_new(meth: Ptr[SSL_METHOD]): Ptr[SSL_CTX] = extern

  def SSL_CTX_check_private_key(ctx: Ptr[SSL_CTX]): CInt = extern

  def SSL_CTX_clear_options(ctx: Ptr[SSL_CTX], op: SSL_OP): SSL_OP = extern

  def SSL_CTX_compress_certs(ctx: Ptr[SSL_CTX], alg: CInt): CInt = extern

  def SSL_CTX_config(ctx: Ptr[SSL_CTX], name: CString): CInt = extern

  def SSL_CTX_ct_is_enabled(ctx: Ptr[SSL_CTX]): CInt = extern

  def SSL_CTX_ctrl(ctx: Ptr[SSL_CTX], cmd: SSL_CTRL, larg: CLongInt, parg: Ptr[Byte]): CLongInt = extern

```

In `libssl.scala`, import the `Functions` trait and export the bindings for the target platform:

```scala
package snbf.openssl.libssl

import scala.scalanative.meta.LinktimeInfo.isWindows
import scala.scalanative.unsafe.{extern, link}

import _root_.snbf.openssl._libssl.ssl.Functions


@link("libssl")
@link("libcrypto")
@extern
private object FunctionsWindows extends Functions

@link("ssl")
@link("crypto")
@extern
private object FunctionsUnix extends Functions

private final val Funcs = if isWindows then FunctionsWindows else FunctionsUnix

export ssl.Constants.*
export ssl.Enumerations.*
export ssl.Types.*
export Funcs.*
```

The link name depends on the platform and the OpenSSL distribution. For example, Linux builds typically use `libssl.so`, macOS builds use `libssl.dylib`, and Windows builds can use `ssl.lib`. Static builds can require additional libraries at link time.

##### Public module interface

Downstream applications can import `snbf.openssl.libssl` to call OpenSSL functions:

```scala
import snbf.openssl.libssl

@main
def main(args: Array[String]): Unit = {
  given zone: Zone = Zone.open()
  val ssl = libssl.SSL_CTX_new(libssl.TLS_method())

  try {
    val stackOfCiphers = libssl.SSL_CTX_get_ciphers(ssl)
    val numCiphers = libssl.ossl_sk_SSL_CIPHER_num(stackOfCiphers)

    println(s"Number of ciphers: ${numCiphers}")
    0.until(numCiphers).foreach { i =>
      val cipher = libssl.snhttp_ossl_sk_SSL_CIPHER_value(stackOfCiphers, i)
      println(s"Cipher ${i}: ${fromCString(libssl.SSL_CIPHER_get_name(cipher))}")
    }
  }
  finally
    libssl.SSL_CTX_free(ssl)

  zone.close()
}
```

The bindings expose only two namespaces to users: `libcrypto` and `libssl`.

The `scala-native-http` project shows how this layout works in practice. See its [example](https://github.com/lqhuang/scala-native-http/blob/main/examples/ssl-context/src/main.scala) and [source code](https://github.com/lqhuang/scala-native-http/blob/main/modules/openssl/src/libssl.scala).

#### Two ways to order functions and symbols

The goal is for the binding generator to preserve the structure and documentation of the upstream C headers. This makes it easier to compare releases and update the bindings.

We propose two ways to order functions and symbols in the generated Scala bindings:

1. Follow the order in the upstream headers.

   ```c
   CURL_EXTERN CURL *curl_easy_init(void);
   CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
   CURL_EXTERN CURLcode curl_easy_perform(CURL *curl);
   CURL_EXTERN void curl_easy_cleanup(CURL *curl);

   /*
   * NAME curl_easy_duphandle()
   *
   * DESCRIPTION
   *
   * Creates a new curl session handle with the same options set for the handle
   * passed in. Duplicating a handle could only be a matter of cloning data and
   * options, internal state info and things like persistent connections cannot
   * be transferred. It is useful in multi-threaded applications when you can run
   * curl_easy_duphandle() for each new thread to avoid a series of identical
   * curl_easy_setopt() invokes in every thread.
   */
   CURL_EXTERN CURL *curl_easy_duphandle(CURL *curl);

   /*
   * NAME curl_easy_reset()
   *
   * DESCRIPTION
   *
   * Re-initializes a curl handle to the default values. This puts back the
   * handle to the same state as it was in when it was created.
   *
   * It does keep: live connections, the Session ID cache, the DNS cache and the
   * cookies.
   */
   CURL_EXTERN void curl_easy_reset(CURL *curl);
   ```

   ```scala
   def curl_easy_init(): Ptr[CurlHandle] =
     extern
   def easySetOpt(
     handle: Ptr[CurlHandle], option: CurlOption, params: CVarArgList,
   ): CurlErrCode =
     extern
   def curl_easy_perform(handle: Ptr[CurlHandle]): CurlErrCode =
     extern
   def curl_easy_cleanup(handle: Ptr[CurlHandle]): Unit =
     extern

   /*
   * NAME curl_easy_duphandle()
   *
   * DESCRIPTION
   *
   * Creates a new curl session handle with the same options set for the handle
   * passed in. Duplicating a handle could only be a matter of cloning data and
   * options, internal state info and things like persistent connections cannot
   * be transferred. It is useful in multi-threaded applications when you can run
   * curl_easy_duphandle() for each new thread to avoid a series of identical
   * curl_easy_setopt() invokes in every thread.
   */
   def curl_easy_duphandle(handle: Ptr[CurlHandle]): Ptr[CurlHandle] =
     extern

   /*
   * NAME curl_easy_reset()
   *
   * DESCRIPTION
   *
   * Re-initializes a curl handle to the default values. This puts back the
   * handle to the same state as it was in when it was created.
   *
   * It does keep: live connections, the Session ID cache, the DNS cache and the
   * cookies.
   */
   def curl_easy_reset(handle: Ptr[CurlHandle]): Unit =
     extern
   ```

   Use your IDE's diff view to compare the C declarations with the Scala bindings and spot discrepancies:

   ```diff
   - CURL_EXTERN CURL *curl_easy_init(void);
   - CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
   - CURL_EXTERN CURLcode curl_easy_perform(CURL *curl);
   - CURL_EXTERN void curl_easy_cleanup(CURL *curl);
   + def curl_easy_init(): Ptr[CurlHandle] =
   +   extern
   + def easySetOpt(
   +   handle: Ptr[CurlHandle], option: CurlOption, params: CVarArgList,
   + ): CurlErrCode =
   +   extern
   + def curl_easy_perform(handle: Ptr[CurlHandle]): CurlErrCode =
   +   extern
   + def curl_easy_cleanup(handle: Ptr[CurlHandle]): Unit =
   +   extern

   /*
   * NAME curl_easy_duphandle()
   *
   * DESCRIPTION
   *
   * Creates a new curl session handle with the same options set for the handle
   * passed in. Duplicating a handle could only be a matter of cloning data and
   * options, internal state info and things like persistent connections cannot
   * be transferred. It is useful in multi-threaded applications when you can run
   * curl_easy_duphandle() for each new thread to avoid a series of identical
   * curl_easy_setopt() invokes in every thread.
   */
   - CURL_EXTERN CURL *curl_easy_duphandle(CURL *curl);
   + def curl_easy_duphandle(handle: Ptr[CurlHandle]): Ptr[CurlHandle] =
   +   extern

   /*
   * NAME curl_easy_reset()
   *
   * DESCRIPTION
   *
   * Re-initializes a curl handle to the default values. This puts back the
   * handle to the same state as it was in when it was created.
   *
   * It does keep: live connections, the Session ID cache, the DNS cache and the
   * cookies.
   */
   - CURL_EXTERN void curl_easy_reset(CURL *curl);
   + def curl_easy_reset(handle: Ptr[CurlHandle]): Unit =
   +   extern
   ```

   When upstream headers change, maintainers can use `diff` or a similar tool to find the changes and update the corresponding bindings.

   AI agents can help track these changes. A consistent order also helps maintainers review updates efficiently and judge whether the bindings still match the C library.

2. Follow the order in the public documentation.

   Some C headers group symbols in ways that are hard to follow or include symbols that the bindings do not need.

   In these cases, list functions and symbols in the order in which they first appear in the project's public documentation.

   For example, I find the [BoringSSL documentation](https://commondatastorage.googleapis.com/chromium-boringssl-docs/aes.h.html) easier to navigate by header than the [OpenSSL documentation](https://docs.openssl.org/master/man3/). BoringSSL groups functions and symbols by header, which makes related declarations easier to find.

Choose the order that best fits the project's needs. Either way, developers can compare the bindings with the corresponding headers or documentation side by side.

To help reproduce builds across environments, I recommend keeping copies of upstream headers and plain-text documentation in the binding project's source tree (in-tree vendoring).

#### Release strategy

To manage compatibility, maintainers need to track two versions:

1. The release version of the bindings
2. The ABI version of the underlying C library

To work within Maven's `Major.Minor.Patch-X-Y` versioning conventions, I propose combining these two versions into a unique identifier for each release:

`<release-version>.<clib-abi-major>.<clib-abi-minor>`

##### Development releases

During active development, number releases sequentially and publish release notes for each one. The first number identifies the development release. The last two numbers identify the major and minor versions of the C library's ABI.

For example, the `1` in `1.3.1` marks the first unstable release, much like `0.1.0` in semantic versioning. The `3.1` identifies the OpenSSL ABI version.

- `org.scala-native::snbf-openssl::1.3.1` for the first development release targeting OpenSSL 3.1
- `org.scala-native::snbf-openssl::2.3.1` for the second development release targeting OpenSSL 3.1
- `org.scala-native::snbf-openssl::10.3.8` for the tenth development release targeting OpenSSL 3.8
- `org.scala-native::snbf-openssl::10.4.2` for the tenth development release targeting OpenSSL 4.2
- `org.scala-native::snbf-sqlite::101.3.55` for the 101st development release targeting SQLite 3.55

##### Stable releases

Once the bindings are stable and widely tested, maintainers can switch to Calendar Versioning (CalVer). The release year and month replace the sequential number. For example, `202703` means March 2027.

- `org.scala-native::snbf-openssl::202703.3.7` for OpenSSL 3.x
- `org.scala-native::snbf-openssl::202703.4.1` for OpenSSL 4.x
- `org.scala-native::snbf-sqlite::202703.3.55` for SQLite 3.55
- `org.scala-native::snbf-curl::202703.8.24` for curl 8.24

##### How to read a version number

| Package name   | Version      | Binding release                        | ABI/header version |
| -------------- | ------------ | -------------------------------------- | ------------------ |
| `snbf-openssl` | `2.3.4`      | Second sequential release (dev)        | OpenSSL 3.4        |
| `snbf-openssl` | `10.4.2`     | Tenth sequential release (dev)         | OpenSSL 4.2        |
| `snbf-openssl` | `202703.3.7` | March 2027 calendar release (stable)   | OpenSSL 3.7        |
| `snbf-openssl` | `202703.4.3` | March 2027 calendar release (stable)   | OpenSSL 4.3        |
| `snbf-sqlite`  | `100.3.55`   | One hundredth sequential release (dev) | SQLite 3.55        |

We propose a release train for stable bindings: releases follow a regular schedule, and each has a distinct CalVer number. This predictable schedule helps users plan dependency upgrades.

We expect foundational C libraries to maintain a stable ABI. A minor release generally preserves the existing ABI but can add functions. These well-known libraries also have strict schedules, so a `YYYYMM` release train is usually suitable for most cases. More concretely, we can only open a release window every quarter. Hence, for stable bindings, the combined version shows the release date and target ABI. This helps users select compatible dependencies.

However, this approach may not be ideal for newer C libraries that are under active development. Defining a comprehensive strategy for those libraries is outside the scope of this RFC.

##### Comparison with other versioning strategies

- Semantic versioning (`Major.Minor.Patch`) alone does not tell users which native ABI the bindings target.
- Package names can include the major API version, as in `openssl3-x.y.z` for OpenSSL 3.x and `openssl4-x.y.z` for OpenSSL 4.x. Here, `x.y.z` identifies the binding release. Neither name tells users the highest compatible ABI minor version or which optional features a distribution enables.

##### Handling breaking changes

One question still remains open How do we handle breaking changes after the first stable release?

To Be Determined ...

#### Compile-time ABI compatibility checks

We propose maintaining ABI compatibility only with the highest supported minor version of the C library.

Compile-time checks can flag mismatches between the bindings and the selected library version. For example, an annotation can record when a function first became available:

```scala
import snbf.toolkit.annotation.addedSince

@addedSince("4.1.0")
def exampleFunction(): Unit = {
  // Implementation here
}
```

A program that requires a function introduced in OpenSSL 4.1 cannot rely on OpenSSL 4.0 to provide it. If the selected library lacks a required function, developers need a clear diagnostic at compile time.

Each downstream project chooses the C library version that fits its requirements, environment, configuration, and compatibility constraints. The bindings do not make that choice.

#### Test harness

The proposed test matrix includes the oldest supported native release, current long-term support releases, and distribution packages from Debian, Fedora, and CentOS Stream. Builds from the upstream development branch can warn maintainers about upcoming changes without implying support for unreleased code.

For upstream development builds, use `HEAD`. For distribution builds, test stable packages and LTS releases from Debian 12, Debian 13, Debian Sid, Fedora, and CentOS Stream.

Run compatibility checks and smoke tests against each target version:

- Inspect exports with `nm` or a platform equivalent. Make sure that the library exports the expected symbols and includes every required function.
- Compile a C probe against the target headers. Compare `sizeof` results, alignment, field offsets, and macro values with their Scala Native equivalents.
- Compile and link a small Scala Native program to find incorrect link names or missing dependencies.
- Run both dynamically and statically linked versions of the program to test basic functionality.

#### Workflow

Before adding bindings for a foundational library, identify a downstream project that will use them directly. Libraries such as SQLite, zlib, OpenSSL, and libuv form the foundation of many software systems.

We recommend ensuring that a binding library has a real downstream user before adding it. This ensures that the bindings address actual needs and are tested in real-world scenarios. Without a downstream user, it is difficult to validate the usefulness and correctness of the bindings.

In my personal experience, there are already many curl bindings for Scala Native. But when I actually implemented the `scala-native-http` project, I found these bindings were either incomplete or not well-suited for real-world applications, so I had to add a lot of hand-crafted custom functions and adjustments to make them work properly.

Therefore, I want to emphasize the importance of having a real downstream user to guide the development of bindings.

### Implementation details

#### C parsing and macro expansion with EDG or ClangIR

I hope to try EDG or newer ClangIR tokens as the front end for the binding generator. EDG is a well-known, industrial-strength C parser that supports macro expansion. Reliable bindings depend on accurate parsing and macro expansion.

#### Omitting symbols and functions

Omitting unnecessary symbols or functions can keep the bindings smaller and simpler. Base that decision on the project's requirements and how downstream applications use the library.

#### Overriding and adding symbols and functions

Bindings can override native symbols or functions to customize their behavior or adapt them to the project's needs. They can also add symbols or functions to supplement the native library. For each override or addition, document why the project needs it and how it works.

## Resources and References

- [Scala Native SNAPSHOT documentation](https://scala-native.org/en/latest/)
- [gh:scala-native/scala-native-bindgen](https://github.com/scala-native/scala-native-bindgen): Scala Native Binding Generator <https://scala-native.github.io/scala-native-bindgen/>
- [gh:scala-native/improvement-proposals](https://github.com/scala-native/improvement-proposals): Scala Native Improvement Proposals
- [gh:indoorvivants/sn-bindgen](https://github.com/indoorvivants/sn-bindgen): Scala 3 native binding generator + libclang facade <https://sn-bindgen.indoorvivants.com>
- [gh:indoorvivants/sn-bindgen-examples](https://github.com/indoorvivants/sn-bindgen-examples): Examples of using Scala 3 Native to interop with various C libraries using sn-bindgen
- [gh:edgcpp/compiler](https://github.com/edgcpp/compiler): The Open EDG C & C++ Compiler Project <https://edgcpp.org>
- [ClangIR - Clang](https://clang.llvm.org/docs/CIR/index.html)
- [gh:sqlite/sqlite](https://github.com/sqlite/sqlite): Official Git mirror of the SQLite source tree
- [gh:curl/curl](https://github.com/curl/curl): A command line tool and library for transferring data with URL syntax. libcurl offers a myriad of powerful features <https://curl.se/>
- [gh:openssl/openssl](https://github.com/openssl/openssl): General purpose TLS and crypto library <https://openssl-library.org/>
