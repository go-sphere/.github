# Sphere

[![](./social_preview.png)](https://github.com/go-sphere/sphere)

**Protobuf-first Go service framework for definition-driven development**

Start modular monolithic, scale to microservices. Define once in Protobuf, generate Go handlers, HTTP routing, client SDKs, OpenAPI docs, and TypeScript bindings from a single source of truth. Complete code generation toolchain with structured error handling and developer-friendly CLI tools.

## Quick start

```shell
go install github.com/go-sphere/sphere-cli@latest
sphere-cli create
```

The wizard asks for a template, a project name, and a module path. Read the [documentation](https://go-sphere.github.io/) next.

## Core

- [sphere](https://github.com/go-sphere/sphere) - Service runtime: task lifecycle, HTTP handlers and middleware, auth, cache, storage, and logging.
- [httpx](https://github.com/go-sphere/httpx) - One HTTP interface for `net/http` (`stdx`, the default), Gin, Echo, Fiber, and Hertz.
- [x](https://github.com/go-sphere/x) - Larger modules whose API may still change: job scheduling, message queues, search, captcha, and a caching reverse proxy.

## Project templates

- [sphere-cli](https://github.com/go-sphere/sphere-cli) - Creates a project from one of the templates below.
- [sphere-layout](https://github.com/go-sphere/sphere-layout) - Default template, with Ent and a dashboard API.
- [sphere-simple-layout](https://github.com/go-sphere/sphere-simple-layout) - Smallest template, for lightweight services.
- [sphere-orm-layout](https://github.com/go-sphere/sphere-orm-layout) - Template with [protent](https://github.com/go-sphere/protent) instead of Ent.
- [sphere-telegram-layout](https://github.com/go-sphere/sphere-telegram-layout) - Ent template with a Telegram bot.

## Protobuf

Options you import in `.proto` files, published to the Buf Schema Registry:

- [binding](https://github.com/go-sphere/binding) ([buf.build](https://buf.build/go-sphere/binding)) - Where each request field comes from: path, query, header, form, or body.
- [errors](https://github.com/go-sphere/errors) ([buf.build](https://buf.build/go-sphere/errors)) - HTTP status and message of enum-based errors.
- [options](https://github.com/go-sphere/options) ([buf.build](https://buf.build/go-sphere/options)) - Extra metadata on RPC methods.

Plugins that generate Go code:

- [protoc-gen-sphere](https://github.com/go-sphere/protoc-gen-sphere) - HTTP handlers and routes from `google.api.http` annotations.
- [protoc-gen-sphere-binding](https://github.com/go-sphere/protoc-gen-sphere-binding) - Binding tags on the generated Go structs.
- [protoc-gen-sphere-errors](https://github.com/go-sphere/protoc-gen-sphere-errors) - Go errors from proto enums.
- [protoc-gen-route](https://github.com/go-sphere/protoc-gen-route) - Routes for other transports, such as bot commands.

## Libraries and SDKs

These work without Sphere:

- [confstore](https://github.com/go-sphere/confstore) - Typed configuration loading from files, HTTP, and other providers.
- [jsoncompressor](https://github.com/go-sphere/jsoncompressor) - Encodes structs as JSON arrays of values, without the field names.
- [entc-extensions](https://github.com/go-sphere/entc-extensions) - Ent code generators: `entproto`, `entconv`, and `entcrud`.
- [telegram-bot](https://github.com/go-sphere/telegram-bot) - Helpers for Telegram bots and Mini App authentication.
- [wecom-aibot-go-sdk](https://github.com/go-sphere/wecom-aibot-go-sdk) - WeCom (Enterprise WeChat) AI bot SDK over WebSocket.
- [weixin-api](https://github.com/go-sphere/weixin-api) - Typed client for the WeChat server APIs.

## Docs and agent skills

- [go-sphere.github.io](https://github.com/go-sphere/go-sphere.github.io) - Source of the [documentation site](https://go-sphere.github.io/).
- [skills](https://github.com/go-sphere/skills) - Agent skills for building and maintaining Sphere projects and Go code.
- [expo-skills](https://github.com/go-sphere/expo-skills) - Agent skills for building and releasing Expo apps.
- [image-skills](https://github.com/go-sphere/image-skills) - Agent skills that make image assets for games, apps, and websites.

## CI status

<details>
<summary><strong>All repositories</strong></summary>

| Repository | Status | Latest tag |
| --- | --- | --- |
| [binding](https://github.com/go-sphere/binding) | [![CI](https://github.com/go-sphere/binding/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/binding/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/binding?sort=semver)](https://github.com/go-sphere/binding/tags) |
| [confstore](https://github.com/go-sphere/confstore) | [![CI](https://github.com/go-sphere/confstore/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/confstore/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/confstore?sort=semver)](https://github.com/go-sphere/confstore/tags) |
| [entc-extensions](https://github.com/go-sphere/entc-extensions) | [![CI](https://github.com/go-sphere/entc-extensions/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/entc-extensions/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/entc-extensions?sort=semver)](https://github.com/go-sphere/entc-extensions/tags) |
| [errors](https://github.com/go-sphere/errors) | [![CI](https://github.com/go-sphere/errors/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/errors/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/errors?sort=semver)](https://github.com/go-sphere/errors/tags) |
| [expo-skills](https://github.com/go-sphere/expo-skills) | [![CI](https://github.com/go-sphere/expo-skills/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/go-sphere/expo-skills/actions/workflows/ci.yml) | — |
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
| [sphere-orm-layout](https://github.com/go-sphere/sphere-orm-layout) | [![CI](https://github.com/go-sphere/sphere-orm-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-orm-layout/actions/workflows/build.yml) | — |
| [sphere-cli](https://github.com/go-sphere/sphere-cli) | [![CI](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-cli/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/sphere-cli?sort=semver)](https://github.com/go-sphere/sphere-cli/tags) |
| [sphere-layout](https://github.com/go-sphere/sphere-layout) | [![CI](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-layout/actions/workflows/build.yml) | — |
| [sphere-simple-layout](https://github.com/go-sphere/sphere-simple-layout) | [![CI](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-simple-layout/actions/workflows/build.yml) | — |
| [sphere-telegram-layout](https://github.com/go-sphere/sphere-telegram-layout) | [![CI](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/sphere-telegram-layout/actions/workflows/build.yml) | — |
| [telegram-bot](https://github.com/go-sphere/telegram-bot) | [![CI](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/telegram-bot/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/telegram-bot?sort=semver)](https://github.com/go-sphere/telegram-bot/tags) |
| [wecom-aibot-go-sdk](https://github.com/go-sphere/wecom-aibot-go-sdk) | [![CI](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/wecom-aibot-go-sdk/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/wecom-aibot-go-sdk?sort=semver)](https://github.com/go-sphere/wecom-aibot-go-sdk/tags) |
| [weixin-api](https://github.com/go-sphere/weixin-api) | [![CI](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/weixin-api/actions/workflows/build.yml) | [![Tag](https://img.shields.io/github/v/tag/go-sphere/weixin-api?sort=semver)](https://github.com/go-sphere/weixin-api/tags) |
| [x](https://github.com/go-sphere/x) | [![CI](https://github.com/go-sphere/x/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/go-sphere/x/actions/workflows/build.yml) | — |

</details>
