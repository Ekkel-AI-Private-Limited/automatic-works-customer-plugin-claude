---
name: review-chat-threads
description: List and read the user's own AWX chat threads. Use when the user asks for their chat history, recent AWX conversations, or the messages in one of their threads.
---

# Review AWX chat threads

## Tools

| Tool | Purpose |
| --- | --- |
| `list_threads` | Paginated list of the user's chat threads |
| `get_thread_messages` | Messages of one thread |

## Workflow

1. For "my chats" or "recent conversations", call `list_threads` with a small page size. Summarize each thread with its title, preview, and recency.
2. When the user asks to open a thread, call `get_thread_messages` with its `threadId`. Use `all: true` only when the user asks for the full history.
3. If the user wants to continue a conversation, hand off to the `chat-with-awx` skill and the `chat_with_awx_ai` tool.

## Rules

- Only the authenticated user's own threads are accessible. Never claim to list or read another user's chats or organization-wide history.
- Do not invent thread IDs, message content, or timestamps. Report what the tools return.
- Summarize long histories instead of pasting every message unless the user asks for the full text.
- An empty thread list is a valid result; say that no threads were found rather than guessing.
