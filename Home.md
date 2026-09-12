# threadsx

Make web workers and worker threads as simple as a function call — one transparent API over browser Web Workers and Node.js `worker_threads`. threadsx is the maintained, modernized fork of [threads.js](https://github.com/andywer/threads.js), targeting Node.js 20+ with ESM and CommonJS builds, TypeScript types, observables, thread pools, and shared workers across browser tabs.

```bash
npm install threadsx
```

```js
// master.js
import { spawn, Thread, Worker } from "threadsx"

const auth = await spawn(new Worker("./workers/auth"))
const hashed = await auth.hashPassword("Super secret password", "1234")
await Thread.terminate(auth)
```

```js
// workers/auth.js
import { expose } from "threadsx/worker"

expose({
  hashPassword(password, salt) { /* ... */ }
})
```

## Guides

| Page | What it covers |
|------|----------------|
| [Getting Started](Getting-Started) | Install, run in Node.js, bundler and TypeScript setup |
| [Basic Usage](Basic-Usage) | `spawn()`, `expose()`, function and module workers, error handling |
| [Observables](Observables) | Streaming values from workers |
| [Thread Pools](Thread-Pools) | Queue tasks across a pool of workers |
| [Shared Workers](Shared-Workers) | One worker instance for every browser tab |
| [Advanced](Advanced) | Transferable objects, custom serializers, debugging |
| [Examples](Examples) | Runnable, real-world examples |
| [API Reference](API-Reference) | Every export at a glance |
| [Development](Development) | Building, testing, and releasing threadsx itself |

## Links

- [Documentation site](https://threadsx.jmaleonard.com) — the canonical docs
- [npm package](https://www.npmjs.com/package/threadsx)
- [Releases & changelog](https://github.com/jmaleonard/threadsx/releases)
- [Issues](https://github.com/jmaleonard/threadsx/issues)
