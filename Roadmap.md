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
  - Anthrop\c
  - Perplexity.AI (including citation URLs, if provided)
  - OpenRouter.AI

### Future/In-Progress
- Add support for additional AI engines:
  - DeepInfra
  - Google.AI (Genini) (Vertex AI)
  - Fireworks.AI
  - OctoML AI
  - AI21 Labs
  - Azure
  - Anyscale 
  - Replicate 
  - Octo.AI 

---

## 3. User and Admin Commands

### User Commands

#### Completed 
- `%http` - Reads URLs, YouTube transcripts, and PDFs.
- `%yttags` - Retrieves YouTube video tags (if available).
- `%Forget` - Clears conversation memory in the current channel.
- `%AnagramSolver` - Solves user-provided anagrams.

### Admin Commands 

#### Completed 
- `%PurgeRequests` - Empties the server request queue.
- `%CheckBot` - Verifies if the AI is allowed in a specific channel.

---

## 4. Core Functionalities and Automation

### Implemented Functionalities 

#### Completed 
1. **Memory Purge** - Automatically deletes memories older than X days.
2. **Imposter Detection** - Detects impersonation attempts.
3. **Auto Slow Mode** - Activates slow mode in high traffic channels to reduce spam.
4. **Vulgarity Filtering** - Filters out vulgar content based on user messages using profanity checks.
5. **LEET Detection** - Identifies altered forms of keywords using leetspeak substitutions to catch evasion attempts regarding sensitive topics like age or personal information.
6. **Age Exploit Detection** - Monitors messages containing only numeric input that could indicate attempts to bypass age restrictions.

### Planned Functionalities 

#### Future/In-Progress 
1. [ ] Implement anti raid/nuke protection to prevent mass message flooding and server raids.
2. [ ] Set up a ticket management system for handling support tickets within the server.
3. [ ] Integrate an anti-nudity verification system for image moderation.
4. [ ] Implement URL verification checks with AbuseIPDB or similar databases for identifying malicious links.

---

## 5. Development and Maintenance

### Current Challenges 

1. **Forum and Thread Support**
   * Threads are handled similarly to channels but with limited functionality in webhooks, slowdown mode, etc., adding complexity to implementation.

2. **Configuration Management**
   * Need improvements in managing settings consistently across different servers.

### Future Refactoring 

1. [ ] Reorganize scattered forum/thread detection code for improved readability and functionality.
2. [ ] Enhance configuration management to handle settings more consistently across different servers.
