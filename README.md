<p align="center">
 <img src="./public/img/logo.png">
</p>

# vite-plugin-codefend

[![Latest CI workflow status](https://img.shields.io/github/actions/workflow/status/Codefend/vite-plugin-codefend/ci.yaml)](https://github.com/Codefend/vite-plugin-codefend/actions/workflows/ci.yaml)
![NPM](https://img.shields.io/npm/dt/vite-plugin-codefend)
[![npm unpacked size](https://img.shields.io/npm/unpacked-size/vite-plugin-codefend)](https://www.npmjs.com/package/vite-plugin-codefend)
![NPM](https://img.shields.io/node/v/vite-plugin-codefend)
![NPM](https://img.shields.io/npm/l/vite-plugin-codefend)

Vite plugin for code obfuscation based on [Codefend](https://www.npmjs.com/package/codefend).

Supports Vite 6.4.6 and newer within Vite 6, 7, and 8.

## Installation

Install the plugin in your existing Vite project:

```bash
npm install -D vite-plugin-codefend
```

## Usage

### Recommended setup

Add the plugin to your `vite.config.mjs`. Keep any other plugins and build settings your project needs.

```js
import { defineConfig } from "vite";
import { codefend } from "vite-plugin-codefend";

export default defineConfig({
  plugins: [codefend({ parser: { name: "startWithMAndUnderscore" } })],
});
```

### Options

The setup above selects the recommended `m_` convention. Omitting parser settings keeps the existing `codeOnly` default. The plugin transforms file contents; it does not rename files or folders.

See the [Vite guide](https://codefend.github.io/docs/examples/vite) for supported options and build behavior, and the [configuration reference](https://codefend.github.io/docs/references/configuration) for transformation and debug settings.

### Naming convention

Use the recommended `m_` convention for application-owned names whose callers you control:

```js
function m_add(m_left, m_right) {
  return m_left + m_right;
}

console.log(m_add(2, 3));
```

Both supported parsers select these `m_` names:

```js
function Ox0(Ox1, Ox2) {
  return Ox1 + Ox2;
}

console.log(Ox0(2, 3));
```

Both versions print `5`. Generated names can vary. See the [naming rules](https://codefend.github.io/docs/basic-usage/naming-conventions/code-naming-convention) for the full convention.

Keep public exports, framework APIs, and external data contracts unchanged, and test the built application.

## Migrate an existing project with AI

Use the [copyable AI migration prompt](https://codefend.github.io/docs/basic-usage/naming-conventions/ai-assisted-migration) to help your coding assistant adopt the naming convention.

## Build behavior

The plugin runs during `vite build`, after framework transforms. Development and HMR are unchanged.

Build with your usual project command, or run:

```bash
npx vite build
```

## Examples

Follow the [Vite example](https://codefend.github.io/docs/examples/vite) in the Codefend documentation for complete source code, configuration, build commands, and expected output.

## Documentation

- [Codefend documentation](https://codefend.github.io/docs/)
- [All language and build examples](https://codefend.github.io/docs/examples/list)
- [Vite plugin](https://www.npmjs.com/package/vite-plugin-codefend), [esbuild plugin](https://www.npmjs.com/package/esbuild-plugin-codefend), [Rollup plugin](https://www.npmjs.com/package/rollup-plugin-codefend), and [Webpack plugin](https://www.npmjs.com/package/webpack-plugin-codefend)

## Changelog

See the [changelog](https://codefend.github.io/docs/changelog/vite).

## Contributing

Pull requests and bug reports are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for development commands and contribution guidelines.

## License

[MIT](./LICENSE.md)
