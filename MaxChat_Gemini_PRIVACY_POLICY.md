# Privacy Policy for Maxchat-Gemini

**Effective date:** November 30, 2026

Maxchat-Gemini ("the extension") is a browser extension for Microsoft Edge that lets you ask questions about your IBM Maximo data in plain English. This policy explains what data the extension handles, where it goes, and what the developer does and does not collect.

## Summary

- The developer does **not** collect, receive, store, or sell any of your data.
- Your settings and API keys are stored **only in your own browser profile**.
- Your questions, and the Maximo data needed to answer them, are sent **directly from your browser** to Google (the Gemini API) using **your own API key**, and to **your own Maximo server**.
- The extension is **read-only**. It never creates, changes, or deletes Maximo records.

## Data the extension handles

### 1. Settings and credentials (stored locally)

You enter the following in the extension's Settings page:

- Your Gemini API key
- The Gemini model name
- Your Maximo base URL
- Your Maximo API key (optional, only if you choose API key authentication)
- The list of Maximo object structures the extension may read, and query limits

These values are saved using the browser's extension storage (`chrome.storage.local`) in your browser profile. They are **not encrypted** and are **never sent to the developer**. They are used only to make the requests described below. You can remove them at any time by clearing the fields in Settings, or by uninstalling the extension.

### 2. Your questions and chat history

The text you type in the chat panel is held in memory while the panel is open so the conversation can continue. The extension does not save chat history to disk, and starting a new chat or closing the panel clears it.

### 3. Maximo data

When you ask a question, the extension runs read-only (HTTP GET) queries against the Maximo REST API at the base URL you provided. The results, limited by the maximum rows and characters you set, are passed to Gemini so it can explain the answer. Maximo data is not saved by the extension.

If you choose the "existing browser login session" option, requests to your Maximo host include your browser's session cookies for that host, so Maximo can authenticate you. The extension does not read or store those cookies.

## Who receives your data

| Recipient | What is sent | Why |
|---|---|---|
| **Google** (`generativelanguage.googleapis.com`, the Gemini API) | Your questions, the conversation so far, and the Maximo query results needed to answer, sent with your Gemini API key | To generate answers with Gemini |
| **Your Maximo server** (the URL you configure) | Read-only REST queries, with your Maximo API key or session | To retrieve the data you ask about |

Google handles data it receives under its own terms and privacy policy, and under the terms that apply to your Gemini API account. Depending on your plan, those terms may allow content you submit to be used to improve Google's products and may involve human review. Please review the Google Privacy Policy at https://policies.google.com/privacy and the Gemini API terms at https://ai.google.dev/gemini-api/terms for the plan you use. Because Maximo data can include business-sensitive information, make sure that sending it to Google is permitted by your organization's policies before you use the extension.

**No other third parties** receive your data. The extension does not include analytics, advertising, tracking, or crash-reporting tools.

## What the developer does not do

- No collection or storage of your data on any developer server (the extension has no developer-operated backend)
- No sale or sharing of data with advertisers or data brokers
- No use of your data for creditworthiness, lending, or any purpose unrelated to the extension's single purpose
- No remote code: all code runs from the extension package

## Permissions

- **storage**: saves your settings locally in your browser.
- **sidePanel**: shows the chat panel beside the page.
- **Access to `https://generativelanguage.googleapis.com/*`**: sends your requests to the Gemini API.
- **Optional access to your Maximo host**: the extension asks your permission to reach the specific Maximo server you enter in Settings, and only that server.

## Your choices and control

- Choose which Maximo object structures the extension may read in Settings.
- Limit how many rows and characters are sent back to the model.
- Revoke the extension's access to your Maximo host at any time from the browser's extension settings.
- Delete your stored keys by clearing the Settings fields or uninstalling the extension.
- Rotate or revoke your Gemini or Maximo API keys from their respective consoles at any time.

## Security

Requests to Google use HTTPS. Because the extension stores keys unencrypted in your browser profile, protect your device and browser profile, and use API keys with the minimum access needed (for example, a read-only Maximo API key and a quota or spending limit on your Gemini key).

## Children's privacy

The extension is intended for business users and is not directed to children under 13. The developer does not knowingly collect any information from children.

## Changes to this policy

If this policy changes, the updated version will be posted at the same location with a new effective date.

## Independence

Maxchat-Gemini is an independent tool and is not affiliated with or endorsed by IBM or Google. IBM and Maximo are trademarks of IBM. Gemini is a trademark of Google LLC.

## Contact

Questions about this policy: **rajapudiravi@gmail.com**
