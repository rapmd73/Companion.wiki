# Automated Moderation

The **Companion Moderation System** is designed to protect users within a Discord server from potential age exploit attacks, which exploit Discord's stringent age policies. Discord enforces a zero-tolerance policy against users under the age of 13, and once banned, users cannot appeal their bans. This makes it crucial to safeguard conversations from manipulation and ensure a respectful environment.

## Key Features

### 1. Age Exploit Detection

The system identifies messages that consist solely of numbers or lack context, rendering users vulnerable to exploitation. For example, if a user responds to "How many sides does an octagon have?" with just "8," it becomes a target for manipulation. An attacker could later edit the question to "How old are you?" and report the user for allegedly claiming to be underage.

### 2. Message Deletion and Wrapping

When a message is deemed vulnerable, the system deletes the original message and replaces it with a wrapped version. This wrapped message shows both the original and modified content, providing a transparent record of the conversation. This helps maintain clarity in moderation actions.

### 3. Leet Code Filtering

To combat potential exploits, the system employs a **leet code filter**. This filter detects disguised age-related inquiries and variations in phrasing. For instance, the question "How old are you?" could be obscured as "h0w 01d r u." By identifying these variations, the bot can take preventive action to mitigate risks.

### 4. Heuristic Vulgarity Filters

The moderation system incorporates heuristic vulgarity filters to detect inappropriate or offensive language. These filters analyze message content for patterns and contextual cues that indicate vulgarity or harassment. By proactively removing such content, the system helps maintain a respectful atmosphere.

### 5. Scam and Auto-Filter Checks

The system also checks for known scam links and employs an **auto-filter** to detect harmful or inappropriate content. Messages that match entries from these lists are automatically deleted to uphold server integrity and user safety.

### 6. Developer Commands

Special commands are available for server developers to check bot permissions and manage the request queue. This includes:
- `%CheckBot`: Verifies if the bot is allowed to respond in a specific channel.
- `%PurgeRequests`: Clears pending moderation requests when necessary.

### 7. Response Management

The bot collects messages that trigger moderation actions and processes them efficiently. This allows for quick responses to potential threats, ensuring a secure environment for users. Messages that require action are queued and handled systematically.

## Conclusion

The **Companion Moderation System** plays a vital role in maintaining user safety on Discord by addressing vulnerabilities that the platform itself does not cover. Through robust message monitoring, leet code filtering, heuristic vulgarity detection, and proactive response measures, the system helps prevent age exploit attacks and fosters a secure, respectful community for all members.
