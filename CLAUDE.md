# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A standalone LOTRO (Lord of the Rings Online) crafting calculator — specifically for Repast & Beverage recipes. Helps players calculate raw materials and intermediate crafting items needed across multiple weeks of production.

**Single-file architecture**: The entire application lives in `lotro_repast_calculator.html` — HTML structure, embedded CSS, and embedded JavaScript with no build step, no dependencies, and no external files.

## Running the App

Open directly in a browser:
```
open lotro_repast_calculator.html
```

Or serve via a local HTTP server:
```
python3 -m http.server 8000
```

There is no build, lint, or test tooling configured.

## Architecture

All logic is in one HTML file. The key sections:

**Data (lines ~101–265)**
Three raw data arrays define every recipe:
- `REPAST_SHEET` — repast recipes (Large/Medium/Small, across 6 crafting tiers)
- `TEA_COFFEE_SHEET` — tea and coffee beverage recipes
- `RECIPES_SHEET` — intermediate crafting recipes (used when resolving ingredient chains)

Each row is a flat array: `[outputItem, ingredient, qty, isRecipe, isVendor, isCrop, timesPerWeek]`

**Recipe Building (`buildRecipes`, lines ~267–296)**
Converts the raw sheet arrays into `ALL_RECIPES`: an array of recipe objects with `{name, cat, timesPerWeek, ingredients[]}`.

**Calculation Engine (lines ~326–359)**
- `resolve(ingredient, qty, weeks)` — recursively walks ingredient chains; if an ingredient `isRecipe`, it looks up `RECIPES_SHEET` and resolves its sub-ingredients instead of surfacing the intermediate item directly
- `computeAll()` — iterates the user's selected recipes, calls `resolve()` for each ingredient, and accumulates results into three maps: `allCrops`, `allVendor`, `allIntermed`

**UI Rendering (lines ~394–424)**
- `renderCards()` — builds the recipe selection grid, applying active category/size filters
- `renderResults()` — calls `makeTable()` for each of the three result maps
- `makeTable(title, map, sortByQty)` — renders a sortable HTML table with LOTRO wiki links per item

**State**
Purely in-memory globals: `selected` (a `Set` of recipe names), `weeks` (number), `sortByQty` (boolean), and filter variables `activeCat`/`activeSize`.

## Key Patterns

- Ingredient resolution is recursive — `resolve()` calls itself when encountering sub-recipes from `RECIPES_SHEET`
- Results are accumulated into plain JS objects used as `{itemName: totalQty}` maps
- All UI updates re-render from scratch (no virtual DOM or diffing)
- Wiki links are built by replacing spaces with underscores: `https://lotro-wiki.com/index.php/${item.replace(/ /g,'_')}`
