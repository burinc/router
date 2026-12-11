# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.3] - 2026-11-09

### Fixed

- `reitit.Trie` is declared under `:jolt/provides`, so jolt loads the adapter on first use. Before, a project that hadn't required `reitit.trie-jolt` died with "Unknown class Trie" on the first router.

### Changed

- The README drops the `JOLT_FEATURES` step and trims the deps example to the one coordinate, since reitit-core and meta-merge are transitive.

## [0.0.2] - 2026-09-06

### Changed

- Maintenance release with no change to the library.

## [0.0.1] - 2026-06-22

First tagged release. Reference as a jolt git dependency via deps.edn with :git/url and this commit's SHA.
