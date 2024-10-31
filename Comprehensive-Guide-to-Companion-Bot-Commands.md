# Comprehensive Guide to Companion Bot Commands

These commands empower both administrators and regular users alike! They enhance functionality while promoting engagement within our community space. Remember always consider how these actions may affect others—especially when managing sensitive data like conversation histories!

By utilizing these commands effectively, everyone can contribute positively towards creating an interactive environment on our Discord server!

---

## %PurgeRequests
- **Purpose**: This command allows administrators to clear all pending requests that have been made to the bot.
- **How to Use**: Simply type `%PurgeRequests` in any channel where you have permission. This will remove all outstanding requests from the bot's queue, helping to reset any ongoing interactions.

---

## %CheckBot
- **Purpose**: This command checks if the bot has permission to operate in a specific channel. For administrators.
- **How to Use**: Type `%CheckBot` in a channel where you want to verify the bot's permissions. The bot will respond with either "Allowed" if it can send messages or "Not Allowed" if it lacks necessary permissions.

---

## %SecurityAudit
- **Purpose**: This administrator command performs a security check on your server, ensuring that important safety measures are in place.
- **How to Use**: Enter `%SecurityAudit` when you want an overview of your server's security settings. The bot will review aspects like role permissions, verification levels, and content filters, then report back on any issues found along with suggestions for improvement.

---

## %Forget
- **Purpose**: This command allows any user to erase their conversation history with the AI bot within that specific channel.
- **How to Use**: If you wish for the AI bot to forget previous interactions you've had in this channel, simply type `%Forget`. The bot will delete your stored conversation history and confirm that it has been forgotten.

---

## %http
- **Purpose**: This command allows users to read content from URLs provided in their messages.
- **How to Use**: Type `%http <URL>` (replacing `<URL>` with an actual web address) when you want the AI bot to fetch information from that link. The bot will attempt to retrieve and summarize or extract relevant text from web pages, YouTube transcripts, or PDFs.

---

## %yttags
- **Purpose**: This command retrieves tags associated with a specified YouTube video.
- **How to Use**: To use this command, type `%yttags <YouTube URL>` (replacing `<YouTube URL>` with an actual link). The AI will return any tags related to that video if available.

---

## %#>
- **Purpose**: This special prefix indicates that a message should not be remembered by the AI after processing.
- **How to Use**: When sending a message prefixed by `'%#>'`, such as `'%#> Your message here'`, it instructs the AI not to retain this interaction in memory while still responding appropriately.

---

## %AnagramSolver
- **Purpose**: This command helps users find words formed from given letters (anagrams).
- **How to Use**: To use this feature, type `%anagramsolver <letters>` (replacing `<letters>` with your input). The AI will return valid words created using those letters based on its dictionary file.
