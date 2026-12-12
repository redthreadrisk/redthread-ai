---
name: party-due-diligence
description: Prepare a sourced due-diligence note on a company and its directors or owners using RedThread watchlists and Indian court records. Use for onboarding, investment, lending or partnership checks, adverse findings sections and due-diligence reports.
---

# Due-diligence note on a company

1. Collect the company's legal name, country, and its directors, partners and main owners. Ask for missing names. Do not invent or look up people without telling the user.
2. Call `get_account` to see what the account includes.
3. Call `prepare_screening` with the company as subject and the people as related parties (up to 10). Say what it uses. After a yes, call `run_screening`.
4. If `court_cases_available` is true and there is an Indian link, call `search_court_cases` for the company, then for each person, with their state for common names. If it is not available, write "Court records were not checked".
5. Call `get_record` for every strong match, and for any court case you are going to mention.

## The note

1. **Scope:** who was screened, on what date, how many lists, what was not checked.
2. **Findings that need attention:** one paragraph each, with the authority, date, status and source link. Call each one a possible match unless the user has confirmed identity.
3. **Court cases:** court, case number, year, status, and which side the party is on. Being a party to a case is not wrongdoing.
4. **Nothing found for:** the names with no match, "on the lists checked".
5. **Open questions:** what would confirm or rule out each match.
6. Link to the case in RedThread, where the PDF report is.

Every claim in the note needs a source link or a RedThread case link. Leave out anything without one.
Not for decisions on employment, credit, insurance or tenancy.
