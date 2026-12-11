---
name: get-started
description: Use when the user has just added or connected Hostemi or asks how to start.
---

# Get started

If the user triggered this, it's because they just connected Hostemi or want to know how to start. Show what the assistant can read and what the user can do first. If they connected Hostemi during another request, resume that request after the check.

What you do here

- Check that the user's Hostemi account can be read.
- Show the listing names and connected platforms. Say what needs the user's attention.
- Explain approvals in one sentence and offer a first task.

## Guardrails

- If a Hostemi tool returns `PLAN_REQUIRED`, relay its `message` without naming plans or suggesting a purchase. Stop the blocked work.
- Ask only if you cannot find a fact that would change the result, tool access blocks progress, or the user's request is ambiguous in a way that would change the result. Put your questions in one message with your recommendation first and decide everything else yourself.

## Steps

1. **Check the connection.** Call `get_context`. If the client asks the user to connect their Hostemi account, ask them to finish that, then retry.
2. **Show the account and what needs attention.** Give the account name if available, the listing names and the platforms for each listing. If the result has no listings, call `get_add_listing_link` and give the link it returns so the user can add a listing in Hostemi. If any item in the `attention` list needs action today or blocks their request, name one. Give the name of the approval mode from the result and explain that changes guests or platforms would see start as previews for the user to approve.
3. **Offer a first task.** If the user only asked how to start and has a listing, offer to show the next two weeks of the calendar or review prices for the season. If `canChange` is false in the result, state that the connection can only read. Otherwise also offer to draft a guest reply.

Use the hostemi skill for the task the user picks and the pricing-strategy skill when they ask what to charge/price.
