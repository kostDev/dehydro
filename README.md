# dehydro

**Dehydrated JS/TS scripting for Rust**, zero browser baggage, zero DOM, zero runtime allocations.

> **Status:** Early experimental sandbox.  
> I'm building this step-by-step in test mode for my own Rust projects (fast scripting for rs, tools, servers, games). 
> If the core architecture feels right and proves fun to use, I'll invest more time into expanding it.

## The Idea

Most JS runtimes bring tons of web/browser baggage or heavy C dependencies when all you really want is a fast, embeddable scripting layer (like Lua, but with TypeScript/JavaScript syntax).

**dehydro** aims to strip away everything unnecessary:
- **Pure Rust VM**: compact bytecode virtual machine with no C FFI overhead.
- **Zero-allocation hot path**: NaN-boxed `Copy` values and a pre-allocated scratch arena for script calls.
- **Live hot-reload**: drop, edit, or delete `.ts`/`.js` files in a watched folder and pick up changes on the fly without restarting the host app.
- **No DOM / Web APIs**: strictly pure scripting logic exposed to your Rust host.

## License

MIT
