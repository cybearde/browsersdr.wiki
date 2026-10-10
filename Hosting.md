# Hosting

```sh
npm run build
npm run preview -- --host 127.0.0.1
```

Serve the entire `dist/` directory over HTTPS (localhost HTTP is valid for local testing). App, CSS, module-worker and `.wasm` asset URLs are relative and may be hosted at a root or subpath. Preserve hashed filenames, serve WebAssembly with `application/wasm` when possible (the loader also supports buffered instantiation), and do not rewrite missing `assets/` requests to `index.html`. No backend or cross-origin isolation headers are required.

[Wiki home](https://github.com/cybearde/browsersdr/wiki/Home)
