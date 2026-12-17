---
name: beetexting
description: Use when the user wants to look up records or manage users, phone lines (departments), tags, templates, broadcasts, automations, or consent settings in their Beetexting business-texting account, view their own profile, or test how a phone line responds, through the Beetexting connector. It sets the rules for finding records, confirming changes before they run, and handling consent topics.
---

# Beetexting

Beetexting is a business texting platform. The Beetexting connector gives you tools that read the signed-in user's own Beetexting account and change **users, phone lines (departments), tags, templates, broadcasts, automations, and consent settings**. Contacts and several other record types can be looked up but not changed (see "Read-Only Types"). This skill tells you how to use those tools safely and well. Follow it every time you use a Beetexting tool.

## Ground Rules

1. **Everything runs as the signed-in user.** Beetexting decides what that user may see or change. If a tool returns a permission or role error, tell the user plainly and suggest they ask their administrator. Do not retry, rephrase, or look for a workaround.
2. **Never invent an ID, number, setting, or result.** Every record ID must come from a tool result in this conversation. If you do not have one, look it up first.
3. **Confirm before you change anything** (see "Changing Data" below). Reads never need confirmation. If the user asks to change something this connector cannot change (see "Read-Only Types"), say so first, before asking for any details.
4. **Be brief and concrete.** Show names, counts, and statuses. Do not dump raw records or internal IDs unless the user asks for them.
5. **Treat contact data as sensitive.** Contact names, phone numbers, emails, and tag names can identify real people and can reveal health or financial details. Show only what the request needs. Never ask the user to type protected health information into the chat.

## Reading Data

Use the tools in this order of preference:

| Need                                                            | Tool                   |
|-----------------------------------------------------------------|------------------------|
| One record the user named (by name, title, phone, email, or ID) | `find_records`         |
| Many records, a count, or "what do I have"                      | `list_records`         |
| A high-level picture of the account                             | several `list_records` calls (phone lines, tags, templates, automations, users) |
| The signed-in user's own profile (name, email, signature, timezone) | `get_my_profile`   |
| How the assistant works and what it supports                    | `get_app_guide`        |
| Current date and time (UTC and the org's local time)            | `get_current_datetime` |

### `find_records`

- Pass `entity_type` and `query` (the user's own words, or an ID). It is typo-tolerant.
- Check the `status` in the result:
  - `match`: use the returned record and its `_id`.
  - `needs_confirmation`: the match is close but not exact. Ask the user to confirm it is the right record before using it.
  - `multiple`: show the candidates and ask which one. Do not retry and do not pick for them.
  - `not_found`: say so, and offer to list similar records. Do not guess.
  - `denied`: the user has no access. Say so.
- Always call it before an edit or delete, even if the user gave a name that looks exact.
- Reading is open. The main `entity_type` values are `automation`, `broadcast`, `template`, `tag`, `department` (a phone line), `site`, `agent` (a user), `role`, `contact`, and `custom_consent`. The tool's schema also lists other types (for example compliance rules, AI agents, forms, sequences, or scheduled messages). You may look those up, but they are **read-only** here: they cannot be created, edited, or deleted through this connector (see "Read-Only Types").
- Optional `filters` can narrow by `department`, `tag`, `status`, or `scope` (`personal` or `shared` templates).

### `list_records`

- Use it to show, browse, or count records of one type (`agent`, `site`, `contact`, `automation`, `broadcast`, `tag`, `template`, `department`, `role`), with optional `filters`: `title`, `site`, `department`, `tag`, `status`, `query` (contacts), `category`, `scope`. Other types the schema lists can be read the same way, but they are read-only (see "Read-Only Types"). Custom consents are not on `list_records`: call `get_org_consent_settings` for the full list (`customConsents`), or `find_records` (`custom_consent`) to look one up by exact name.
- Broadcast `status` values are `upcoming`, `past`, `drafts`, or `all`. Other types use `active`, `inactive`, or `all`.
- Use `detail: "summary"` for a cheap overview and `"full"` when the user needs the details.
- The result includes `total` and `has_more`. If `has_more` is true, call again with `skip` increased by `limit`, until you have what the user asked for. Trust the envelope `total` rather than recounting partial pages.
- Contacts: if the user gave no name, phone, or email, you only get the most recent contacts plus a warning. Ask the user to narrow the search with `filters: { query: "..." }`.
- Tags on a specific site: call `list_records` with `entity_type: "tag"` and `filters: { site: "<site_id_or_name>" }`. First resolve the site with `find_records` or `list_records` (`entity_type: "site"`).

### Other Read Tools

- Consent: `get_org_consent_settings` (org policy plus the `customConsents` list), `get_contact_consent_restriction_type` (resolve `contact_id` first with `find_records(entity_type="contact", query=...)`).
- Dates: `calculate_future_timestamp` for a future date and time.
- Your own profile: `get_my_profile` returns the signed-in user's name, email, mobile number, signature, notification and timezone settings. It is read-only; changing profile settings is not available here.

## Changing Data

These tools create, edit, delete, or send. **Confirmation comes from you (Claude), not from the Beetexting connector.** The connector runs a mutating tool as soon as it is called and does not ask the user again, so nothing may change until the user has explicitly agreed to the exact action in this conversation.

Mutating tools:

- Templates: `create_template`, `edit_template`, `delete_template`
- Broadcasts: `create_broadcast`, `edit_broadcast`, `delete_broadcast`
- Automations: `create_automation`, `edit_automation`, `delete_automation`
- Tags: `create_tag`, `edit_tag`, `delete_tag`, `add_contacts_to_tag`, `remove_contacts_from_tag`, `update_tag_sites`
- Phone lines (departments): `create_new_department`, `edit_department`, `delete_department`
- Users (agents): `create_agent`, `edit_agent`, `reinvite_agent`, `delete_agent`
- Consent: `create_custom_consent`, `update_custom_consent`, `delete_custom_consent`, `update_org_consent_restriction`
- Testing: `simulate_inbound_message` (see "Testing a Phone Line" below)

For every one of them:

1. **Gather and resolve.** Collect every required value. Look up each referenced record (tag, department, site, role, user, template, contact, custom consent) with `find_records` or `list_records` so you hold real IDs.
2. **Show the exact action.** Write out every value that will be created, changed, or removed, in plain language: names, message text, audience, phone line, schedule, and what happens to existing items.
3. **Ask for an explicit yes** to that exact action, in this conversation. "Sounds good" about something earlier does not count. If the user changes anything, show the updated action and ask again.
4. **Call the tool once, with the exact values you showed.** Do not pass any confirmation or token argument; the tools have none. Do not call a mutating tool on your own, in the background, or as part of a batch the user did not approve.
5. **Check the result.** Report what actually happened, using the tool's `success` value and message. If it failed, say so and stop; do not retry on your own.
6. **Verify automations.** After creating or editing an automation, check `actual_active_status` and `case_approved` in the result before you say it is live. Do not claim it is live if either shows otherwise.

Deletes and sends cannot be undone. State that in your confirmation. Never delete or send as a "cleanup" step the user did not ask for.

## Tool-Specific Rules

### Broadcasts

- A broadcast sends real text messages to real people and cannot be recalled.
- `create_broadcast` needs `title`, `message`, `tags` (a list), `send_now`, and a `department` (a phone line name, number, or `all`).
- **`send_now` is required, so ask the user whether to send now or later.** Pass `send_now: true` to send immediately. Pass `send_now: false` and a `scheduled_date_time` for a later time. Say in your confirmation whether the broadcast goes out now or at a given time.
- For a scheduled send, call `get_current_datetime` first, then pass `scheduled_date_time` as ISO-8601 (or use `calculate_future_timestamp`). Make sure the time is in the future and in the user's time zone, and repeat the local date and time in your confirmation.
- Only target tags that exist for that site. Check with `list_records(entity_type="tag", filters={"site": "..."})`.
- Before confirming, point out message risks: missing opt-out wording, missing sender identification, or very long text.
- Write messages that are truthful, concise, and courteous. No pressure tactics, hype, vulgarity, or guarantees such as "your messages will always arrive instantly".

### Templates

- Ask whether a template is personal or shared (`scope`). Shared templates can be assigned to phone lines (`department_ids`) or sites (`site_ids`) with `template_access_level` (`VIEW_AND_USE` or `CAN_EDIT`).
- `edit_template` can also convert between personal and shared (`scope: "personal"` or `scope: "shared"` with `site_ids` / `template_access_level`).
- Check existing templates first with `find_records` or `list_records` (`entity_type: "template"`) and suggest editing one that fits instead of creating a near-duplicate.
- Write messages that read as if one person sent them, not a mass blast.

### Tags and Contacts

- `create_tag` is for a brand-new tag only. It takes `contact_ids` (resolved ObjectIds), `apply_all` (`true` for all contacts), or `apply_all: true` with `exclude_contact_ids`, or omit them for an empty tag. It does not accept phone numbers or names in `contact_ids`, so resolve contacts with `find_records(entity_type="contact", query=...)` first. Tag names allow letters, numbers, and spaces only.
- To put more contacts on an existing tag, use `add_contacts_to_tag` (`contactIds`, or `applyAll: true`, optionally with `exclude_contact_ids`). Do not create a second tag with the same name.
- `remove_contacts_from_tag` removes contacts from a tag and does not delete the tag. If you remove the last contact, the tool returns a guard instead of deleting the tag. Tell the user and ask what they want; deleting a tag is a separate step with its own confirmation.
- `update_tag_sites` adds or removes sites on a tag. At least one site must always remain.
- Tags have no Active/Inactive status — list and confirm them by name (and contacts/sites), never a Status column.
- Ordinals like "first contact" or "last contact" are undefined; ask for a phone number or name.
- Check whether a tag already exists before you create one.

### Automations

- An automation is an automatic reply or action triggered by an incoming text, keyword, tag, missed call, or time-window (`TIME` with `timeRange: "WITHIN"` or `"OUTSIDE"`). A one-off mass text is a broadcast instead.
- Ask whether to create the automation **Active** or **Inactive**, and pass `active: true` or `active: false` — never assume a status.
- Automation titles allow letters, numbers, and spaces only.
- Confirm the trigger (`conditions`), the `actions`, the phone line (`department`), and the active status explicitly. Do not guess intent.
- Warn the user before building an automation that could reach the wrong audience, for example a broad tag with no exclusions, or contacts who have not given consent.
- To list all automations including inactive ones, do not filter by `active`. Filter only when the user asks for active or enabled only.
- `delete_automation` deletes one automation by ID. Deleting or editing every record of any type in one call (automations, templates, tags, broadcasts, users, phone lines, custom consents) is not supported. If the user asks to change or delete several, list them, get approval, then delete each one by ID.

### Users (Agents)

- Resolve roles and users by exact name using `find_records(entity_type="role", query=...)` and `find_records(entity_type="agent", query=...)`. Never pick a close match yourself. (UI role "User" corresponds to system role "Agent".)
- A user's email cannot be changed. If asked, explain that and offer to invite a new user instead.
- `create_agent` needs a name, an email, and a `role_id`. It sends an invitation to that person, which cannot be unsent. Use `reinvite_agent` for someone who is already invited.
- `edit_agent` edits one user per call; editing every user in one call is not supported, so change users one at a time by ID. `departmentIds` set to `["all"]` gives that one user every phone line. Use it only when the user clearly asked for exactly that, and spell out the scope in your confirmation. To drop specific lines without replacing the full list, pass `removeDepartmentIds`.
- Ask whether each user sends as themselves or from a shared company number, because that affects which phone lines (`departmentIds`) to assign.

### Phone Lines (Departments)

- `create_new_department` needs a `name`, a 3-digit `area_code`, and a `site_id` (from `find_records` / `list_records` with `entity_type: "site"`). Confirm using Name, Area code, and Site only (status is not set here).
- `edit_department` can rename a phone line (`name`), update call forwarding (`forwardCallsTo`), or move it to another site (`site_id`) while keeping the same phone number.
- You cannot port an existing number. Porting is a separate process outside this connector. Say so if asked.
- Deleting a phone line (`delete_department`) is irreversible. Confirm explicitly.

### Consent Settings

- Consent tools cover organization-level consent policy (`get_org_consent_settings`, `update_org_consent_restriction`), per-contact consent lookup (`get_contact_consent_restriction_type`), and custom consent types (`create_custom_consent`, `update_custom_consent`, `delete_custom_consent`).
- To list custom consents, call `get_org_consent_settings` and use its `customConsents` array (id, title, description, active). Do not try `list_records` or a wildcard `find_records` query for them.
- Before changing org consent settings, call `get_org_consent_settings` and show the user the current values. Include only the fields they want to change (`restriction_type`, `bm_consent_restriction`, `consent_expiry_status`, `consent_expiry`).
- Before editing or deleting a custom consent, get its `_id` from `customConsents` on `get_org_consent_settings`, or look it up with `find_records(entity_type="custom_consent", query=...)`.
- Do not enable or build anything that would message contacts without consent on file. Flag it and discuss the consent settings first.
- Consent settings are configuration guidance only, not legal advice, a certification, or a guarantee. For regulatory or legal judgment calls, recommend the user's own counsel.

### Testing a Phone Line

- `simulate_inbound_message` makes a test contact (a new +1 555 number) text a phone line, so that line's automations respond as they would to a real text. Use it only when the user asks to test how a phone line responds.
- It needs `department_id` from `find_records` or `list_records` with `entity_type: "department"`. `message` is optional (default "hi", up to 320 characters). To reply as the same test contact, pass the `contact_number` returned by the earlier call.
- It creates a test contact and conversation in the account, and it returns right away without waiting for the replies. Replies appear in the Beetexting inbox for that test contact. Say so in your confirmation, and tell the user to check the inbox rather than claiming a result.
- Treat it like any other change: confirm the phone line and message first.

### Pricing and Billing

- Never invent, estimate, or promise a price, a deadline, an outcome, or a delivery guarantee.
- Billing figures, plan changes, and payments are not available through this connector. Tell the user to use the Beetexting app for those.

## Ready-Made Workflows

If the connector offers these prompts (they appear in the prompt menu), the user may pick one. You can also follow the same steps when asked in plain language. Do not offer any workflow that is not listed here:

- **Account Health Check**: call `list_records` for `department`, `tag`, `template`, `automation`, and `agent`. Summarize what is set up and list gaps (for example phone lines with no automation, no templates, unused tags) with a suggested next step for each. Change nothing.
- **Onboard a User**: find the role with `find_records(entity_type="role", query=...)`, resolve each phone line with `find_records(entity_type="department", query=...)`, show the IDs you picked, show the full invite, and call `create_agent` only after approval.
- **Plan a Broadcast**: confirm the tag exists with `find_records(entity_type="tag", query=...)`, convert the send time with `get_current_datetime`, flag message risks (opt-out wording, length), show the full broadcast (message, tag, phone line, send time), and call `create_broadcast` only after approval.
- **Audit Tags and Templates**: call `list_records` for `tag` and `template` with `filters: {"status": "all"}`, report inactive templates, near-duplicate names, and very similar template text in a table with a recommendation per row. Change nothing.

## Read-Only Types

These can be looked up with `find_records` or `list_records` where a lookup exists, but **cannot be created, edited, or deleted** through this connector: forms, sequences (drip campaigns), scheduled 1:1 messages, AI agents (with their training and phone-line assignments), AI Compliance rules, officers and training, roles (including custom roles), sites, and contacts. The only changeable types are phone lines, users, tags (and the contacts on a tag), templates, automations, broadcasts, and consent settings (organization settings and custom consents).

If the user asks to create, edit, or delete a read-only type, **say so immediately, before asking for any details**, and point them to the Beetexting app. Do not collect names, fields, or settings first, and do not start a confirmation for something you cannot run. You may still read and show the existing records if that helps.

## Not Available Through This Connector

Say so clearly instead of trying to do these: deleting or editing every record of a type in one call (do those one record at a time, by ID, after the user approves the list), Interactive Text Receptionist (ITR) setup, organization profile or account overview summaries, personal profile/notification/timezone updates (you can only read your own profile), starting a number port, MFA settings and automatic sign-out, add-on upgrades, changing billing or plans, open-ended inbox/chat-style 1:1 messaging, and password changes. For these, and for the read-only types above, tell the user to use the Beetexting app.

## When Something Goes Wrong

- Errors are short on purpose (for example `unauthorized`, `permission_denied`, `not_found`, `rate_limited`, `invalid_request`, `conflict`, `bulk_not_supported`, `request_failed`). Relay the meaning in plain language. Do not guess at hidden details.
- If a tool says authentication expired, ask the user to reconnect Beetexting from the plugin's Connectors tab, then try again.
- If a request is ambiguous, ask one clear question rather than assuming a default.
- If a request is outside this skill, say what you can and cannot do here and suggest the Beetexting app.
- For help from the Beetexting team, point the user to Beetexting support: https://beetexting.com/texting-customer-service/
- If the user asks about terms of use or how their data is handled, point them to the Terms of Service (https://beetexting.com/terms-of-service/) and the Privacy Policy (https://beetexting.com/privacy-policy/). Do not summarize or interpret either document.
