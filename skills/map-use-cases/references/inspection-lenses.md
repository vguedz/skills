# Inspection Lenses

Use these as evidence sources for the fixed-point frontier, not as a checklist that forces irrelevant cases.

## User Interface

Inspect:

- route registries, layouts, navigation, deep links, and redirects;
- visible controls, forms, dialogs, menus, keyboard actions, and disabled or hidden actions;
- authentication, role, ownership, tenant, and feature-flag variants;
- client state, server state, caches, optimistic updates, and persisted state;
- loading, empty, success, partial, stale, offline, and error presentations;
- validation boundaries, destructive confirmations, retry, cancel, undo, and recovery;
- responsive or accessibility behavior only when it changes what a user can do or observe.

Trace beyond the component being rendered. Follow requests, mutations, navigation, downloads, notifications, and other user-visible effects to their final observable outcome.

## API

Inspect:

- public routes, methods, schemas, versioning, content negotiation, and pagination;
- authentication, authorization, scopes, ownership, tenancy, and rate limits;
- validation, defaults, idempotency, concurrency, and duplicate requests;
- success, partial success, empty results, error contracts, and retry semantics;
- created or mutated resources, emitted events, callbacks, and externally visible side effects.

Treat the API client as the actor. Express `ACT` through the public request and `ASSERT` through the response contract plus externally observable state changes.

## Command Line

Inspect:

- commands, subcommands, positional arguments, flags, environment variables, config files, and precedence;
- stdin, interactive prompts, non-interactive operation, and cancellation;
- stdout, stderr, structured output, exit codes, files, and persistent changes;
- invalid combinations, missing inputs, permissions, partial work, retries, and cleanup;
- dry-run, force, quiet, verbose, and confirmation behavior when present.

Treat the operator or invoking process as the actor. Separate cases whenever output, exit status, or durable effect changes.

## SDK Or Library

Inspect:

- exported functions, classes, components, types, constructors, and supported composition points;
- required and optional inputs, defaults, overloads, lifecycle, and cancellation;
- returned values, callbacks, events, exceptions, and externally visible mutations;
- authentication, resource ownership, concurrency, retries, and cleanup where exposed;
- unsupported calls or states that the public contract explicitly rejects.

Treat downstream developers or calling programs as public consumers. Ignore internal helpers unless their behavior crosses the exported boundary.

## Mixed Interfaces

Inspect each interface with its matching lens, then trace shared state and cross-interface journeys.
