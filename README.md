# @0x57/eslint-config

A shared [eslint](https://eslint.org) config. It uses the flat config style.

## Usage

Install the package:

```sh
bun add -D @0x57/eslint-config
```

Then create a new `eslint.config.mjs` file:

```javascript
import { config } from "@0x57/eslint-config";

/** @type {import("eslint").Linter.Config} */
export default config;
```
