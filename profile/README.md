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
| [go-sphere.github.io](https://github.com/go-sphere/go-sphere.github.io) | [![Build and deploy](https://github.com/go-sphere/go-sphere.github.io/actions/workflows/hugo.yaml/badge.svg?branch=master)](https://github.com/go-sphere/go-sphere.github.io/actions/workflows/hugo.yaml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/go-sphere.github.io?sort=semver)](https://github.com/go-sphere/go-sphere.github.io/tags) |
| [httpx](https://github.com/go-sphere/httpx) | [![CI](https://github.com/go-sphere/httpx/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/httpx/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/httpx?sort=semver)](https://github.com/go-sphere/httpx/tags) |
| [jsoncompressor](https://github.com/go-sphere/jsoncompressor) | [![CI](https://github.com/go-sphere/jsoncompressor/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/jsoncompressor/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/jsoncompressor?sort=semver)](https://github.com/go-sphere/jsoncompressor/tags) |
| [options](https://github.com/go-sphere/options) | [![CI](https://github.com/go-sphere/options/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/options/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/options?sort=semver)](https://github.com/go-sphere/options/tags) |
| [protoc-gen-route](https://github.com/go-sphere/protoc-gen-route) | [![CI](https://github.com/go-sphere/protoc-gen-route/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-route/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-route?sort=semver)](https://github.com/go-sphere/protoc-gen-route/tags) |
| [protoc-gen-sphere](https://github.com/go-sphere/protoc-gen-sphere) | [![CI](https://github.com/go-sphere/protoc-gen-sphere/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere/tags) |
| [protoc-gen-sphere-binding](https://github.com/go-sphere/protoc-gen-sphere-binding) | [![CI](https://github.com/go-sphere/protoc-gen-sphere-binding/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere-binding/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere-binding?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere-binding/tags) |
| [protoc-gen-sphere-errors](https://github.com/go-sphere/protoc-gen-sphere-errors) | [![CI](https://github.com/go-sphere/protoc-gen-sphere-errors/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/protoc-gen-sphere-errors/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/protoc-gen-sphere-errors?sort=semver)](https://github.com/go-sphere/protoc-gen-sphere-errors/tags) |
| [sphere](https://github.com/go-sphere/sphere) | [![CI](https://github.com/go-sphere/sphere/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere?sort=semver)](https://github.com/go-sphere/sphere/tags) |
| [sphere-bun-layout](https://github.com/go-sphere/sphere-bun-layout) | [![CI](https://github.com/go-sphere/sphere-bun-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-bun-layout/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-bun-layout?sort=semver)](https://github.com/go-sphere/sphere-bun-layout/tags) |
| [sphere-cli](https://github.com/go-sphere/sphere-cli) | [![CI](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-cli?sort=semver)](https://github.com/go-sphere/sphere-cli/tags) |
| [sphere-layout](https://github.com/go-sphere/sphere-layout) | [![CI](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-layout?sort=semver)](https://github.com/go-sphere/sphere-layout/tags) |
| [sphere-simple-layout](https://github.com/go-sphere/sphere-simple-layout) | [![CI](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-simple-layout?sort=semver)](https://github.com/go-sphere/sphere-simple-layout/tags) |
| [sphere-telegram-layout](https://github.com/go-sphere/sphere-telegram-layout) | [![CI](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-telegram-layout?sort=semver)](https://github.com/go-sphere/sphere-telegram-layout/tags) |
| [telegram-bot](https://github.com/go-sphere/telegram-bot) | [![CI](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/telegram-bot?sort=semver)](https://github.com/go-sphere/telegram-bot/tags) |
| [wecom-aibot-go-sdk](https://github.com/go-sphere/wecom-aibot-go-sdk) | [![CI](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/wecom-aibot-go-sdk?sort=semver)](https://github.com/go-sphere/wecom-aibot-go-sdk/tags) |
| [weixin-api](https://github.com/go-sphere/weixin-api) | [![CI](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/weixin-api?sort=semver)](https://github.com/go-sphere/weixin-api/tags) |

</details>

## core
- [sphere](https://github.com/go-sphere/sphere) - Core library: task lifecycle, HTTP server conventions, and pluggable cache / MQ / storage / search backends.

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
- [protoc-gen-route](https://github.com/go-sphere/protoc-gen-route) - A protoc plugin that generates routing code from `.proto` files.
- [protoc-gen-sphere](https://github.com/go-sphere/protoc-gen-sphere) - A protoc plugin that generates HTTP server code from `.proto` files.
- [protoc-gen-sphere-binding](https://github.com/go-sphere/protoc-gen-sphere-binding) - A protoc plugin that generates Go struct tags for Sphere binding from `.proto` files.
- [protoc-gen-sphere-errors](https://github.com/go-sphere/protoc-gen-sphere-errors) - A protoc plugin that generates error handling code from `.proto` files.
