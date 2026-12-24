# Sphere

[![](./social_preview.png)](https://github.com/go-sphere/sphere)

**Protobuf-first Go service framework for definition-driven development**

Start modular monolithic, scale to microservices. Define once in Protobuf, generate Go handlers, HTTP routing, client SDKs, OpenAPI docs, and TypeScript bindings from a single source of truth. Complete code generation toolchain with structured error handling and developer-friendly CLI tools.

<details>
<summary><strong>CI status</strong></summary>

| Repository | Status | Latest tag |
| --- | --- | --- |
| [binding](https://github.com/go-sphere/binding) | [![CI](https://github.com/go-sphere/binding/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/binding/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/binding?sort=semver)](https://github.com/go-sphere/binding/tags) |
| [confstore](https://github.com/go-sphere/confstore) | [![CI](https://github.com/go-sphere/confstore/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/confstore/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/confstore?sort=semver)](https://github.com/go-sphere/confstore/tags) |
| [entc-extensions](https://github.com/go-sphere/entc-extensions) | [![CI](https://github.com/go-sphere/entc-extensions/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/entc-extensions/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/entc-extensions?sort=semver)](https://github.com/go-sphere/entc-extensions/tags) |
| [errors](https://github.com/go-sphere/errors) | [![CI](https://github.com/go-sphere/errors/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/errors/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/errors?sort=semver)](https://github.com/go-sphere/errors/tags) |
| [go-sphere.github.io](https://github.com/go-sphere/go-sphere.github.io) | [![Build and deploy](https://github.com/go-sphere/go-sphere.github.io/actions/workflows/hugo.yaml/badge.svg?branch=master)](https://github.com/go-sphere/go-sphere.github.io/actions/workflows/hugo.yaml) | — |
| [httpx](https://github.com/go-sphere/httpx) | [![CI](https://github.com/go-sphere/httpx/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/httpx/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/httpx?sort=semver)](https://github.com/go-sphere/httpx/tags) |
| [jsoncompressor](https://github.com/go-sphere/jsoncompressor) | [![CI](https://github.com/go-sphere/jsoncompressor/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/jsoncompressor/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/jsoncompressor?sort=semver)](https://github.com/go-sphere/jsoncompressor/tags) |
| [options](https://github.com/go-sphere/options) | [![CI](https://github.com/go-sphere/options/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/options/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/options?sort=semver)](https://github.com/go-sphere/options/tags) |
| [protoc-gen-route](https://github.com/go-sphere/protoc-gen-route) | [![CI](https://github.com/go-sphere/protoc-gen-route/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-route/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-route?sort=semver)](https://github.com/go-sphere/protoc-gen-route/tags) |
| [protoc-gen-sphere](https://github.com/go-sphere/protoc-gen-sphere) | [![CI](https://github.com/go-sphere/protoc-gen-sphere/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere/tags) |
| [protoc-gen-sphere-binding](https://github.com/go-sphere/protoc-gen-sphere-binding) | [![CI](https://github.com/go-sphere/protoc-gen-sphere-binding/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere-binding/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere-binding?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere-binding/tags) |
| [protoc-gen-sphere-errors](https://github.com/go-sphere/protoc-gen-sphere-errors) | [![CI](https://github.com/go-sphere/protoc-gen-sphere-errors/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere-errors/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere-errors?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere-errors/tags) |
| [skills](https://github.com/go-sphere/skills) | [![CI](https://github.com/go-sphere/skills/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/go-sphere/skills/actions/workflows/test.yml) | — |
| [sphere](https://github.com/go-sphere/sphere) | [![CI](https://github.com/go-sphere/sphere/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere?sort=semver)](https://github.com/go-sphere/sphere/tags) |
| [sphere-bun-layout](https://github.com/go-sphere/sphere-bun-layout) | [![CI](https://github.com/go-sphere/sphere-bun-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-bun-layout/actions/workflows/build.yml) | — |
| [sphere-cli](https://github.com/go-sphere/sphere-cli) | [![CI](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-cli?sort=semver)](https://github.com/go-sphere/sphere-cli/tags) |
| [sphere-layout](https://github.com/go-sphere/sphere-layout) | [![CI](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml) | — |
| [sphere-simple-layout](https://github.com/go-sphere/sphere-simple-layout) | [![CI](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml) | — |
| [sphere-telegram-layout](https://github.com/go-sphere/sphere-telegram-layout) | [![CI](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml) | — |
| [telegram-bot](https://github.com/go-sphere/telegram-bot) | [![CI](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/telegram-bot?sort=semver)](https://github.com/go-sphere/telegram-bot/tags) |
| [wecom-aibot-go-sdk](https://github.com/go-sphere/wecom-aibot-go-sdk) | [![CI](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/wecom-aibot-go-sdk?sort=semver)](https://github.com/go-sphere/wecom-aibot-go-sdk/tags) |
| [weixin-api](https://github.com/go-sphere/weixin-api) | [![CI](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml) | — |
| [workspace](https://github.com/go-sphere/workspace) | [![layout-drift](https://github.com/go-sphere/workspace/actions/workflows/layout-drift.yml/badge.svg?branch=master)](https://github.com/go-sphere/workspace/actions/workflows/layout-drift.yml) | — |

</details>

## core
- [sphere](https://github.com/go-sphere/sphere) - Core library: task lifecycle, HTTP server conventions, and pluggable cache / MQ / storage / search backends.
- [httpx](https://github.com/go-sphere/httpx) - Unified HTTP abstraction (`stdx` net/http engine plus `ginx`, `echox`, `fiberx`, and `hertzx` adapters).

## libraries
- [confstore](https://github.com/go-sphere/confstore) - Lightweight typed configuration loader combining pluggable providers and codecs.
- [jsoncompressor](https://github.com/go-sphere/jsoncompressor) - Compresses JSON structs into value arrays while preserving field order for round-trip decoding.

## layout
- [`sphere-layout`](https://github.com/go-sphere/sphere-layout) : Default sphere project layout template with `ent` as ORM.
- [`sphere-simple-layout`](https://github.com/go-sphere/sphere-simple-layout) : A simplified version of the Sphere project layout template.
- [`sphere-bun-layout`](https://github.com/go-sphere/sphere-bun-layout) : A layout template with `bun` as ORM.
- [`sphere-telegram-layout`](https://github.com/go-sphere/sphere-telegram-layout) : The default Ent layout with a Telegram Bot lifecycle example.

## protobuf
- [errors](https://buf.build/go-sphere/errors)
- [options](https://buf.build/go-sphere/options)
- [binding](https://buf.build/go-sphere/binding)

## toolchains
- [sphere-cli](https://github.com/go-sphere/sphere-cli) - A command-line tool designed to streamline the development of Sphere projects.
- [entc-extensions](https://github.com/go-sphere/entc-extensions) - Ent codegen extensions (`entproto`, `entconv`, `entcrud`).
- [protoc-gen-route](https://github.com/go-sphere/protoc-gen-route) - A protoc plugin that generates routing code from `.proto` files.
- [protoc-gen-sphere](https://github.com/go-sphere/protoc-gen-sphere) - A protoc plugin that generates HTTP server code from `.proto` files.
- [protoc-gen-sphere-binding](https://github.com/go-sphere/protoc-gen-sphere-binding) - A protoc plugin that generates Go struct tags for Sphere binding from `.proto` files.
- [protoc-gen-sphere-errors](https://github.com/go-sphere/protoc-gen-sphere-errors) - A protoc plugin that generates error handling code from `.proto` files.

## platform sdks
- [telegram-bot](https://github.com/go-sphere/telegram-bot) - Go helpers for building Telegram bots and authenticating Telegram Mini Apps.
- [wecom-aibot-go-sdk](https://github.com/go-sphere/wecom-aibot-go-sdk) - WeCom (Enterprise WeChat) intelligent bot Go SDK over WebSocket.
- [weixin-api](https://github.com/go-sphere/weixin-api) - Typed Go client suite for WeChat server APIs (Mini Program and Official Account).

## docs & tooling
- [go-sphere.github.io](https://github.com/go-sphere/go-sphere.github.io) - Official Sphere documentation site ([go-sphere.github.io](https://go-sphere.github.io/)).
- [skills](https://github.com/go-sphere/skills) - Agent skills for designing, building, and maintaining Sphere projects and Go codebases.
- [workspace](https://github.com/go-sphere/workspace) - Organization workspace tooling, root Makefile, agent guide, and cross-layout drift checks.
