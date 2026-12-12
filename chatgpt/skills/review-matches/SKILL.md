---
name: review-matches
description: Help decide whether a RedThread watchlist or court match is the same person or company or only a namesake. Use when the user has a possible match, a case or an alert and asks whether it is a true match, a false positive or the same person.
---

# Same party, or only the same name?

1. Read the evidence: `get_record` for one match, `get_case` for a saved case, `list_alerts` for monitoring changes.
2. Compare what the user knows with what the record says, one line per detail:

| Detail | Known about the party | On the record | Agrees? |
|---|---|---|---|

Use: full name and aliases, birth year, nationality, country or state, role or position, dates, linked companies. Write "not stated" where a record is silent. Silence is neither agreement nor conflict.

3. Give one of three views, with the reason:
   - **Looks like the same party:** two or more independent details agree and none conflicts.
   - **Looks like a different party:** a firm detail conflicts, such as birth year or country of incorporation.
   - **Cannot tell:** only the name agrees. Say exactly which document would settle it.
4. Give the official source link, and tell the user to record the decision in RedThread. You cannot record it for them.

This is help for a reviewer. The decision is theirs.
