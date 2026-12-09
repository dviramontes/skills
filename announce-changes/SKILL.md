---
name: announce-changes
description: Draft a team-readable announcement of a product change for Slack, a changes channel, or another destination. Use when the user asks to announce, summarize, or write up changes, a PR, or a feature, or says "what do we post for this" or "write the announcement". Produces a draft only; never publishes it.
---

# Announce Changes

Turn code changes into a post the whole team can read, including people who never see the code. The reader wants to know what's different for customers, so they can answer questions and spot problems.

## Gather the facts

Use what's already in the conversation first. Otherwise, read the PR using the repository's available tooling. For GitHub:

```bash
gh pr view <number> --json title,body,state,mergedAt,url
gh pr diff <number>
```

With no PR named, use the current branch's PR if one exists. Otherwise inspect the relevant local diff or commits. If the intended change is still unclear, ask which change to announce rather than guessing.

- Verify behavior against the diff, tests, or the user's own words. PR text can be stale.
- Compare with the old code before calling behavior new. Identify who is affected, what changed, and why it matters.
- Verify availability separately. A merge doesn't establish deployment or rollout.

## Write the post

Follow any announcement conventions supplied by the user or repository. Otherwise, start with 📣 and name the product or affected area in the headline. Use a product hashtag only when the user or existing examples establish one; do not invent a product, channel, or hashtag.

Pick the shape that fits the size of the change:

- **One small change:** a headline, then one bullet or a short paragraph.
- **Several related changes:** a headline naming the area. Give each change one bullet: a topic emoji, a short title, an em dash, then what changed and why it helps.

Say what's different, then why it's useful or what limit a customer would run into. Keep each change to a sentence or two, and leave out anything the team wouldn't repeat to a customer. For internal tools or developer-facing changes, use the actual audience rather than forcing a customer-facing benefit.

- Put on-screen labels and email fields in backticks, such as `Add service` or `Reply-To`. Mention a technical detail only when it explains what people will see.
- Leave out internal code names, tables, feature flags, and PR or ticket numbers unless the intended audience needs them. Also leave out test coverage and implementation edge cases like races or forged requests.
- Write plainly and don't oversell. Avoid words like "seamless" or "excited".
- Credit whoever flagged it, or mention planned follow-ups, only when the user or the PR says so. Never invent either one.
- Do not include secrets, private customer information, or internal-only details in a public-facing draft.

## Hand it over

Put the post in a fenced code block so it pastes cleanly. Write it in plain, full sentences, whatever style the rest of the conversation uses. Adapt formatting to the requested destination; default to Slack-friendly plain text.

Never post it to Slack or anywhere else. The user posts it themselves.

If the PR isn't merged, say so in one line above the draft, so the user can hold the post until it ships. If release status is unknown, say that rather than implying it has shipped. If a fact in the post couldn't be confirmed, name it below the draft. If the change looks like it broke something, raise that below the draft too, so the user can decide what to do before announcing it.

## Examples

These illustrative examples show tone and shape, not facts to reuse. Prefer the user's own examples when available.

**Several related changes:**

```text
📣 Updates to supplier messaging

• 👥 Contacts added from replies — When a supplier replies, contacts in the `To` and `CC` fields now join the conversation automatically, so teams don't need to add them manually. People who have unsubscribed stay off the chat.
• 🔗 Clickable links in chat — Links in chat messages are now clickable, so users no longer have to copy and paste URLs.
• 🖼️ Images in the original email view — The original email view now shows inline images and attachments. The chat itself still leaves these images out to keep conversations easy to read.
```

**One change, as a bullet:**

```text
📣 Clearer setup for location-based services

• 📍 Add a location first — If a supplier has no location yet, services that need one now show a link to add a location instead of the `Add service` button. This makes the next setup step clear.
```

**One change, as a short note:**

```text
📣 More focused booking notifications

Booking emails now go to the trip team and people in the conversation instead of everyone at the company. People who turned off email notifications won't receive them either.
```
