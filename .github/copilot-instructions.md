# Copilot Instructions for satisfactory-docs-parser

## Build & Lint

```sh
npm run build        # Compile TypeScript
npm run dev          # Watch mode
npm run lint         # ESLint
npm run test-cli     # Build + run CLI against data/Docs.json with default options
```

To test against a specific file:
```sh
node ./dist/cli.js -i <path-to-docs-json> -o data/parsed -m
```

There are no automated tests. Validation is done by running the CLI and reviewing warnings.

## Architecture

This is a data transformation pipeline that converts Satisfactory's game data export (`Docs.json` / `en-US.json`) into structured JSON files.

### Pipeline Flow

1. **Load & decode** (`src/index.ts`) — Reads input as Buffer or string, handles UTF-16LE/UTF-8 with BOM stripping, parses JSON, extracts native class names via regex.

2. **Categorize** (`src/class-categorizer/`) — Maps each `NativeClass` (e.g., `FGBuildableFactory`, `FGRecipe`) to one or more categories (items, buildables, recipes, schematics, etc.) via a hardcoded lookup table. New game classes must be added here manually.

3. **Parse** (`src/parsers/`) — Four parsers transform raw data into typed output:
   - `parseItems` — Items, resources, equipment, biomass. Merges equipment info into items.
   - `parseBuildables` — Buildings, vehicles, generators, extractors. Matches `Build_*` to `Desc_*` descriptors.
   - `parseRecipes` — Production, build-gun, and customizer recipes. Resolves `mProducedIn` to buildable classes.
   - `parseSchematics` — Research tree entries with parsed unlock types.

4. **Validate & output** — Cross-references between categories, slug uniqueness checks, writes 7 JSON files.

### Deserialization

The game export uses a custom string format for nested data: `(Key=Value,Key2=(Nested=Data))`. The tokenizer/parser in `src/utilities/deserialization.ts` converts these to JS objects/arrays. Blueprint class references like `/Script/Engine.BlueprintGeneratedClass'path/to/Class.Class_C'` are extracted via `parseBlueprintClassname` and shortened via `getShortClassname`.

### Hardcoded Game Data

Several parsers contain hardcoded data not available in the docs file:
- Resource node/well counts (impure/normal/pure per resource type)
- Building dimensions (width/length/height from wiki)
- FICSMAS event item/recipe/schematic/buildable lists
- Name mapping overrides (`buildableNameToDescriptorName`, `equipmentNameToDescriptorName`)

These must be updated manually when game content changes.

## Conventions

- **Path alias**: `@/*` maps to `./src/*` (e.g., `import { parseCollection } from '@/utilities'`)
- **Semicolons required** — ESLint enforces semicolons
- **No `console.log`** — ESLint forbids it; warnings use `console.warn` with an eslint-disable comment
- **Warning format**: All warnings follow `console.warn('WARNING: ...')` with `// eslint-disable-next-line no-console` above
- **Slug generation**: Display names are converted to URL-safe slugs via `createBasicSlug` (lowercase, hyphens)
- **Class name pattern**: Game classes follow `Desc_*_C` (descriptors), `Build_*_C` (buildables), `Recipe_*_C` (recipes), `Equip_*_C` (equipment)
- **`ParsedClassInfoMap<T>`**: The standard output type — `{ [className: string]: T }` keyed by class name
