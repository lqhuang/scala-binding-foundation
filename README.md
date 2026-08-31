# Scala (Native) Binding Foundation

A project to provide a foundation for Scala (Native) bindings. The goal is to introduce foundation level bindings into the Scala (Native) ecosystem, which can be used to build higher-level bindings for various libraries and frameworks.

Still in proposal and early development stage, the project aims to

1. Introduce matured and well-tested bindings for those foundation level libraries (e.g., sqlite3, zlib, openssl, libuv, etc.) that are widely used in the history.
2. Provide a set of tools and conventions to make it easier to create and maintain bindings for native libraries in Scala Native.
   - strategy for versioning and releasing
3. Find best practices and patterns for creating and **maintaining** bindings for native libraries in Scala Native.

Non goals:

- Including bindings for every library out there

Not current goals but could be considered in the future:

- Bindings for Scala JVM platform
