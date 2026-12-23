# Rustalk

**Modular P2P Communication Platform**

> [!WARNING]
> This project is in an early experimental stage. Features and APIs may change without notice. Use with caution.

Rustalk is a peer-to-peer terminal chat application built with Rust, featuring end-to-end encryption and a modular architecture.

## Components

- **reach**: Core P2P networking library.
- **rus**: CLI operations and user management.
- **rustalk**: Main application and installer.

## Features

- End-to-end encryption
- Peer-to-peer communication
- Cross-platform support
- Terminal user interface powered by Ratatui
- Identity and key management
- Automatic peer discovery
- Modular architecture

## Installation

### Cargo

```bash
cargo install rustalk
````

## **Quick Start**

```
rustalk setup
rustalk chat
rustalk connect <ip:port>
```

## **Commands**

```
rustalk setup              # Configure identity
rustalk chat               # Start a chat session
rustalk connect <ip:port>  # Connect to a peer
rustalk info               # Display user information
```

## **Development**

```
git clone https://github.com/muhammad-fiaz/rustalk.git
cd rustalk
cargo build --release --workspace
```

## **Project Structure**

- `packages/reach/` - Core networking library
- `packages/rus/` - CLI operations
- `rustalk/` - Main application

## **Configuration**

User configuration is stored in `~/.rustalk/`.

## **License**

Licensed under the Apache License 2.0. See LICENSE for details.

## **Contributing**

See [CONTRIBUTING.md](https://CONTRIBUTING.md?utm_source=chatgpt.com) for contribution guidelines.

