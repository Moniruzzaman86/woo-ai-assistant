# ✨ Woo AI Assistant — Store Operations (UI Demo)

A premium WooCommerce operations dashboard with an **AI store assistant** that can act on orders, carts, stock and coupons from plain-language commands.

> **Demo note:** store data is mock and the assistant is rule-based, running entirely in the browser. There is no backend and no API key. To go live, connect the WooCommerce REST API and replace `handle()` with an LLM that calls the same functions as tools.

## What it does

| Area | Capabilities |
|---|---|
| 📦 **Orders** | Track with a full shipment timeline, **duplicate an order** in one click, refund |
| 🛒 **Abandoned carts** | AI recovery score per cart, personalised recovery email draft (with coupon), one-click **recover all high-intent** |
| 📉 **Inventory** | Low-stock alerts, restock actions |
| 🏷️ **Coupons** | Create discount codes by command |
| 📊 **Overview** | Revenue, orders, abandoned value, revenue recovered by AI |

## Try these commands in the assistant
- `Track order 1042`
- `Duplicate order 1042`
- `Refund order 1043`
- `Show abandoned carts` / `Recover all` / `Recover Jake`
- `Low stock` / `Restock`
- `Create 20% coupon`
- `Sales summary`

## How the recovery score works
Larger carts and repeat visits raise the score; time since abandonment lowers it. Carts at 70% or above count as high-intent.

## Run
Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → deploy from `main`).

## Stack
HTML · CSS · Vanilla JavaScript (single file, no dependencies)

**Author:** [Moniruzzaman Monir](https://github.com/Moniruzzaman86)
