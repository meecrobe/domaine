# Technical Assessment — Product Card

## Preview

**URL:** https://meecrobe-2.myshopify.com/products/plain-t-shirt
**Storefront password:** `ailyit`

## What was built

A standalone product card implemented as a custom Shopify section (`sections/product-secondary.liquid`) rendered via a dedicated product template (`templates/product.secondary.json`).

No existing theme components were reused — the section is written in pure Liquid and vanilla JavaScript.

## Files changed

```
layout/theme.liquid                 - TailwindCSS added from CDN
sections/product-secondary.liquid   — section markup + inline JS
templates/product.secondary.json    — template to load the section
```
