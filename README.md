# Browser experiments

Three small things I tested in a browser, with the numbers written down instead of guessed.

`install-element/` is the `<install>` element and `navigator.install()` from Chrome 158, with the manifest it needs. My browser is Chrome 157, so the page says plainly that the feature is not there instead of breaking. The accept and reject paths still need a machine with 158.

`ts7-bench/report.html` is TypeScript 7.0.2 against 6.0.3 on the same files: 0.12s against 1.36s on a 13-file project, 0.44s against 3.27s on a 251-file one, median of five runs. The project is generated (interfaces, generics, 480 small functions), not real code, and most of the gain on the small one is compiler start-up.

`vite-fs/report.html` is Vite 8.4's new file-serving check. With the default config, a `/secret.env` sitting in the project root answers 200. With `server.fs.strict: 'extended'` and `server.fs.allow: []`, it answers 403. The option is opt-in in 8.4.

The three screenshots are the pages as they rendered.
