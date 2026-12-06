---
name: prismarine-item-workflow
description: Develop, test, lint, and submit clean upstream PRs for PrismarineJS/prismarine-item. Use when editing Item NBT/data-component getters and setters, enchantments, custom names/lore, anvil logic, TypeScript typings, or Mocha tests in prismarine-item.
---

# Prismarine-Item Development & PR Workflow

`prismarine-item` represents Minecraft items with version-aware metadata, pre-1.20.5 NBT tags, 1.20.5+ data components, enchantments, durability, spawn egg info, and anvil combining rules.

## Key Entrypoints & Layout

- `index.js`, `index.d.ts`: `Item` loader (`loader(registryOrVersion)`), `Item.fromNotch`, `Item.toNotch`, `Item.equal`, NBT/component getters and setters, and TypeScript declarations.
- `lib/anvil.js`: Anvil repair and enchantment combining logic.
- `test/basic.test.js`, `test/anvil.test.js`: Mocha suites (using `expect` assertions) covering Java 1.8.8 through 1.21+ and Bedrock versions.

## Test & Lint Commands

Run lint and Mocha tests before committing:

```bash
npm run lint
npm run fix
npx mocha test/basic.test.js -g "set item.enchants" --exit
npm test
```

- `npm test` triggers `pretest` (`npm run lint`, running `standard`) before `mocha --reporter spec --exit`.
- Use `-g "<pattern>"` with `npx mocha` to iterate quickly on specific `describe`/`it` blocks.

## Upstream Sync & PR Branch Workflow

1. Branch cleanly from upstream `master`:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep diffs minimal and focused on one item behavior or component/NBT bug; do not bundle unrelated fixture fixes.
3. Add regression tests in `test/basic.test.js` or `test/anvil.test.js` covering all relevant protocol eras (pre-1.13 `ench`, 1.13-1.20.4 `Enchantments`/`StoredEnchantments`, 1.20.5+ components).
4. Push the branch to `origin` (`Kizuno18/prismarine-item`) and open a PR targeting `PrismarineJS/prismarine-item` `master`.

## Repo-Specific Gotchas

- **Pre-existing upstream `spawnEggMobName` fixture failures**: On upstream `master`, `item.spawnEggMobName` tests for `bedrock_1.17.10` and `bedrock_1.19.1` in `test/basic.test.js` can fail due to pre-existing upstream fixture/data drift. Do not confuse those baseline failures with regressions from your patch, and never silently edit unrelated Bedrock fixtures in an unrelated PR.
- **NBT compound structure (`this.nbt.value`)**: `prismarine-nbt` compounds store child tags under `this.nbt.value`, not directly on `this.nbt`. When clearing tags (e.g., setting `item.enchants = []`), delete from `this.nbt?.value?.[tagName]` (covering `ench` on 1.8.x, `Enchantments` on 1.13+, and `StoredEnchantments` on enchanted books).
- **1.20.5+ data components vs `item.nbt`**: `fromNotch` aliases the `custom_data` component to `item.nbt`, while dedicated components (`custom_name`, `lore`, `enchantments`, `stored_enchantments`) take priority over legacy NBT fields.
- **Chat component JSON normalization**: On 1.20.5+, `custom_name` and `lore` components arrive as NBT chat components; getters simplify and JSON-encode them so `item.customName` and `item.customLore` preserve the JSON-string contract expected by `index.d.ts` and pre-1.20.5 consumers.
