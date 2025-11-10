[![Rust](https://github.com/balliegojr/simple-dns/actions/workflows/rust.yml/badge.svg)](https://github.com/balliegojr/simple-dns/actions/workflows/rust.yml)
[![dependency status](https://deps.rs/repo/github/balliegojr/simple-dns/status.svg)](https://deps.rs/repo/github/balliegojr/simple-dns)

Pure Rust implementation to work with DNS packets 

This repository provide two crates [simple-dns](simple-dns/README.md) and [simple-mdns](simple-mdns/README.md)

# Simple-dns
Provides DNS packet parsing and building

# Simple-mdns
Provides MDNS and Service Discovery utilities

# Building

```shell
# Clone this repository
$ git clone {this-repository}

# Then initialize & update the submodule `bind9`
$ git submodule init && git submodule update
```

# Running tests (`bind9-tests`)

Some compiled objects & includes are provided on `include/` and `lib/` directories, though it might cause issues for other platform since
I compiled those on my machine -- for reproducible builds then the `bind9` needs to be re-built for your architecture

Running the Cargo test can be done via

```shell
# Library path so that the executable can find the `libdns` & `libisc`
$ LD_LIBRARY_PATH=${PWD}/bind9-tests/lib cargo test
```
