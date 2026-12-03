# graph

Pure-Crush directed graph library (zero capabilities): topological sort, cycle detection, BFS reachability, shortest path, Mermaid & DOT export.

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "graph"
git  = "https://github.com/nixpt/graph-crush"
tag  = "v0.1.0"
```

then `import graph` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
