---
name: find-suppliers
description: "Finds a supplier for a product a dropshipping seller already sells or has decided to sell, and links it in DSers so its orders can be placed: products in the user's Shopify, Wix, WooCommerce, or other store that have no supplier yet, a product picture or link, or supplier links the user wants compared. Searches AliExpress, 1688, and Alibaba for the same item, checks it is the same product down to model, size, and pack count, compares cost with shipping to the user's customers, stock, and rating, recommends one, and saves it as the product's supplier after the user agrees. Use when the user asks to find a supplier or the best supplier for a product, which store products have no supplier, to connect or map store products to suppliers, or to compare suppliers for one product. Not for deciding what to sell."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Find suppliers

A store product with no supplier cannot be ordered: DSers has to know which supplier item, and which of its variants, to buy for each variant the store sells. This skill finds that supplier, shows why it is the right one, and saves the link.

## Using DSers

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, stock level, status, or result.
- DSers counts every call against the account's plan: some accounts get only five calls in total, and nothing tells you how many are left. Finding and comparing suppliers for one product takes one to three calls; saving the link takes four more: read the store product's variants, its current mapping, and the chosen supplier product, then save. Make no other calls, send them one at a time, and never read the same supplier product twice. A read that fails with a connection error, not a message from DSers, may be sent once more; the mapping read before a save is required, so retry it before saving.
- A plan limit (`PLAN_RESTRICTION`) does not change within a conversation, so the same call will fail again. When DSers says the account has no plan yet, the user has to connect a store to DSers and then choose a plan there: say so once and stop calling tools until they say it is done. When it says the account's calls are used up, make no more DSers calls: finish the reply with what you have, and tell the user to save the supplier you recommended on the product's Mapping page in DSers, with its link.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything.
- Write to the user in their language. Keep product names and platform data as returned.

## Which case

Decide from the request, and ask only when it fits none of these:

1. A product in the user's store, named or described ("my phone cases", "products with no supplier"): follow **Store products**.
2. A product the user has decided to sell and gives as a picture, a link, or a clear name: follow **A product to sell**.
3. Supplier links the user already has and wants compared: follow **Compare given suppliers**.

If the user is still deciding what to sell, say this skill starts once the product is chosen, and help them choose first.

## Store products

1. **Find the product.** `DSers:list_managed_store_products`: with the mapping status unmapped when the user asks which products have no supplier, or with a keyword from the product's name. For a list, give the count and up to ten products, and ask which to start with. When several products match a name, list them and ask which one. A product the user names that is not in the list may not be in DSers yet: `DSers:search_store_products` finds it in the store, and `DSers:import_store_products_to_dsers` brings it in after the user agrees.
2. **Look-alikes by image.** `DSers:search_ai_mapping_candidates` for the product, with `ship_to` set to the country most of the user's customers are in. If the user has not said, leave the default, the United States, and label every shipping figure as to the United States.
3. **Search when no look-alike is the same product.** `DSers:search_supplier_products` with `image_url` set to the store product's main image from step 1 and the same `ship_to`; leave the platform unset so every platform DSers searches is included. If that finds none either, search once more with a short keyword: the brand, category, and model from the title. After these three, say that no candidate is the same product and show the closest ones as look-alikes, with what differs.
4. **Same product.** A candidate is the same product only when nothing in its title, options, or details differs from the store product on what matters (model, material, function, size or capacity, pieces per pack, plug or voltage) and something confirms it: the model or brand in the title, or the image search rates it a close match. Pack count, size, capacity, and plug or voltage must be written on the candidate the same way as on the store product; a similar picture does not confirm them. Colour, price, stock, or where it ships from confirm nothing. A candidate that fails this is a look-alike: say what differs.
5. **Compare and recommend.** Follow **Comparing** below. If the product already has a supplier, add it as a row marked current, so the user sees what changes.
6. **Link it**, when the user wants to save one:
   - Read the store product's variants with `DSers:get_managed_store_product`, its current mapping with `DSers:get_store_product_mapping`, and the chosen supplier product with `DSers:get_supplier_product`.
   - Match every store variant to exactly one supplier variant by its option values, following [references/matching-variants.md](references/matching-variants.md). Pick the mapping type with [references/mapping-types.md](references/mapping-types.md): Basic, one supplier, unless the user needs suppliers by country or bundle quantities.
   - Preview one table: store variant, supplier variant with its ID and cost, and the Ships From value you picked when there is a choice. Mark a row "to confirm" with the supplier variants that could fit when the match is unclear, and "no match" when nothing fits. Ask about those rows in the same reply.
   - After the user agrees, save once with `DSers:apply_product_mapping`, using the variant IDs from the preview. Report what the response says was saved and which variants were left out and why. Read the mapping again only if the response does not show what was saved.
   - Do not start AI Mapping (`DSers:start_ai_product_mapping`): it spends the seller's AI Credits.
7. **After saving.** New orders for the linked variants go to this supplier; orders already waiting change only as [references/mapping-types.md](references/mapping-types.md) describes. Offer the next product without a supplier.

## A product to sell

1. **Search.** `DSers:search_supplier_products` with `ship_to` set to the user's customers' country (ask if you do not know it, in the same reply as anything else). A picture: search with `image_url` only, and if nothing comes back say so instead of guessing a keyword. A clear name: search with a short keyword. A link to a listing on another marketplace: ask for its picture or exact name, since the link itself cannot be searched.
2. **Same product and compare.** Apply step 4 of **Store products** against the product the user described, then **Comparing**.
3. **Next.** Offer to add the recommended product to the user's DSers Import List with `DSers:create_pre_publish_products`, after they agree. Publishing it to the store is a separate step.

## Compare given suppliers

1. Read all the links in one `DSers:batch_get_supplier_products` call, with the customers' country. Call `DSers:batch_quote_supplier_freight` only when shipping to that country is missing from the results.
2. Check they are the same product as each other (step 4 of **Store products**), then follow **Comparing**.

## Comparing

- Rank in this order: the same product; then any hard condition the user set (platform, highest price, ships from or to a country); then the user's preferences in the order they gave. A candidate that breaks a hard condition is out; one the data cannot check is marked unconfirmed. Do not loosen a condition to find more results.
- When the user set no preference, recommend by this default and say it is the default: the same product, in stock, lowest product cost plus shipping to the customers' country. When the cheapest is out of stock for some variants, recommend it with a second supplier on the same platform that has those variants as a backup. On a tie, the higher rating wins, then more orders.
- Show one table: candidate, platform, variant price with its pack size and currency, shipping cost and the longest delivery days to the country, stock, rating, how many of the store's variants it covers. Below it, one line per main candidate on what it does better ("B ships faster; A costs less").
- Compare prices only between variants with the same specification, pack size, unit, and currency. A product's lowest price is not its price per piece. Compare shipping only for the same country and variant.
- Product cost does not include shipping. An empty shipping quote means the shipping was not quoted; it does not mean shipping costs nothing, or that the item cannot ship. A quantity-one quote says nothing about minimum order.
- Compare supplier cost with the store's selling price only in the same currency; otherwise show both amounts with their currencies and say no margin.
- Write "not returned" for any field the tools did not return. The order of results is not a ranking, and do not make up scores or weights.
- Product ratings and order counts belong to the supplier's product, not to the supplier; say which you are showing.

## References

- [references/matching-variants.md](references/matching-variants.md): pairing store and supplier options, and which value pairs are the same, different, or need the user.
- [references/mapping-types.md](references/mapping-types.md): Basic and Advanced mapping, backup suppliers, country rules, bundles, and how a change reaches orders.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores, and currencies.
