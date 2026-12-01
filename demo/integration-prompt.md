# Build with Google Docs

Connect a test Google account with access to Google Docs. Use a fictional vendor request and keep the output private.

```text
Build a Noca flow named Vendor Intake Summary. Start when a vendor intake form is submitted with company name, request owner, and review notes. Validate the required fields. Use the connected Google Docs connector to create a document titled “Vendor review — <company name>” and insert those three fields as labeled sections. Return the new Google Docs link to the reviewer. If a connector action fails, report the failed step and do not mark the request complete. Do not share the document publicly. Test with a fictional submission and confirm that the document contains all three fields and opens for the reviewer.
```
