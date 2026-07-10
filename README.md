# Marble Syntax Highlighting

An [Obsidian](https://obsidian.md) plugin that adds reading-mode syntax highlighting for the **IFS Cloud Marble / PLVC** declarative language.

Code blocks tagged ` ```plvc `, ` ```marble `, or ` ```ifs-marble ` are rendered with colour-coded tokens matching the VS Code Dark+ / Light+ palette used by the IFS Marble VS Code extension.

> **Disclaimer:** This is an independent, community-built plugin. It is **not affiliated with, endorsed by, or sponsored by IFS AB or IFS Cloud**. "IFS", "IFS Cloud", and "Marble" are referenced solely to describe compatibility with that language/product; all related trademarks belong to their respective owners.

---

## Features

- **Self-contained tokenizer** — no dependency on `window.Prism` or any external library; works reliably regardless of Obsidian's internal state
- **Theme-aware colours** — automatically switches between VS Code Dark+ and Light+ palettes based on Obsidian's `body.theme-dark` / `body.theme-light` class
- **Three language tags** — registers handlers for `plvc`, `marble`, and `ifs-marble`
- **Full token coverage**:
  - Comments (`//`, `/* */`, `--`, section dividers)
  - Strings
  - Annotations (`@Override`, `@DynamicComponentDependency`)
  - Data types (`Text`, `Number`, `Boolean`, `Date`, `Timestamp`, …)
  - Layer/CRUD/mode constants (`Core`, `Cust`, `Create`, `Read`, `Small`, …)
  - Declaration keywords (`projection`, `client`, `fragment`)
  - Construct keywords (`entity`, `entityset`, `list`, `group`, `dialog`, …)
  - Modifier keywords (`attribute`, `reference`, `crud`, `label`, `editable`, …)
  - PascalCase entity/projection names
  - Numbers, operators, punctuation

---

## Installation

### From the Community Plugins browser (recommended)

1. Open Obsidian **Settings → Community Plugins → Browse**
2. Search for **Marble Syntax Highlighting**
3. Click **Install**, then **Enable**

### Manual install

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/phbronson/TiCloudTechDocs/releases)
2. Copy the three files into `<your-vault>/.obsidian/plugins/marble-syntax/`
3. Reload Obsidian and enable the plugin under **Settings → Community Plugins**

---

## Usage

Write Marble / PLVC code in a fenced code block with one of the supported language tags:

````markdown
```plvc
@Override
entity BatchBalance {
   attribute OrderRef1 Text {
      label = "Order Ref 1";
      editable = [true];
   }
   reference ContractRef(Contract) to UserAllowedSiteLov(Contract) {
      label = "Site";
   }
}
```
````

Switch to **Reading view** to see the highlighted output.

---

## Colour Palette

### Dark theme (VS Code Dark+)

| Token | Colour |
|-------|--------|
| Comment | `#6A9955` green italic |
| String | `#CE9178` salmon |
| Annotation | `#DCDCAA` yellow bold |
| Data type | `#4EC9B0` teal |
| Constant | `#4FC1FF` bright blue |
| `projection`/`client`/`fragment` | `#569CD6` blue bold |
| Construct keyword | `#C586C0` purple |
| Modifier keyword | `#9CDCFE` light blue |
| Entity name (PascalCase) | `#4EC9B0` teal |
| Number | `#B5CEA8` light green |
| Operator | `#D4D4D4` near-white |
| Punctuation | `#808080` grey |

### Light theme (VS Code Light+)

| Token | Colour |
|-------|--------|
| Comment | `#008000` green italic |
| String | `#A31515` dark red |
| Annotation | `#795E26` brown bold |
| Data type | `#267F99` teal |
| Constant | `#0070C1` medium blue |
| `projection`/`client`/`fragment` | `#0000FF` blue bold |
| Construct keyword | `#AF00DB` purple |
| Modifier keyword | `#001080` dark navy |
| Entity name (PascalCase) | `#267F99` teal |
| Number | `#098658` dark green |
| Operator | `#000000` black |
| Punctuation | `#666666` mid-grey |

---

## Compatibility

Tested with Obsidian 1.x (desktop and mobile). The plugin registers standard `registerMarkdownCodeBlockProcessor` handlers and has no platform-specific dependencies, so `isDesktopOnly` is `false`.

If you use the **Code Styler** community plugin, add `plvc, marble, ifs-marble` to its **Excluded Languages** setting to prevent it from re-wrapping and overwriting the token colours.

---

## Licence

MIT
