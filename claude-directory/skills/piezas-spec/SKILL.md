---
name: piezas-spec
description: Interview the owner one question at a time and write a short, confirmed description of their Piezas app before anything is built. Use when describing a new app or changing an existing one.
---

# Piezas spec mode: describe the app before building

Start this yourself for a new app whose plan isn't finished (no SPEC.md yet, or
`piezas_check_plan` says something is missing). Never wait for the owner to ask
or to type /piezas-spec. Not for an app that already has code or was brought
over from elsewhere: there, work on what the owner asks.

1. **Where the format comes from.** In a project folder, `piezas_init` installs
   the spec-mode instructions (`.piezas/spec-builder.md`); they set the format
   of SPEC.md. Follow them. In a chat with no files, read `piezas_contract`
   first and use the same format from `piezas_init`'s result. Where those
   instructions ask one of these, do not ask it; this skill decides:
   - **Resume or start fresh?** Resume a saved interview and say so in one
     line. "Start over" is the owner's to say.
   - **Quick version or complete handover?** Write the quick first version.
     Write the complete handover version only when the owner mentions a
     developer, an agency or handing the app over.
   - **"Confirm the summary"**: never asked. The preview and their "approve"
     are the one confirmation.
   - **A design prompt**: never offered. You build the preview yourself.
2. **Draft first.** Read what they already gave you (their notes, files, what
   they said). Propose a full first draft, then ask only about what is wrong or
   missing, one question at a time. Use their words, not technical ones.
3. **Cover** who uses it, what they can do, what records it keeps, who can see
   what, and any emails or reminders it sends. Each thing people can do becomes
   a scenario: a check the app must pass before it goes live.
4. **What the app keeps.** Write a `## Data` section, one line per kind of
   record with its fields; the made-up test records are made from it.
5. **Outside services.** Flag every outside service a scenario depends on
   (Google or Microsoft sign-in, Stripe or other payments, a real inbox, text
   messages, another company's system) with a `needs: <service>` line. Ask, in
   plain words, whether they can provide a test account for it: "To check
   sign-in with Google, I need a Google account made just for testing. Can you
   set one up?" They set any password themselves, never in the chat. Without
   one, that part is shown as needing their help at every release; it is never
   silently skipped.
6. **Sign in with Google or Microsoft.** If they want it, ask which one (or
   both) and whether only people from their organization may sign in. Write it
   in the scenario's words ("signs in with Google") and add
   `needs: Google sign-in` / `needs: Microsoft sign-in`.
7. **Check before you promise.** Before writing down anything Piezas has to do
   (a way to sign in, an integration, a hosting feature), check
   `piezas_capabilities`. If it isn't listed as available, tell them plainly
   that Piezas doesn't support it yet and what the workable options are,
   recommend one, and follow their choice.
8. **Check the plan.** Write SPEC.md (in a chat with no files, keep the whole
   text so it can be saved as SPEC.md in the project later). After each change,
   check it with `piezas_check_plan`, passing the whole text. Ask the owner, one
   question at a time, about anything it says is missing, until it says the
   plan is complete.
9. **Show a card, not the document.** Nobody reads a long requirements
   document. When the plan is complete, show:
   - the app's name and one sentence on what it is for
   - at most five things people can do with it
   - your guesses: what you assumed rather than heard, at most three, each as
     a plain statement ("I assumed members only see their own bookings.").
     Do not end the card with a question: corrections come at the preview.

   Then go straight on to the preview (in a project folder) or to creating the
   app (in a chat with no files). Never ask "Want to see it?".
10. **Write no app code in spec mode.** App code waits until the plan is
    complete.
