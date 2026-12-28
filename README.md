# Naim Store — Laravel E-Commerce Platform

> **Naim Store** — a **Laravel 12, PHP 8.3, MySQL, Tailwind CSS, and Blade** e-commerce platform for physical goods and instant digital license-key delivery, with coupons, role-based admin, transactional inventory protection, and one-command Hostinger deployment — also packaged as a reusable white-label client starter kit.

[![Live Store](https://img.shields.io/badge/Live%20Store-store.nrnaim.com-2ea44f?style=for-the-badge)](https://store.nrnaim.com/) [![Project Page](https://img.shields.io/badge/Project%20Page-nrnaim.com-blue?style=for-the-badge)](https://www.nrnaim.com/projects/naim-store-laravel)

![Naim Store — Laravel E-Commerce Platform](https://www.nrnaim.com/images/projects/naim-store.webp)

| | |
|---|---|
| **Category** | Laravel & Web — Featured |
| **Client** | Naim Store / Client Starter Kit |
| **Role** | Lead Full-Stack Laravel Developer — Naim Rahman |
| **Tech** | Laravel 12 · PHP 8.3 · MySQL · Tailwind CSS · Blade · Hostinger |
| **Live** | https://store.nrnaim.com/ |
| **Project page** | https://www.nrnaim.com/projects/naim-store-laravel |

## About

**Naim Store** is a production e-commerce platform that sells **physical goods** alongside **instant-delivery digital products** — subscriptions, license keys, and WordPress GPL products. It is both a live store for Bangladeshi shoppers and a **reusable white-label starter kit** that can be rebranded for client stores in niches such as organic, fashion, gadget, and digital products.

## Engineering Highlights

- 🔒 **Transactional inventory protection** — checkout runs inside atomic database transactions with row locking, so stock and coupon usage stay correct even under concurrent orders (no overselling, no double-spent coupons)
- 🔑 **Automated digital key pool** — license keys are stocked in a pool and delivered instantly on payment, with a customer **digital vault** to retrieve them anytime
- 🛡️ **Role-based admin** with **write-only, masked API/payment secrets** — credentials can be set but never read back in plain text
- ⚡ **Single-source category/brand counts** with zero N+1 queries on listing pages
- ✉️ **Branded transactional email**, password reset, and custom error pages
- 🚀 **One-command Hostinger deployment** build
- 🎨 **White-label starter kit** — rebrand for organic, fashion, gadget, or digital store niches
- 🧪 **PHPUnit** test coverage for core commerce flows

## Storefront

### Shopping

- Categories, featured products, filtering, and search
- Wishlist and cart
- Product pages with gallery, discount, stock status, warranty info, and **WhatsApp order** option
- Digital products with **instant delivery** (subscriptions & WordPress GPL products)
- Cart, checkout, and **coupon** codes

### Accounts & Orders

- Sign in with **Google, Facebook, or email**
- **Order tracking**
- **Digital vault** for purchased license keys and digital goods

### Payments & Delivery (as listed on the store)

- **Payments:** bKash, Nagad, Rocket, card, and Cash on Delivery (COD)
- **Delivery:** Dhaka within 24–48 hours; outside Dhaka within 2–4 days

### Policies

- **7-day return** policy for physical goods
- **Digital key replacement** policy for faulty keys

## How to Use

**For shoppers:**

1. Visit **https://store.nrnaim.com/** and browse categories or search for a product.
2. Add items to the cart (or order via WhatsApp), and apply a coupon if you have one.
3. Check out with bKash, Nagad, Rocket, card, or Cash on Delivery.
4. Physical orders are delivered (Dhaka 24–48h, outside 2–4 days); digital keys arrive instantly and stay available in your digital vault.
5. Track your order from your account.

**For local businesses (white-label):**

The same engine is packaged as a starter kit — rebrand the storefront, load your catalog, configure payments and delivery, and deploy to Hostinger with a single command.

## Who It's For

- **Bangladeshi shoppers** who want physical goods and instant digital products in one store, with local payment methods (bKash/Nagad/Rocket/COD)
- **Local businesses** that need a proven, rebrandable Laravel e-commerce starter instead of building from scratch

## Tech Stack

Laravel 12 · PHP 8.3 · MySQL · Tailwind CSS · Blade · Hostinger · PHPUnit

## Links

- 🛒 **Live store:** https://store.nrnaim.com/
- 📄 **Project page:** https://www.nrnaim.com/projects/naim-store-laravel

---

Made by [Naim Rahman](https://www.nrnaim.com) · [GitHub @nrnaimx](https://github.com/nrnaimx)
