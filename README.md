# Bloomwish

Paste a shared Bloomwish wishlist link into Claude to see the gifts, saved prices and reservation flags. If a friend asked for a particular color or edition, Claude can show the exact product link they saved. The plugin can also help compare listings when you request a search and Claude has web access.

## Get started

1. Enable the Bloomwish plugin in Claude. If prompted, allow the Bloomwish connector. No Bloomwish sign-in, API key or paid Bloomwish subscription is required.
2. Ask the owner for a published wishlist link. Only share it in a conversation where you have permission to disclose the list.
3. Paste the link and ask about gifts. In Claude Code you can also type `/bloomwish:gifts` followed by your link and request.

If you are testing this source locally, start Claude Code with `claude --plugin-dir .` from the plugin root. Use `/mcp` to check the connection.

## Examples

Paste a shared wishlist link with any of these requests.

- “Which gifts are still unreserved? Group them by currency and show their saved prices.”
- “Show the original product links for the priority gifts. Tell me if any have already been reserved.”
- “Before I choose the first item, check its reservation again and show the exact saved product link.”
- “Find this same model in Dubai, including the requested size, color and accessories. Cite the retailer and say if you cannot verify an exact match.”

## What the plugin reads

The read-only connector uses the published wishlist link to fetch the public items in that list. It can check one item again using its ID. It returns saved information, including notes, product links, prices, currencies, priority and reservation status when present. It does not identify gift givers, search accounts, reserve gifts, change lists or take payments. A gift marked as unreserved may still be out of stock at the store.

The connector itself does not visit retailers. For current offers, ask Claude to research the product separately. Store searches use product identifiers and variant details. Keep the original wishlist link and personal notes private.

## Privacy policy

Anyone with a published list link may be able to read its public wishes. Claude receives the link and tool results. The connector processes the link and, for a follow-up, the item identifier or page cursor. It does not need the rest of the conversation. Published fields may contain personal information supplied by the author. Anthropic and any separately enabled search providers process the data they receive under their own terms.

Read the [Bloomwish privacy policy](https://bloomwish.app/privacy-policy/) and [terms of use](https://bloomwish.app/terms-of-use/).

## Help

If the list is unavailable, check the link and ask its owner whether it is still published. If a gift has disappeared, ask Claude to refresh the list. If the server is temporarily unavailable, try again later. For help, visit [Bloomwish support](https://bloomwish.app/support/) or email [hello@bloomwish.app](mailto:hello@bloomwish.app). Do not include private links in issue reports.
