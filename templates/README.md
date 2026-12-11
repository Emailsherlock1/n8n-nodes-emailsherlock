# n8n workflow templates

Reference workflow templates for the EmailSherlock node, kept here for
provenance (n8n's verified-node review wants template changes visible on
GitHub). The templates themselves are submitted to the n8n template gallery
through the [Creator Portal](https://n8n.io/creators/), not shipped in the npm
package.

## list-cleaning-verify-batch.json

A list-cleaning starter: verify a batch of addresses in one synchronous call,
then split them into safe-to-send and review-first.

**Flow:** Manual Trigger to Verify Batch to an IF on `result == valid`, with one
output for valid addresses and one for everything else.

It uses the `es_test_` sandbox addresses (`valid@`, `invalid@`, `disposable@`,
`role@`, `catch-all@`, `unknown@` at `example.com`), so it runs the same way for
anyone who imports it, with no credits spent.

### Gallery copy (as submitted in the Creator Portal)

The portal asks for structured fields, not one free-text description.

**Title:** Clean email lists with EmailSherlock before sending campaigns

**Quick overview:** This workflow verifies a list of email addresses in a single
EmailSherlock batch, then separates results into addresses marked valid versus
those that should be reviewed before sending.

**How it works:**

1. Starts when you manually run the workflow.
2. Sends the provided email list to EmailSherlock using a batch verification request.
3. Checks each verification result and routes emails with the result "valid" to a safe-to-send path.
4. Routes all other results (for example invalid, disposable, role-based, catch-all, or unknown) to a review-before-sending path.

**Setup:**

1. Create a free API key at [hostsherlock.com/api](https://www.hostsherlock.com/api). Start with a sandbox key (`es_test_`): the sample addresses then return fixed results and no credits are spent.
2. Add an EmailSherlock API credential on the Verify Batch node and paste the key. Switch to an `es_live_` key when you run real addresses.
3. Replace the sample list with your own addresses, or map them from an earlier node (a spreadsheet read, a CRM export, a form submission).
4. Replace the two placeholder steps at the end with your sending step and your review list.

**Requirements:**

- An EmailSherlock account with an API key. The free tier covers 100 verifications a month.
- The EmailSherlock community node (verified, installs from the canvas on n8n Cloud).

**Customization:**

- Swap the IF for a Switch on `result` to get separate lanes for disposable, role, catch-all, and unknown.
- Read the list from Google Sheets, Airtable, or your CRM instead of the fixed sample.

**Additional info:** The sample addresses use the reserved example.com domain
(RFC 2606) and belong to no real person. With a sandbox key each local part
returns a fixed result (valid, invalid, disposable, role, catch-all, unknown),
so every branch of the workflow runs the same way for anyone who imports it.

### Submission checklist

1. Import `list-cleaning-verify-batch.json` into your own n8n, attach an
   `es_test_` credential, and run it once to confirm the split works.
2. Sign in to the Creator Portal with the same account that owns the verified
   node, create a new template, paste the workflow, and use the title and
   description above.
3. After it goes live, the template appears on the node's integration page on
   n8n.io. Note the gallery URL on EM-990.
