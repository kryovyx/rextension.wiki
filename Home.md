# rextension — the Rex extension contract

`rextension` is the module every Rex extension depends on **instead of** the
framework. It declares the interfaces, and nothing implements them here.

```bash
go get github.com/kryovyx/rextension
```

Requires **Go 1.27+**. It has one dependency, `encoding/json/v2` support in the
standard library, and imports nothing from this ecosystem.

## Why it exists

| Module | Contains | Depends on |
|---|---|---|
| **`rextension`** | interfaces and contracts | *nothing* |
| `rex` | the framework implementation | `rextension`, `dix` |
| `dix` | the DI container implementation | *nothing* |
| `rextension-*` | extensions | **`rextension` only** |

An extension that imported `rex` would drag the whole framework — router, event
bus, logger, container — into every consumer, and would be recompiled by every
change to any of it. Depending on the contract instead means an extension's
module graph is one line long, and a change to `rex` internals cannot reach it.

`rex` re-exports the types declared here as aliases (`rex.Extension` **is**
`rextension.Extension`), so application code that only imports `rex` never
notices the split.

## The surface, at a glance

**Lifecycle** — [`Extension`](Lifecycle-Hooks) with five hooks;
[`RouteValidator`](Startup-Validation) for a startup check over the whole route
table.

**Framework access** — [`Rex`](The-Rex-Interface): logger, container, event bus,
route registration, router creation, four flavours of middleware registration.

**Middleware** — [`Middleware`](Middleware), [`PerRouteMiddleware`](Middleware),
[`PerRouterMiddleware`](Middleware), and the fixed
[priority scale](Middleware#the-priority-scale) that orders the chain.

**Routes** — [`Route`](Routes-and-Schemas),
[`RouteInfo`](Routes-and-Schemas#routeinfo),
[`BodySchema`](Routes-and-Schemas#body-schemas),
[`BodyLimitedRoute`](Routes-and-Schemas#per-route-body-limits).

**Errors on the wire** — [`Problem`](Problem-Details), the RFC 9457 document
every extension in the ecosystem answers with.

**Security** — [`SecuritySchemeAccessor`](Security-Contracts),
[`SecuredRouteAccessor`](Security-Contracts),
[`SchemeRegistry`](Security-Contracts#the-scheme-registry) and the optional
capability interfaces, so the security and OpenAPI extensions cooperate without
importing each other.

**Browser origins** — [`OriginPolicy`](Origin-Policy), written once and read by
both CORS and CSRF.

**DI** — [`Container`, `Resolver`, `Scope`](Dependency-Injection), re-exported
from `rextension/di`.

**Events** — the [`EventBus`](Events) and the typed router events.

## A minimal extension

```go
package myext

import (
	"context"

	rx "github.com/kryovyx/rextension"
)

type Extension struct{}

func New() rx.Extension { return &Extension{} }

// The idiomatic entry point: an Option, so the application writes
// rex.New(myext.With()).
func With() rx.Option { return rx.WithExtension(New()) }

func (e *Extension) OnInitialize(ctx context.Context, r rx.Rex) error {
	r.Logger().Info("myext initialising")
	return nil
}

func (e *Extension) OnStart(ctx context.Context, r rx.Rex) error    { return nil }
func (e *Extension) OnReady(ctx context.Context, r rx.Rex) error    { return nil }
func (e *Extension) OnStop(ctx context.Context, r rx.Rex) error     { return nil }
func (e *Extension) OnShutdown(ctx context.Context, r rx.Rex) error { return nil }
```

Read [[Writing an Extension|Writing-an-Extension]] next — it covers the parts
that are not obvious from the interface: where to register routes, why never to
register from `OnReady`, and how to attach middleware to only the routes you
apply to.

## The one rule that shapes everything

**Declare before `Run`; the route table is built once and then frozen.**

Extensions declare routes, routers and middleware in `OnInitialize` and
`OnStart`. The framework then builds every router's route table, composes every
middleware chain, validates, and only then binds the listeners. After that the
table is immutable and served without locking — so a route registered from
`OnReady` is refused with [`ErrRouterFrozen`](Errors), not silently dropped.

Everything else in this module follows from that: per-route middleware is a
*factory consulted at build time*, `RouteInfo` carries the router name because
build time is when that mapping is known, and `RouteValidator` runs at exactly
the moment the whole table exists and no socket is open yet.
