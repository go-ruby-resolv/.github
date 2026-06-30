<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-resolv/brand/main/social/go-ruby-resolv.png" alt="go-ruby-resolv" width="640"></p>

<h1 align="center">go-ruby-resolv</h1>
<p align="center"><strong>Ruby's Resolv DNS primitives in pure Go — wire format, names, records, addresses, hosts; MRI byte-exact, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-resolv.github.io">Website</a> ·
  📚 <a href="https://go-ruby-resolv.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-resolv.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-resolv/resolv/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-resolv is a pure-Go (no cgo) reimplementation of the **deterministic, pure-compute core** of Ruby's **`Resolv`** library — the DNS wire format, domain names, resource records, address parsing, and `/etc/hosts` parsing of MRI, **without any Ruby runtime**. It encodes and decodes DNS messages byte-for-byte like `Resolv::DNS::Message#encode` / `.decode`, parses and renders `Resolv::IPv4` / `IPv6` addresses (with MRI's exact `::` compression), builds `Resolv::DNS::Name`s with length-prefixed labels and `0xC0` compression pointers, and reproduces `Resolv::Hosts`'s name↔address tables. The deterministic primitives live here as pure Go; the actual *resolution* (querying a server, file I/O) is the host's job. It was **extracted from rbgo's internals into a reusable standalone library**, bound by `rbgo` as a native module — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**resolv**](https://github.com/go-ruby-resolv/resolv) | the library: Ruby's Resolv in pure Go |
| [**docs**](https://github.com/go-ruby-resolv/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-resolv.github.io/docs/) |
| [**go-ruby-resolv.github.io**](https://github.com/go-ruby-resolv/go-ruby-resolv.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-resolv/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library lifted from
  rbgo's internals; `rbgo` binds it as a native module, the same pattern as the
  sibling go-ruby-* modules.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** Messages, names, addresses and hosts tables built here and compared byte-for-byte (base64-framed) against the system `ruby`; 100% coverage, gofmt + go vet clean, green across all six 64-bit Go arches and three OSes.

Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
