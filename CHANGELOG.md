# Changelog

All notable changes to this package are documented in this file.

## [1.0.0] - 2026-11-30

First stable release, for submission to the n8n directory of verified community nodes. The nodes are the same as in 0.1.2.

### Changed

- README: a screenshot for each example workflow.

## [0.1.2] - 2026-11-30

### Added

- **TimelinesAI Trigger**: the Call Recording Ready and Call Transcript Ready events.

### Fixed

- **TimelinesAI Trigger**: when activation fails, n8n now shows why. Before, it only showed "Bad request - please check your parameters". When the workspace has used all its webhooks, the message says so and explains how to free or add webhooks.
- **TimelinesAI Trigger**: the WABA Account ID filter now reads the account from the `account` field, where WABA events carry it.
- **Example "log closed WABA chats to Google Sheets"**: it now looks up the chat before writing the row, because the WABA Chat Closed event only carries the chat ID. Before, the Contact, Phone and Responsible columns stayed empty.

## [0.1.1] - 2026-11-30

### Changed

- The package no longer includes the TypeScript build cache file (`tsconfig.tsbuildinfo`). The nodes are unchanged.
- Published through npm trusted publishing from GitHub Actions, with no stored npm token.

## [0.1.0] - 2026-11-30

First version of the TimelinesAI nodes for n8n.

### Added

- **TimelinesAI API credential**: Public API token and base URL, checked against the workspace when saved.
- **TimelinesAI node**, covering the TimelinesAI Public API:
  - WhatsApp (QR-linked numbers): Chat, Chat Label, Chat Note, Message (send to chat, phone or JID, and voice notes), Message Reaction, File, WhatsApp Account and Workspace.
  - WhatsApp Business Platform: WABA Chat, WABA Chat Label, WABA Message (text, file or template), WABA Message Reaction, WABA Account (including analytics) and WABA Template.
  - Pick-from-list fields for chats, accounts and templates. Chats can also be picked by pasting their URL.
  - Simplified output for chats and messages, and usable as a tool by AI Agents.
  - "Return All" pagination that keeps filters and retries when rate limited.
  - Error messages that say how to fix the problem, and include TimelinesAI's message and error code.
  - Invite Teammate refuses an email that already belongs to a teammate, unless "Update Existing Teammate" is turned on.
- **TimelinesAI Trigger node**: subscribes to the selected events on activation and removes the subscriptions on deactivation. It has optional filters by WhatsApp account phone and by WABA account.
- Example workflows in `examples/`.
