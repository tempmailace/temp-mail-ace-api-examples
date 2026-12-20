# temp-mail-ace-api-examples
Working examples for the Temp Mail Ace temporary email API - read inboxes and messages, catch OTP codes. https://tempmailace.com/temporary-email-developer-api

## What this is

Receiving examples only. Temp Mail Ace gives you a temporary inbox, your application triggers the mail, and these snippets read the message so you can pull the verification code or the link out of it. There is no sending endpoint.

## Endpoints

GET /api/developer/v1/inboxes lists the inboxes your key can read. GET /api/developer/v1/inboxes/{id}/messages?offset=0 lists a page of messages. GET /api/developer/v1/inboxes/{id}/messages/{message_id} reads one message.

## Authentication

Send Authorization: Bearer <key> on every request. Create a scoped key in the developer tools with inboxes:read and messages:read, keep it server side, and never ship it in browser code.

## Example

curl -s -H "Authorization: Bearer $TMA_KEY" "https://tempmailace.com/api/developer/v1/inboxes"

A message list returns items with id, from, subject, preview and received_at, plus has_more and next_offset. A message detail adds the text and HTML bodies.

## Notes

Lists are paginated: follow next_offset while has_more is true rather than counting the items you can see, because expired messages are excluded. Treat message content as untrusted input, parse the code you need, and keep whole messages and activation links out of logs.

Full reference: https://tempmailace.com/temporary-email-developer-api
