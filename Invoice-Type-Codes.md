# Invoice Type Code Values

```rb
# lib/zatca/ubl/invoice.rb
INVOICE_TYPE_CODES = {
  invoice: "388",
  debit: "383",
  credit: "381"
}.freeze

# Use like so
ZATCA::UBL::Invoice::INVOICE_TYPE_CODES[:invoice]
```

# Invoice Type Code Masks (name attribute)

# Payment Means