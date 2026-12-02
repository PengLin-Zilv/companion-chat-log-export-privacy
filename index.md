---
layout: default
title: Privacy Policy
---

# CompanionLink Privacy Policy

Last updated: December 2nd, 2026. - v0.5.0 submitted for Chrome Web Store review.

CompanionLink is a Chrome extension that exports your own AI companion chat
history, for dates you choose, to a CSV file on your computer. It supports Replika,
Kindroid, Claude, ChatGPT and Gemini. It connects only to the app you export from and
does not send your data to its developers or to anyone else.

## Data the extension handles

- **Chat messages** and their details: timestamps, sender and, for Replika,
  reactions. Message IDs are used only during an export, to read the chat, skip
  repeated messages and match Replika reactions; they are not written to the CSV. For
  Kindroid, the extension also shows your Kin's name after an export.
- **Replika**: the login session your browser already uses for Replika (an
  authentication token and account and device identifiers). CompanionLink never asks
  for your password.
- **Kindroid**: the Kindroid API key you paste into the extension, and the chat ID in
  the address of the chat you have open.
- **Claude**: the chat ID in the address of the chat you have open, and the list of
  your Claude organizations (workspaces) with their details; only the organization
  IDs are used, to find that chat. Claude's response contains the whole chat,
  including its title, earlier versions of edited messages, attachment details and
  tool results. The extension uses only the messages in your dates and the details
  listed above. It never reads your Claude sign-in.
- **ChatGPT**: the chat ID in the address of the chat you have open, and ChatGPT's
  access token for your signed-in session. When you click Export, a script packaged
  with the extension runs in your open ChatGPT tab, asks chatgpt.com for your sign-in
  session, takes only the access token from it, and uses it in that tab only to
  request that chat from chatgpt.com. ChatGPT's session response also contains your
  name, email address, account details and a session token; the extension does not
  use them. ChatGPT's response contains the whole chat, including its title and
  messages ChatGPT does not show; only the messages in your dates leave the tab, to
  become the CSV.
- **Gemini**: the chat ID in the address of the chat you have open, and a request
  token that the open Gemini page holds for your signed-in session. To find the
  token, the extension reads the Gemini page's setup data, which also contains
  details of your Google account; it uses only the token and two technical values the
  request needs. Gemini's response contains the whole chat, including other reply
  drafts and attachment details; only the messages in your dates leave the tab, to
  become the CSV.
- **What you enter**: your participant ID and dates, and your computer's time zone.
- **The current tab's address**: when you open the extension, it reads the address
  only to tell whether the tab is a Replika page, a Kindroid chat, a Claude chat, a
  ChatGPT chat or a Gemini chat, and for a chat, to take its ID. The address itself is
  not stored or sent.

## How it is used

- **Replika**: each time a Replika page loads, even if you never open the extension,
  the extension reads that page's login-session information from the page's storage
  and from the session message the page sends to Replika. When you click Export, it
  uses that session to request your chat history directly from Replika over an
  encrypted connection.
- **Kindroid**: when you click Export, the extension sends your API key, the chat's ID
  and the start of your date range to Kindroid's official API over an encrypted
  connection, to request that chat's history.
- **Claude**: when you click Export, the extension runs its requests inside your open
  Claude tab, so your browser attaches the sign-in it already uses for Claude. Over an
  encrypted connection, it asks Claude for your organizations and then for that
  chat's history.
- **ChatGPT**: when you click Export, the extension runs a small script, packaged
  with the extension, inside your open ChatGPT tab. Over an encrypted connection, it
  reads the access token as above and requests that chat's messages from chatgpt.com,
  back to your From date.
- **Gemini**: when you click Export, the extension runs a small script, packaged with
  the extension, inside your open Gemini tab. It reads the request token as above
  and, over an encrypted connection, requests that chat's messages from
  gemini.google.com, back to your From date.
- The extension keeps only messages within your selected dates and creates the CSV
  on your computer. Your participant ID is used only as the file name.

## Sharing and Limited Use

The extension connects only to Replika, Kindroid, Claude, ChatGPT or Gemini, to
request your own history. It does not upload, sell or share your data, and it has no
advertising or analytics.
Its use of your data complies with the Chrome Web Store User Data Policy, including
the Limited Use requirements.

Sharing the downloaded file with anyone, including researchers, is your choice and
happens outside the extension.

## Storage

- Nothing is saved to extension storage. Session information, your API key and
  messages are held only in browser memory.
- Replika: the session can stay in memory until the Replika page is closed or
  reloaded; finishing an export does not clear it.
- Kindroid: your API key is cleared from the form when the export ends or the
  extension window closes. Kindroid's replies are requested so that Chrome does not
  keep them in its cache.
- Claude: CompanionLink never saves your Claude sign-in. Claude's responses to the
  extension are requested so that Chrome does not keep them in its cache.
- ChatGPT: the access token is held only in the tab's memory during the export and is
  never saved. ChatGPT's responses are requested so that Chrome does not keep them in
  its cache.
- Gemini: the request token is held only in the tab's memory during the export and is
  never saved. Gemini's responses are requested so that Chrome does not keep them in
  its cache.
- The CSV stays on your computer until you delete it. It is not encrypted and
  contains your conversation text.
- CompanionLink does not control what Replika's, Kindroid's, Claude's, ChatGPT's or
  Gemini's own websites keep in your browser.

## Your choices

You decide when to export and for which dates. Disable or uninstall the extension to
stop it. Uninstalling does not delete files you have already downloaded. Your
Kindroid API key gives full access to your Kindroid account; you can regenerate it in
Kindroid's settings at any time, which stops the old key from working.

## Changes and contact

This policy will be updated if these practices change. Questions:
[gospark@syr.edu](mailto:gospark@syr.edu).
