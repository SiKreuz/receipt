# Quittung (German receipt)

LaTeX receipt template matching the design of the `invoice` repo
(KOMA-Script `scrlttr2`, § 19 UStG Kleinunternehmer).

```sh
cp config/sender.tex.example  config/sender.tex     # once
cp config/receipt.tex.example config/receipt.tex    # edit per receipt
tectonic receipt.tex
```

The sender is the person who received the money and signs the receipt. The total
and the amount in words are calculated from the `\LineItem` rows. The real
`config/*.tex` files and PDFs are gitignored.
