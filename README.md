# CRM lead scoring (n8n + Supabase)

A webhook receives a lead, validates it, updates or creates the contact in Supabase, scores it from 0 to 100 and stores a notification for hot and warm leads.

![flow](flow.png)

## Import

1. In n8n: Workflows, then Import from File, and pick the JSON.
2. Add your own credentials to the nodes. None are included.
3. Replace the example values (email address, table IDs, URLs) with yours.
4. Test with sample data before you activate it.

## Tables

`crm_contacts`: id, email, name, phone, company, source, message, lead_score, status

`crm_notifications`: contact_id, priority, message

## Note

The webhook has no authentication. Add one before using it for real.
