# VPS price snapshot

This table is a snapshot of VPS plans whose prices and specifications are printed on public comparison pages; it is maintained by 666break and was last assembled on 2026-12-12.

Every number in `vps-prices.csv` was copied from a page that displays it, and the exact page address is kept in the `source` column of each row. Blank cells mean the source page did not print that field.

## Scrape date

The snapshot was assembled on 2026-12-12. To print the current date in the same format, run:

```
date +%F
```

## Summary

| Provider | Plan | Monthly (USD) |
|---|---|---|
| Vultr | Regular Performance (entry) | $2.50 |
| Vultr | Regular Performance (1 GB) | $5.00 |
| DigitalOcean | Shared CPU (entry) | $4.00 |
| DigitalOcean | Premium Shared | $7.00 |
| Hostinger | KVM 1 (promo) | $6.49 |
| DigitalOcean | Basic 512 MiB | $4.00 |
| DigitalOcean | Basic 1 GiB | $6.00 |
| DigitalOcean | Basic 2 GiB | $18.00 |
| DigitalOcean | Basic 16 GiB | $96.00 |

## How to read the table

One row is one plan. `vcpu`, `memory`, `storage` and `bandwidth` are the figures printed for that plan. `hourly_usd` and `monthly_usd` are the money columns as printed, in USD. `billing` records the billing wording the page used. `scraped_on` is the day the row was copied. `source` is the page the row came from; open it to check the number against the original. A blank cell was left blank because the page did not print a value, not because the value is zero.

Prices on these pages were checked against provider pages earlier in 2026 and can change. Treat this file as a dated snapshot, not a live quote.

## The sites behind the figures

- [ServerBudget](https://serverbudget.com) publishes VPS plan prices read from provider pages and keeps the date each page was checked.
- [FaceRatioHub](https://faceratiohub.com) calculates five facial ratios in the browser from one front-facing photo without uploading it.
- [FaceInPhotos](https://faceinphotos.com) explains why a face looks different in a mirror than in a photograph.
- [CouponBun](https://couponbun.com) records which coupon codes worked in a real checkout and the date each code was tried.
