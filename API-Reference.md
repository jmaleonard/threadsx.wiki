# API reference

Every public export at a glance. See the guide pages for usage and examples.

## Master entry — `threadsx`

| Export | Description |
|--------|-------------|
| `spawn(worker, options?)` | Initialize a worker; resolves to a callable thread proxy. `options.timeout` bounds the init handshake (default 10000 ms, or `THREADS_WORKER_INIT_TIMEOUT`). |
| `spawnShared(factory, { name, timeout?, forceFallback? })` | Connect every tab of the origin to one shared worker instance (browser only). See [Shared Workers](Shared-Workers). |
| `Worker` | Worker constructor — a web worker in the browser, `worker_threads` in Node. Accepts a string path or `new URL(..., import.meta.url)`. |
| `BlobWorker` / `BlobWorker.fromText(source)` | Spawn a worker from a binary blob or inline source string. |
| `Pool(spawnFn, sizeOrOptions?)` | Worker pool with `.queue()`, `.completed()`, `.settled()`, `.events()`, `.terminate()`. See [Thread Pools](Thread-Pools). |
| `Thread.terminate(thread)` | Terminate a thread (for shared threads: disconnect this tab only). |
| `Thread.events(thread)` | Observable of internal worker events; completes on termination. |
| `Thread.errors(thread)` | Observable of internal errors in the thread. |
| `Thread.broadcasts(thread)` | Observable of worker-initiated broadcast events; shared threads only; completes on termination. |
| `Transfer(value, transferables?)` | Mark transferables (ArrayBuffer, MessagePort, …) for zero-copy transfer instead of cloning. |
| `registerSerializer(serializer)` | Extend serialization for custom types (register on both sides). |
| `isWorkerRuntime()` | `true` when running inside a worker (including a SharedWorker). |
| `ThreadCloneError` | Rejection for non-structured-cloneable arguments; original `DataCloneError` on `.cause`. |
| `SharedWorkerLeaderLostError` | Rejection for in-flight shared-worker calls during a fallback leader failover — safe to retry. |
| `ExposedAs<T>`, `QueuedTask`, `FunctionThread`, `ModuleThread` | TypeScript helper types. |

## Worker entry — `threadsx/worker`

| Export | Description |
|--------|-------------|
| `expose(functionOrModule)` | Publish the worker's API. Call exactly once per worker. |
| `exposeShared(functionOrModule)` | Like `expose()` for shared workers; returns `{ broadcast(value), connectionCount() }`. Works in `SharedWorkerGlobalScope` and as the fallback's dedicated worker. |
| `isWorkerRuntime()`, `Transfer`, `registerSerializer` | Same as the master-side exports. |

## Observable entry — `threadsx/observable`

`Observable` and `Subject` (from [observable-fns](https://github.com/andywer/observable-fns)), for returning streams from worker functions.

## Register entry — `threadsx/register`

Side-effect import that installs threadsx's `Worker` as the global `Worker`, for environments that only recognize the global form.

## Environment

- Node.js ≥ 20 (native `worker_threads`); CI-tested on Node 20, 22 and 24.
- Browsers: Web Workers everywhere; `SharedWorker` natively where available, with a BroadcastChannel + Web Locks fallback (see [Shared Workers](Shared-Workers)).
- Bundlers: webpack 5, Vite, esbuild, rollup — `new Worker(new URL("./worker", import.meta.url))`, no plugin needed.
- `THREADS_SKIP_SIGNAL_HANDLERS=1` opts out of the SIGINT/SIGTERM handlers that call `process.exit()`.
