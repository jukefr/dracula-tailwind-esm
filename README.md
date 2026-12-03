# [dracula-tailwind-esm](https://code.juke.fr/kay/dracula-tailwind-esm)
dracula colors for tailwind as an esm export for twind on fresh

![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Fresh](https://img.shields.io/badge/Fresh-FFDB1E?style=flat-square&logo=fresh&logoColor=black)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/dracula-tailwind-esm/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## usage

### twind on fresh

In your `import_map.json` import the module.

```json
{
  "imports": {
    ...
    "@kay/dracula-tailwind-esm": "https://code.eutychia.org/kay/dracula-tailwind-esm/-/raw/main/dracula.js"
  }
}
```

Then in your `utils/twind.ts` add the colors to the theme.

```typescript
import { dracula } from "@kay/dracula-tailwind-esm";

export const config: Configuration = {
  theme: {
    colors: dracula,
  },
};
```


## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).

## Development

To clone the repository locally:

```bash
$ git clone https://code.juke.fr/kay/dracula-tailwind-esm.git
```

## Contributing

More to come later.

### Issues
Open new issues by mailing [eutychia.gitlab+dracula-tailwind-esm-issue@gmail.com](mailto:eutychia.gitlab+dracula-tailwind-esm-issue@gmail.com)

---
beep boop

