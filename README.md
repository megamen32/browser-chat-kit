# browser-chat-kit

Reusable site-driver library for browser-owned ChatGPT and Z.ai sessions.

The runtime modules are extension-compatible IIFEs. They expose their drivers on the page/extension root so the normal browser seams remain intact.

- `lib/scoped-chatgpt.js` exposes `UserIOScopedChatGPT` for listing chats, opening exact chats, reading history, and sending with native readback.
- `lib/zai.js` exposes `UserIOZai` for identity, list, open, read/history, and raw history operations.
- `lib/zai-send.js` exposes `UserIOZaiSend` for scoped sends with durable admission/readback.
- `content/chatgpt-fetch-hook.js` and `content/chatgpt-passive-bridge.js` implement page-world request observation and the isolated-world bridge.
- `lib/chatgpt-core.js` and `lib/chatgpt-state.js` provide bounded snapshot normalization and persistence.

Run the focused suite with `npm test`.
