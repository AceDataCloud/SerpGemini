# Google Search by Ace Data Cloud for Gemini CLI

New installations use `gemini extensions install https://github.com/AceDataCloud/SerpMCP`. On an existing installation, run `gemini extensions update google-search-by-ace-data-cloud`, accept the migration release and check for updates again to switch sources. The extension and credential setting names are preserved. For installations pinned to an old tag, install from the new repository URL.

![Google Search](assets/icon.png)

Search Google web, images, or news through Ace Data Cloud with locale controls and source links. Ace Data Cloud maintains this independent integration for Gemini CLI.

[简体中文](readme/README_zh_Hans.md) · [API Keys](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini) · [Current pricing](https://platform.acedata.cloud/models?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini)

## Install and configure

From the source checkout, run `gemini extensions install .`. After a tagged asset is published, install it with `gemini extensions install https://github.com/AceDataCloud/SerpGemini`. The official Gallery discovers eligible public repositories through the `gemini-cli-extension` topic.

Sign in to Ace Data Cloud and create or copy an API Key in [Applications](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=serp-gemini). Allow the intended service endpoints `/serp/google` and check the available balance. During installation, paste the raw Key into **Ace Data Cloud Google Search API Token**. To update it, run `gemini extensions config google-search-by-ace-data-cloud "Ace Data Cloud Google Search API Token"`.

## Use the extension

Run `gemini extensions list` to confirm installation and `gemini mcp list` to check the connection. In Gemini CLI, `/serp-check` reads the service reference without generation or search. If your main Gemini model charges per request, starting a prompt may incur model usage.

Request one web, image, or news lookup and specify any required locale. Each lookup can consume search credits.

Pick the requested search type and pass the exact required `query`. Use supported country and language codes and a page number only when requested. A search incurs service usage even though its tool annotation is read-only. Report the returned titles and clickable source URLs. Do not fetch additional pages or retry a charged request without user direction.

## Tools and source

`serp_list_search_types`, `serp_list_countries`, `serp_list_languages`, `serp_google_search`, `serp_google_images`, `serp_google_news`

The hosted MCP contract lives in [SerpMCP](https://github.com/AceDataCloud/SerpMCP/tree/632d75028fa4a18be98b324a313aff6a932cef14). The product illustration comes from the [published product artwork](https://cdn.acedata.cloud/27e11e555d.png).
