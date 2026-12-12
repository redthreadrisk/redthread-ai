---
name: vendor-debarment-check
description: Check whether a vendor, contractor, supplier or bidder is debarred, blacklisted or on a holiday list in India or with development banks, using RedThread. Use for procurement, tender, bid evaluation and vendor onboarding questions, including a list of several vendors.
---

# Is this vendor debarred?

1. For each vendor, call `search_watchlists` with `type: "company"` and its country. Use the legal name from the bid or registration, not a brand name. One call per vendor.
2. For every match, call `get_record` and find: the authority that debarred it, the reference, the start date, the end date (`valid_until`) and the status.
3. Work out whether the debarment is **in force today**:
   - End date in the future, or no end date and still on the list: treat as in force, to be confirmed.
   - End date passed: ended. Publishers often leave ended entries on their lists, so say "ended on ... but still shown".
   - Removed from the list: past debarment.
4. Offer to check the directors or partners: a debarment can cover allied firms. Use `prepare_screening` with them as related parties, say what it uses, and run it only after a yes.
5. If asked whether a given authority is covered, call `check_coverage` with its name. If it is not covered, say so and point to the authority's own website.

## Output

| Vendor | Result | Authority | In force? | Ends | Source |
|---|---|---|---|---|---|

Then list what a person must still check: that it is the same legal entity (registration number, address), and whether the order binds the organisation running this tender. An order by one authority does not always bind another.

Never recommend rejecting a bidder from a name match alone.
