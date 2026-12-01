# Changelog

All notable changes to `@metaengine/protobuf-angular` will be documented in this file.

## [1.1.2] - 2026-12-01

Maintenance release. Updated package publishing metadata. No changes to the CLI or generated output.

### Changes

- The npm README links the package guide and shows how to pin the MetaEngine CLI in a project.
- The package homepage points to the package guide on metaengine.eu.

## [1.1.1] - 2026-06-25

### Features

- **`--service-decorator [scope]`** — emit Angular 22's `@Service()` decorator instead of `@Injectable` (root-provided singleton; auto-enables `inject()`, supersedes `--provided-in`). Pass `component-scoped` for `@Service({ autoProvided: false })`, registered manually in a component/route `providers` array. Generated code imports it as `NgService` to avoid name collisions. Requires Angular 22+.

  ```bash
  npx @metaengine/protobuf-angular service.proto ./src/app/api --service-decorator
  ```

### Changes

- **`--custom-header` now generates a dedicated HTTP interceptor** — each header gets an `InjectionToken` attached via a generated `customHeadersInterceptor`, instead of an empty header slot in the base service. The token constant is a sanitized TypeScript identifier (e.g. `X-Tenant-ID` → `X_Tenant_ID`) while the raw header name stays the wire key, so the generated code compiles.

## [1.0.0] - 2026-05-28

Initial public release.

### Features

- **Angular gRPC-Web** — services, messages, and enums generated directly from `.proto` sources
- **gRPC/Connect transport** — POST-based gRPC-Web, the gRPC-native sibling of MetaEngine's HTTP transports
- **Native Angular DI** — `@Injectable` services, configurable `providedIn` scope, and a base-URL injection token
- **Modern inject()** — opt into functional injection (Angular 14+)
- **gRPC-native error handling** — a `GrpcStatusCode` taxonomy and `GrpcError` type, classified by gRPC status code rather than HTTP status
- **HTTP interceptors** — Bearer/Basic auth delivered as Angular HTTP interceptors via the generated `provideApiInterceptors()` factory
- **Tree-shakeable** — separate file per model and per service

### CLI Flags

#### Angular
- `--provided-in <value>` — injection scope (root, any, platform)
- `--base-url-token <name>` — injection token name for base URL (default: `BASE_URL`)
- `--inject-function` — use `inject()` instead of constructor injection
- `--service-suffix <suffix>` — service naming suffix (default: `Service`)
- `--options-threshold <n>` — parameter count threshold for options object (default: `4`)
- `--documentation` — generate JSDoc comments

#### Production essentials

- `--bearer-auth <env-var-name>` — Bearer token authentication via a DI injection token.

  ```bash
  npx @metaengine/protobuf-angular service.proto ./src/app/api --bearer-auth API_TOKEN
  ```

  Generates `services/api-interceptors.ts` with a `bearerAuthInterceptor` and a matching `InjectionToken`. Register it at bootstrap with the generated `provideApiInterceptors()`.

- `--basic-auth <userEnv:passEnv>` — Basic authentication from two env vars. Generates a `basicAuthInterceptor`.

  ```bash
  npx @metaengine/protobuf-angular service.proto ./src/app/api --basic-auth API_USER:API_PASS
  ```

- `--timeout <seconds>` — gRPC-Connect protocol timeout, emitted as a `grpc-timeout` header on every call.

  ```bash
  npx @metaengine/protobuf-angular service.proto ./src/app/api --timeout 30
  ```

- `--custom-header <header-name>` — declare a static header slot for runtime population. Repeatable. Angular has no env-var access in the browser, so header values are set at runtime rather than baked in.

  ```bash
  npx @metaengine/protobuf-angular service.proto ./src/app/api \
    --custom-header X-Tenant-ID \
    --custom-header X-App-Id
  ```

#### gRPC-distinctive
- `--error-handling` — gRPC-native error handling. Emits a `GrpcError` type and `GrpcStatusCode` taxonomy: `NOT_FOUND` / `PERMISSION_DENIED` → null, `INVALID_ARGUMENT` / `ALREADY_EXISTS` / `FAILED_PRECONDITION` → error body, `UNAUTHENTICATED` / `INTERNAL` / `UNAVAILABLE` → throw
- `--date-transformation` — convert `google.protobuf.Timestamp` response fields to `Date` objects
- `--types-barrel` — emit an `index.ts` barrel per folder plus a root `index.ts` re-exporting everything

#### Core
- `--clean` — clean output directory (remove files no longer in generation)
- `--verbose` — verbose logging

#### Type mapping
- `--type-mapping <name=target>` — opt-in override for the TypeScript type emitted for a protobuf type, keyed by its fully-qualified name. Repeatable. Unsupported targets are hard errors — no silent fallbacks.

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
