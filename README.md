# MetaEngine Protobuf Angular

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/protobuf-angular) · [npm](https://www.npmjs.com/package/@metaengine/protobuf-angular) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.Angular)

## Pinned MetaEngine CLI

For `protobuf/angular` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

[![npm version](https://img.shields.io/npm/v/@metaengine/protobuf-angular.svg)](https://www.npmjs.com/package/@metaengine/protobuf-angular)
[![npm downloads](https://img.shields.io/npm/dm/@metaengine/protobuf-angular.svg)](https://www.npmjs.com/package/@metaengine/protobuf-angular)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Generate Angular gRPC-Web services and models from Protobuf definitions.**

gRPC/Connect transport with native Angular dependency injection, HTTP interceptors, and gRPC-native error handling — generated straight from your `.proto` sources.

---

## Quick Links

- **NPM Package**: [@metaengine/protobuf-angular](https://www.npmjs.com/package/@metaengine/protobuf-angular)
- **NuGet Package**: [MetaEngine.TypeScript.Protobuf.Angular](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.Angular)
- **Website**: [metaengine.eu/packages/protobuf-angular](https://www.metaengine.eu/packages/protobuf-angular)

---

## Features

- ✅ **Angular 14+** — `@Injectable` services with RxJS observables
- ✅ **gRPC/Connect transport** — services, messages, and enums generated straight from `.proto`
- ✅ **Dependency Injection** — configurable `providedIn` scope + base-URL injection token
- ✅ **Modern inject()** — opt into functional injection (Angular 14+)
- ✅ **gRPC-native error handling** — a status-code taxonomy (`NOT_FOUND`, `UNAVAILABLE`, …) instead of HTTP-status guessing
- ✅ **HTTP interceptors** — Bearer/Basic auth delivered the idiomatic Angular way via `provideApiInterceptors()`
- ✅ **TypeScript** — fully typed clients and models
- ✅ **Tree-shakeable** — separate file per model and per service

---

## Installation

```bash
npm install --save-dev @metaengine/protobuf-angular
```

Or use directly with npx:

```bash
npx @metaengine/protobuf-angular <input> <output>
```

---

## Requirements

- Node.js 18.0 or later
- .NET 8.0 or later runtime ([Download](https://dotnet.microsoft.com/download))
- Angular 14.0 or later (for the generated code)

---

## Quick Start

### Recommended setup

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --inject-function \
  --error-handling \
  --documentation
```

### Production setup

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --bearer-auth API_TOKEN \
  --provided-in root \
  --error-handling
```

### With npm scripts

Add to your `package.json`:

```json
{
  "scripts": {
    "generate:api": "metaengine-protobuf-angular service.proto ./src/app/api --inject-function --error-handling"
  }
}
```

Then run:
```bash
npm run generate:api
```

### More examples

```bash
# Custom DI scope + functional injection
npx @metaengine/protobuf-angular service.proto ./src/app/api --provided-in root --inject-function

# Basic auth + a per-call gRPC timeout
npx @metaengine/protobuf-angular service.proto ./src/app/api --basic-auth API_USER:API_PASS --timeout 30

# Declare runtime header slots
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --custom-header X-Tenant-ID \
  --custom-header X-App-Id

# Map well-known timestamp/duration types to strings
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --type-mapping google.protobuf.Timestamp=string \
  --type-mapping google.protobuf.Duration=string
```

---

## CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `--provided-in <value>` | Angular injection scope (root, any, platform) | - |
| `--base-url-token <name>` | Injection token name for base URL | `BASE_URL` |
| `--service-suffix <suffix>` | Service naming suffix | `Service` |
| `--options-threshold <n>` | Parameter count for options object | `4` |
| `--documentation` | Generate JSDoc comments | `false` |
| `--inject-function` | Use `inject()` instead of constructor injection | `false` |
| `--error-handling` | gRPC-native error handling keyed on gRPC status codes | `false` |
| `--bearer-auth <env-var-name>` | Bearer token via a DI injection token; generates an Angular auth interceptor | - |
| `--basic-auth <userEnv:passEnv>` | Basic auth from two env vars; generates an Angular auth interceptor | - |
| `--timeout <seconds>` | gRPC-Connect protocol timeout (`grpc-timeout` header) on every call | - |
| `--custom-header <header-name>` | Declare a static header slot for runtime population. Repeatable. | - |
| `--date-transformation` | Convert `google.protobuf.Timestamp` response fields to `Date` objects | `false` |
| `--types-barrel` | Emit an `index.ts` barrel per folder plus a root `index.ts` | `false` |
| `--clean` | Clean output directory (remove files not in generation) | `false` |
| `--verbose` | Enable verbose logging | `false` |
| `--type-mapping <name=target>` | Override the TS type for a protobuf type. Repeatable. See [Type mapping overrides](#type-mapping-overrides) | - |
| `--help, -h` | Show help message | - |

---

## Generated Code Structure

```
output/
  ├── models/                       # One file per message/enum
  │   ├── entity.ts                 # export interface Entity { ... }
  │   ├── create-entity-request.ts
  │   └── ...
  ├── services/                     # One file per proto service
  │   ├── entity.service.ts         # All EntityService RPCs (@Injectable)
  │   ├── base-api.service.ts       # Shared base service (default headers, request helpers)
  │   └── ...
  └── injection-token.ts            # Base URL injection token
```

- With `--error-handling`, two extra models are emitted: `models/grpc-status-code.ts` and `models/grpc-error.ts`.
- With `--bearer-auth` / `--basic-auth`, `services/api-interceptors.ts` is emitted (the interceptor pipeline + `provideApiInterceptors()` factory).

---

## Angular features

### Dependency injection

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api --provided-in root --base-url-token MY_API_URL
```

`--provided-in root` makes the generated services tree-shakeable singletons. `--base-url-token` names the injection token your services read for the base URL. `--inject-function` switches generated services from constructor injection to Angular's `inject()`.

### Bearer authentication

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api --bearer-auth API_TOKEN
```

Generates `services/api-interceptors.ts` containing a `bearerAuthInterceptor` and a matching `InjectionToken`. Register the interceptor pipeline and provide the token at bootstrap:

```typescript
bootstrapApplication(AppComponent, {
  providers: [
    provideApiInterceptors(),
    { provide: API_TOKEN, useFactory: () => authService.getAccessToken() },
  ],
});
```

The interceptor attaches `Authorization: Bearer <token>` to every outgoing request, reading the token from DI at request time — ideal for tokens refreshed at runtime.

### Basic authentication

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api --basic-auth API_USER:API_PASS
```

Generates a `basicAuthInterceptor` that reads the username and password and sends `Authorization: Basic <base64(user:password)>`.

### Timeout

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api --timeout 30
```

Emits a `grpc-timeout` header (Connect protocol-level timeout) on every request — the gRPC-native equivalent of an HTTP request timeout. gRPC-Web defers timeout enforcement to the Connect protocol rather than an HTTP interceptor.

### Custom headers

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --custom-header X-Tenant-ID \
  --custom-header X-App-Id
```

Declares empty header slots on the base service for you to populate at runtime. Repeatable. Unlike the Fetch package, no env var is read — Angular has no `process.env` in the browser, so header values are set at runtime (e.g. via an interceptor or by assigning `defaultHeaders`).

### gRPC-native error handling

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api --error-handling
```

Emits a `GrpcError` type and a `GrpcStatusCode` taxonomy. Errors are classified by gRPC status code rather than HTTP status: `NOT_FOUND` / `PERMISSION_DENIED` return `null`; `INVALID_ARGUMENT` / `ALREADY_EXISTS` / `FAILED_PRECONDITION` return the error body; `UNAUTHENTICATED` / `INTERNAL` / `UNAVAILABLE` throw.

---

## Type mapping overrides

Use `--type-mapping` to override the TS type emitted for a protobuf type, keyed by its **fully-qualified name**. Repeatable. Unsupported targets are hard errors.

| Target | Emitted TS type |
|--------|-----------------|
| `string` | `string` |
| `number` | `number` |
| `Date` | `Date` |
| `boolean` | `boolean` |

```bash
npx @metaengine/protobuf-angular service.proto ./src/app/api \
  --type-mapping google.protobuf.Timestamp=string \
  --type-mapping google.protobuf.Duration=string
```

> Integer scalars (including `int64` / `uint64`) map to `number` by design so request bodies survive `JSON.stringify` and parsed responses match the wire shape. A `bigint` target is therefore not offered.

---

## See it live

Try the generator with your own spec at <https://www.metaengine.eu/converters>.

---

## Programmatic Usage

The NuGet package allows programmatic use in .NET projects. See the [website documentation](https://www.metaengine.eu/packages/protobuf-angular) for full C# API reference.

---

## Support

- **Issues**: [GitHub Issues](https://github.com/meta-engine/protobuf-angular/issues)
- **Email**: info@metaengine.eu
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## About This Repository

This is the **documentation and issue tracking repository** for MetaEngine Protobuf Angular. The compiled NPM package is available at [@metaengine/protobuf-angular](https://www.npmjs.com/package/@metaengine/protobuf-angular).

Source code is proprietary, but the package is free to use under MIT license.
