# SaaS Support Work Sample

A simulated Tier 1 technical support case for a fictional workplace safety platform. The case uses fictional customer details and test results.

## Inbound support ticket

**Ticket SUP-104** — A safety coordinator tried to upload a batch of inspection records and received “Invalid date format in row 2.” The coordinator could still enter records individually. I treated the batch as time-sensitive and kept the ticket open until the customer could verify the upload.

## Troubleshooting

1. Asked for the exact error, whether the customer used the current template, and whether anyone else was affected.
2. Confirmed the customer could sign in, open the import page, and submit a file. The row-specific error pointed to file validation.
3. Compared two sample files with identical headers and values apart from the date. In the simulation, `12/03/2026` failed and `2026-12-03` passed.
4. Asked the customer to save a copy, update the date format, and check the exported CSV in a text editor before retrying.

## Customer follow-up

> I narrowed this down to the date in row 2. The importer expects a date like `2026-12-03`. After updating the dates in a copy, open the exported CSV in a text editor to make sure the format stayed the same. Once you upload it, check the import summary and spot-check one record. If the error returns, send me the message and row number so I can pick up from there.

## Tier 2 handoff

The customer reported that their spreadsheet changed the date format during export. The sample comparison isolated the date format as the cause of the rejection. The export behavior and the customer's full-batch result still need verification.

**Next step** — Reproduce the export using the customer's spreadsheet version and regional settings. Check whether the template or validation message can show an example of the required date format.

## Knowledge base note

Save a copy of the original CSV. Check the row named in the error and format its date as `YYYY-MM-DD`. After exporting, verify the date in a text editor. Upload the corrected copy and check the accepted and rejected record counts before retrying any rows.