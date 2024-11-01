# Roadmap

## 1. Setup and Permissions

### Completed
- Established `ADMINISTRATOR` permissions required for full functionality.
- Initial setup to manage Discord channels, threads, and webhooks.
- Configured parent channel retrieval for thread-based activities.

### Future/In-Progress
- [ ] Reorganize and refactor forum/thread detection code for better maintainability and efficiency.
- [ ] Improve channel configuration management across multiple servers.

---

## 2. Supported AI Engines

### Completed
- Integrated API support and configured rate limits for:
  - OpenAI
  - Ollama
  - Together.AI
  - Cohere (trial key: 1000 free requests/month)
  - HuggingFace (free key: 1000 requests/day; fragmented responses may consume multiple requests per response)

### Future/In-Progress
- [ ] Add support for additional AI engines:
  - Anthropic
  - DeepInfra
  - Google.AI (Genini)
  - Perplexity.AI
  - Fireworks.AI
  - OctoML AI
  - Vertex AI
  - AI21 Labs
  - Azure
  - Anyscale
  - Replicate
  - Octo.AI
  - OpenRouter.AI

---

## 3. User and Admin Commands

### User Commands

#### Completed
- `%http` – Reads URLs, YouTube transcripts, and PDFs.
- `%yttags` – Retrieves YouTube video tags (if available).
- `%Forget` – Clears conversation memory in the current channel.
- `%AnagramSolver` – Solves user-provided anagrams.

### Admin Commands

#### Completed
- `%PurgeRequests` – Empties the server request queue.
- `%CheckBot` – Verifies if the AI is allowed in a specific channel.

---

## 4. Core Functionalities and Automation

### Implemented Functionalities

#### Completed
- **Memory Purge** – Automatically deletes memories older than X days.
- **Imposter Detection** – Detects impersonation attempts.
- **Auto Slow Mode** – Activates slow mode in high-traffic channels to reduce spam.

### Planned Functionalities

#### Future/In-Progress
- [ ] Develop personal information detection for privacy protection (e.g., emails, addresses, phone numbers).
- [ ] Implement anti-raid/nuke protection to prevent mass message flooding and server raids.
- [ ] Set up a ticket management system for handling support tickets within the server.
- [ ] Integrate an anti-nudity verification system for image moderation.
- [ ] Implement URL verification checks with AbuseIPDB or similar databases for identifying malicious links.

---

## 5. Development and Maintenance

### Current Challenges

- **Forum and Thread Support**  
  - Threads are handled similarly to channels but with limited functionality in webhooks, slowdown mode, and other features.
  - Parent channels must often be retrieved for thread activities, adding complexity.

### Future Refactoring

- [ ] Reorganize scattered forum/thread detection code for improved readability and functionality.
- [ ] Enhance configuration management to handle settings more consistently across different servers.
