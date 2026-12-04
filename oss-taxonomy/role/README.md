
# Role

This facet describes the **function or responsibility** the software has in a system or workflow.

## Terms

- `application`: Standalone end-user applications for desktop, mobile, or web that serve a complete user-facing purpose
- `build-tool`: Build systems, task runners, and tools for compiling and bundling applications
- `cli-tool`: A command-line interface tool for direct interaction
- `compiler`: Language compilers, transpilers, and code transformation tools
- `cryptographic-abstraction`: An application-facing API that manages cryptographic choices or state for the caller, such as generating nonces, combining encryption with authentication, or rotating keys. Look for the cryptographic operation the caller can leave to the API beyond handling buffers, types or errors.
- `cryptographic-implementation`: Code that performs the steps of a named cryptographic algorithm. Apply the role to the component and algorithm together. A component can implement an algorithm using arithmetic or lower-level primitives supplied by another library. If a distribution includes another project's implementation, retain its source identity when counting implementations.
- `cryptographic-provider`: A component that implements a host's cryptographic provider interface. The host can load providers that implement algorithms, delegate operations to a library or device, or expose no algorithms.
- `database-system`: Complete database management systems for storing, querying, and managing data
- `editor`: Text editors and integrated development environments for writing and editing code
- `framework`: A structured foundation to build applications on
- `language-binding`: A wrapper that lets programs call a specific library written in another programming language.
- `library`: Reusable code modules, packages, and utilities that provide specific functionality
- `operating-system`: A project that supplies an operating system or its kernel, including real-time operating systems and unikernels
- `orchestrator`: Container orchestration and service management platforms for distributed systems
- `package-manager`: Tools for managing software dependencies, packages, and library installations
- `plugin`: Extensions and add-ons that enhance or modify existing software functionality
- `protocol-implementation`: Software that implements the rules for exchanging messages with a peer, including processing protocol messages and responding to them as the protocol requires.
- `reference-data`: Packages or projects primarily distributing curated reference datasets such as time-zone rules, trust stores, or compatibility tables, sometimes with small access APIs.
- `sdk`: A collection of tools and libraries for working with a platform
- `server`: HTTP servers, web servers, and service daemons that handle network requests
- `service`: Self-contained running applications, daemons, and API services that operate independently
- `testing-framework`: Frameworks and tools for writing, running, and managing automated tests
- `type-definitions`: Packages or projects whose primary purpose is to supply API type declarations or typing stubs for other software, rather than its runtime implementation or a type checker.

Each YAML file in this folder defines one role. Include a clear definition and common examples.
