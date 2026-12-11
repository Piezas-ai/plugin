# Piezas plugin for Claude

Piezas lets you build, host and run business apps (bookings, CRMs, client
portals, intake forms, internal tools) with Claude. Describe what your business
needs in plain language. Claude turns it into a short plan you confirm, creates
the app in your Piezas account, and puts it live on Piezas hosting with sign-in,
records, documents and email already built in.

This plugin is text only: two skills and the address of the Piezas connector.
It contains no programs and runs nothing on your computer.

## What's inside

- **piezas** guides the whole build in four steps: describe the app, preview
  the design, build it, go live.
- **piezas-spec** interviews you one question at a time and writes a short,
  confirmed description of the app before anything is built.
- **The Piezas connector** at `https://mcp.piezas.ai/claude`. You sign in to
  your Piezas account in your browser (OAuth). The plugin asks for no key or
  password.

## Before you start

- A Piezas account (sign up at https://piezas.ai).
- To build and publish, a Claude app that can work with a project folder, such
  as the Code tab in the Claude desktop app or Claude Code. In a chat on
  claude.ai, Claude can plan the app with you, check what Piezas supports and
  create the app in your account; building and publishing continue where the
  project folder is.
- Where Claude needs other Piezas tools on your computer, follow the
  install steps in the Piezas help center: https://help.apps.piezas.ai

## Using it

1. Install the plugin, then start a new session in an empty folder.
2. When Claude first uses Piezas, sign in to your Piezas account and click
   **Approve**.
3. Say what you need, for example "I want a booking app for my yoga studio."

Already turned on the Piezas connector from the Claude directory? Then the
Piezas tools may show up twice. Keep one: turn off either the connector or this
plugin's copy.

## You decide

Claude explains risks in plain words and recommends, but you make the calls:
only you approve the design, and only you can reply **deploy anyway** when a
publish pauses. Keys and passwords are never typed into the chat; you set them
on your app's page in the Piezas console. Deleting an app is done by you in the
Piezas console.

## Privacy and support

- Privacy policy: https://piezas.ai/privacy
- Terms: https://app.piezas.ai/terms
- Help and support: https://help.apps.piezas.ai

License: MIT.
