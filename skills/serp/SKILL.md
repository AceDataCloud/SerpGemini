---
name: serp
description: "Search Google web, images, or news through Ace Data Cloud with locale controls and source links."
---

# Google Search by Ace Data Cloud

Use `serp_list_search_types` to inspect reference data. Pick the requested search type and pass the exact required `query`. Use supported country and language codes and a page number only when requested. A search incurs service usage even though its tool annotation is read-only. Report the returned titles and clickable source URLs. Do not fetch additional pages or retry a charged request without user direction.

Before a request that spends service credits, use the user's existing authorization and review current price. Use the native sensitive setting `Ace Data Cloud Google Search API Token` for API Keys and keep credentials out of prompts and logs.

Do not repeat or widen a search automatically. Keep the requested type, term, and locale in the answer and cite returned sources.
