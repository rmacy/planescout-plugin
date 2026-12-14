# PlaneScout

<img src="assets/planescout.png" width="84" align="right" alt="">

Search [PlaneScout](https://planescout.com/) for aircraft and aviation parts.
Compare asking prices, airframe hours, engine hours, equipment and locations.
Each result links to a listing. Prices are asking prices in USD. A sale can be pending.

**[Try a search in chat](https://planescout.com/ai)** or add one of the following Streamable HTTP servers:

- **Search only:** `https://www.planescout.com/mcp/search`. No account or API key required.
- **Search and account tools:** `https://planescout.com/mcp`. You can search before you sign in.
  ChatGPT, Codex, Claude and Claude Code support PlaneScout account access.

## What to ask

- “Find five Cessna 172s on PlaneScout up to $150,000. Exclude shares and link each listing.”
- “Compare the airframe hours and engine hours since overhaul for those aircraft.”
- “Show only listings within 300 miles of ZIP code 67202. Put the closest first.”
- “Find Garmin GTN 750 avionics for sale with a listed price.”

`search_listings` applies filters and groups matching offers for the same aircraft.
Use `search` for a keyword search and `fetch` to get public facts for a listing ID.
Results change as the index updates. Check the source listing for the current price and availability.

## Install

**ChatGPT and Claude:** Follow the [connection guide](https://planescout.com/ai).

**Codex:**

```sh
codex mcp add planescout --url https://planescout.com/mcp
```

**Claude Code:**

```sh
claude plugin marketplace add rmacy/planescout-plugin
claude plugin install planescout@planescout
```

**Antigravity CLI:** Use the public search tools.

```sh
agy plugin install https://github.com/rmacy/planescout-plugin
```

**Gemini CLI:** Use the public search tools.

```sh
gemini extensions install https://github.com/rmacy/planescout-plugin
```

## Privacy and account access

The chat app sends the tool arguments to PlaneScout. PlaneScout returns matching results to the app.
For account tools, sign in on PlaneScout and review the permissions. Keep passwords and tokens out of chat.

You can read or change your watch list, save a private listing draft, and publish a complete chat draft.
Publication makes the listing public on PlaneScout and in its feeds.
To add a photo or edit the draft, open the edit link. After an edit, publish on the website.

To stop account access, open [Connected chat apps](https://planescout.com/oauth/connections) and select **Disconnect**.
Access also ends when the original sign-in session ends.

[Get help](https://github.com/rmacy/planescout-plugin/issues) · [Privacy Policy](https://planescout.com/privacy) · [Terms of Use](https://planescout.com/terms)
