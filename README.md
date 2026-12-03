# dracula-tailwind-esm

Dracula color palette formatted as a Tailwind CSS color scale and exported as a plain ES module (`dracula.js`), originally written for Twind in Deno Fresh.

![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Fresh](https://img.shields.io/badge/Fresh-FFDB1E?style=flat-square&logo=fresh&logoColor=black)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/dracula-tailwind-esm/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Usage

### Deno Fresh / Twind

Add the raw module URL to your `import_map.json`:

```json
{
  "imports": {
    "@kay/dracula-tailwind-esm": "https://raw.githubusercontent.com/jukefr/dracula-tailwind-esm/main/dracula.js"
  }
}
```

Then plug `dracula` into `utils/twind.ts`:

```ts
import { dracula } from "@kay/dracula-tailwind-esm";

export const config = {
  theme: {
    colors: dracula,
  },
};
```

### Plain ES module

Copy [`dracula.js`](./dracula.js) directly or import `dracula` into any Tailwind config.

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
