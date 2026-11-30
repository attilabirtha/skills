# Company Odoo quotation procedure

Use the proClick company Odoo connector for commercial quotations. Apply this procedure to a real client offer or a requested quotation update. A sample, visual restyle, PDF-only request, or internal planning estimate carries no request to change sales data.

## Identify the quotation

1. Verify the operating company. Use the quote number or supplied Odoo link first. Read the quotation, its company, customer, state, currency, and existing lines. Without a quote number, match the customer by a reliable identifier and the opportunity or scope. Ask which record to use if more than one fits.
2. For a new client quotation, search for an existing matching draft before creating one. If an explicitly requested update has no match, report that and resolve the target. Recheck the state immediately before writing. Edit drafts directly. For a sent quotation, resolve how the user wants to handle the issued version before changing it. A confirmed order or cancelled quotation needs a separate revision decision.
3. Inspect the installed field definitions on `sale.order` and `sale.order.line`. Resolve customer, product, tax, pricelist and payment-term records in the correct company. Ask about a missing or ambiguous commercial choice when it affects the price, tax, or customer.

## Apply the commercial terms

- Map billable items to quotation lines with the intended product, description, quantity, unit, unit price, discount, and applicable taxes. Preserve unrelated lines, sections, and terms. Match revised lines by their existing IDs and scope. Create only genuinely new items.
- Keep one-time and recurring fees distinct. Make the quoted period explicit. Use configured recurring products or plans when applicable. Keep client-paid media and unselected options outside the payable total. An estimate of monthly spend is distinct from the amount invoiced by proClick.
- Match the brief's currency and net or VAT-inclusive pricing using the company's configured taxes and pricelist. Let Odoo compute subtotals, tax and totals. Apply supplied validity and payment terms. Preserve existing values on revisions unless the brief changes them.
- Where supported, submit the header and line changes in one parent create or write using Odoo relational commands. On a timeout or partial failure, reread the quotation and its lines before retrying. If another edit changed the same terms, resolve the discrepancy before overwriting them.

## Verify and return

Read back the saved quote number, customer, state, currency, line items, untaxed amount, taxes and total. Compare them with the agreed brief and, for a full offer, the PDF for the same billing period. Identify pass-through costs or optional scenarios separately where the PDF also shows a broader budget. If amounts differ, resolve the cause before marking the offer complete.

## Save the reviewed PDF on the quotation

For a full client offer, the destination is company Odoo → Sales → Quotations → the matching quotation → its attachments (paperclip). The structured data lives on `sale.order` and its lines. The branded PDF is an `ir.attachment` linked directly to that same order ID.

1. After the quote number is known, save the approved-for-delivery rendering locally as `outputs/<safe-quote-number>-price-offer-rNN.pdf`. Replace path separators and unsafe filename characters with hyphens. Start at r01 and increment for a changed file. Keep previous versions. Use these exact local bytes for upload. A retry of the same delivery reuses the saved file.
2. Compute the byte length and SHA-1 of the file. Search `ir.attachment` within the target order using `res_model = sale.order`, `res_id = <order ID>` and the offer filename prefix. Reuse a verified matching checksum and size. Otherwise choose the next available revision and check again before creation.
3. Through the company connector, call `create_records` on `ir.attachment` with `name` set to the final basename, `type = binary`, `mimetype = application/pdf`, `res_model = sale.order`, `res_id` set to the integer order ID, `public = false`, and `datas` set to the complete Base64-encoded PDF bytes without a data-URL prefix. Use a binary-capable authenticated upload on that same quotation if the connector cannot carry the file size. Keep encoded content out of chat and logs.
4. Read back the attachment ID, name, MIME type, parent model, parent ID, file size and checksum. Match them to the local PDF and intended quotation. After a timeout, search and verify before retrying. If verification fails, keep the local PDF and report “quotation saved, PDF upload unverified” with the quotation number. Resume from upload on retry.
5. Return the quotation number and record link, verified total and currency, local PDF, and the verified Odoo attachment filename. Saving the attachment does not invoke a send or confirmation action. Send, confirm or invoice only on user direction.
