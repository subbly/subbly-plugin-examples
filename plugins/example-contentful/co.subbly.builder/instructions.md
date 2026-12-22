Contentful tools:

- Call `subbly.example_contentful__contentful__get_initial_context({})` once per chat, before the first other Contentful tool. It takes no parameters.
- Find entries with `search_entries` or `semantic_search`.
- Entries stay drafts until published. Publish when the user asks for the change to go live.
- When the Contentful tools are missing, ask the user to connect Contentful again on the plugin page.
