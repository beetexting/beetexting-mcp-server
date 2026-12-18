# Beetexting

The Beetexting plugin connects Claude to your Beetexting account. Once connected, you can ask Claude in plain language to manage users and phone lines, tags, templates, broadcasts, automations, and consent settings, and to look up your contacts and other account records. Claude uses the Beetexting connector to do this on your behalf, and actions that change data run under the permissions of the account you sign in with.

Before anything is created, changed, deleted, or sent, Claude shows you exactly what will happen and waits for your yes. Deletes and sent messages cannot be undone, so Claude says so when it asks.

## Use It

1. Add the plugin in Claude.
2. Open the plugin's Connectors tab and connect Beetexting. Sign in with your Beetexting account when asked.
3. Ask Claude what you need in plain language, for example "Show me my broadcasts" or "Create a tag called New Leads".
4. Or use a slash command for one area : `/beetexting:user`, `/beetexting:numbers`, `/beetexting:tags`, `/beetexting:templates`, `/beetexting:broadcasts`, `/beetexting:automations`, `/beetexting:consent`, `/beetexting:account-lookup` (or `/beetexting:beetexting` for the full skill).

## Data

When you make a request, Claude sends the details needed for that request to Beetexting through the connector. This can include search terms, record names, and message or template text that you ask Claude to use. Beetexting returns the matching account data to Claude so it can answer you. The plugin itself stores nothing; it only provides the connection settings that point Claude at Beetexting. For how Beetexting handles your information, see the [Privacy Policy](https://beetexting.com/privacy-policy/).

## Terms and Support

- [Terms of Service](https://beetexting.com/terms-of-service/)
- [Privacy Policy](https://beetexting.com/privacy-policy/)
- [Support](https://beetexting.com/texting-customer-service/)
