# Ground truth entries

For a topic that spans clinics, businesses or areas, state the general rule and its scope in `reality`. Put named examples and variations in `edge_cases`. Set `review_trigger` to a change in the governing rule or guidance, or a periodic review. For a rule specific to one facility, name that facility in `reality` and use changes to its policy as a review trigger.

## Quarterly source audit

- Run the next audit on 2027-03-10 (JST), then every three months. Check an affected entry sooner when its `review_trigger` occurs.
- Fetch each URL in `verification.source_urls`. Record the date, HTTP status and final URL. Retry transient failures and inspect suspected broken links, redirects or error pages in a browser.
- Compare the cited passage or PDF page, scope and effective date with the previous snapshot. On the first audit, compare with the published claim. Keep the dated excerpt and its hash for the next comparison.
- Check any substantive change against `reality` and `edge_cases`. Look for an official replacement if a link has moved. Route conflicting or unsupported claims to the owner.
- Log the affected `fact_id`, source and outcome. Advance `last_verified` only after checking that the source supports the claim. Retain the previous date while evidence is unresolved.
