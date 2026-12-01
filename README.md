# Shopify product CSV import exercises

Practice reviewing changes to an existing Shopify catalog with four pairs of synthetic CSVs. Open a pair in a spreadsheet, keep the original untouched, and decide which changes you would approve. To compare a pair in your browser, [choose a Shopify product CSV example on Catalog Guard](https://catalogguard.pages.dev/shopify-product-csv-examples). Each demo opens with both files loaded.

[Download the practice workbook and all nine CSV files](https://github.com/odii1485/shopify-csv-import-examples/releases/download/v1.0.0/shopify-csv-practice.zip). Extract the ZIP and open `workshop.html` to work through each decision before revealing its answer.

| Exercise | Original export | Candidate file | Run the comparison |
| --- | --- | --- | --- |
| Change one T-shirt price | [Original prices](examples/shopify-price-original.csv) | [Edited prices](examples/shopify-price-edited.csv) | [Open price demo](https://catalogguard.pages.dev/?example=price#scanner) |
| End a promotion on one mug size | [Current sale prices](examples/shopify-sale-current.csv) | [Restore file](examples/shopify-sale-restore.csv) | [Open sale demo](https://catalogguard.pages.dev/?example=sale#scanner) |
| Raise a variant price and keep its identity | [Original variants](examples/shopify-variants-original.csv) | [Edited variants](examples/shopify-variants-edited.csv) | [Open variant demo](https://catalogguard.pages.dev/?example=variants#scanner) |
| Preserve images after sorting rows | [Original images](examples/shopify-images-original.csv) | [Edited images](examples/shopify-images-edited.csv) | [Open image demo](https://catalogguard.pages.dev/?example=images#scanner) |

## What would you approve?

1. **T-shirt prices.** Only Small should rise from 24.00 to 27.00. Check line 3 for a second change. Check the included Vendor column against the original. Open the [price-only example](examples/shopify-price-only-template.csv) to see a candidate that preserves Medium at 24.00 and omits the optional Vendor column.
2. **End of sale.** Restore the 12 oz mug from 20.00 to 30.00 and clear its Compare-at price. Preserve the newer 36.00 price on the 16 oz mug. Here the blank comparison price is intentional. Removing the column would lose the instruction to clear it.
3. **Variant identity.** The SKU on line 3 stayed the same, but Blue / Medium became Blue / M. If this was a price-only update, restore the original option value before approving the 27.00 price.
4. **Image rows.** Find both linen-tote rows in the edited file. A field-mug row now separates them, and its original image URL disappeared. Regroup the tote rows and restore the mug image URL if both products should keep their images. The example.com addresses are placeholders.

Use the [free import approval sheet](https://catalogguard.pages.dev/shopify-csv-import-approval) to record the candidate filename, intended changes and rows to check in Shopify's import preview. For the rules on matching handles and included blank fields, see [Shopify's product CSV documentation](https://help.shopify.com/en/manual/products/import-export/using-csv).

The price exercise is also available in [Deutsch](https://catalogguard.pages.dev/shopify-preise-per-csv-aendern), [español](https://catalogguard.pages.dev/revisar-csv-productos-shopify) and [português do Brasil](https://catalogguard.pages.dev/revisar-csv-produtos-shopify). The scanner interface is in English.

Catalog Guard maintains these examples and is independent of Shopify. The linked demos run in your browser and show up to three findings without sign-in. The complete reports are available for US$29 per month.
