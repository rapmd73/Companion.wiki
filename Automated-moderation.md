# Automated Moderation

The **Companion Moderation System** is designed to enhance user safety and foster a respectful environment within a Discord server. This comprehensive system employs a range of features to prevent manipulation, protect against age exploit attacks, and ensure compliance with Discord's strict Terms of Service (TOS), which forbids any user under 13 from accessing the platform. Violating this policy results in a permanent ban, making it essential to implement safeguards that prevent malicious abuse and maintain the integrity and trustworthiness of the community.

## Key Features

### Impersonation Detection

The Impersonation Detection and Moderation System is crucial for maintaining the integrity and safety of our Discord server. It identifies attempts to impersonate the server owner, preventing confusion among members and protecting the community from trust exploitation.

#### How It Works

1. **Detection**: The system actively monitors messages for signs of impersonation, analyzing content to identify any attempts to mimic the server owner's identity.
   
1. **Immediate Response**: Upon detecting potential impersonation, a clear notification is sent to the server, advising members not to engage with the impersonator.

1. **Actions Taken**:
   - The impersonating user's message is deleted to prevent further confusion.
   - The impersonator is removed from the server to maintain community safety.

1. **User Awareness**: Notifications provide transparency by detailing the incident, helping to reinforce trust in the moderation process.

#### Importance of the System

- **Community Safety**: Prevents scams and harmful interactions that can arise from misrepresentations of authority.
- **Trust and Integrity**: Maintains clear lines of authority, fostering a trustworthy community atmosphere.
- **Proactive Moderation**: Shows a commitment to creating a safe and enjoyable environment for all users.

### Age Exploit Detection

This feature identifies messages that consist solely of numbers or lack context, making users vulnerable to manipulation. For example, if a user responds with "8" to the question "How many sides does an octagon have?" this response can be exploited if later edited to "How old are you?" Given Discord's TOS, which prohibits any user under 13 from accessing the platform, this feature is essential to prevent malicious abuse and protect vulnerable members.

### Message Deletion and Wrapping

When a message is deemed vulnerable, it is deleted and replaced with a wrapped version that shows both the original and modified content. This maintains transparency in moderation actions and ensures users understand the context of the change.

### Leet Code Filtering

The **leet code filter** is designed to identify disguised age-related inquiries, which may be phrased in unconventional ways to evade detection. For instance, a question like "How old are you?" could be obscured as "h0w 01d r u," using numbers and alternate characters.

#### Purpose

The purpose of this filtering system is to protect users, particularly those who may be under 13, from age exploitation. Attackers might try to manipulate conversations by rephrasing age-related questions to avoid moderation systems. By recognizing these variations, the bot can effectively prevent potential exploitation and ensure compliance with Discord's TOS, which strictly prohibits any user under 13 from accessing the platform. This proactive measure helps maintain a safe environment for all users by filtering out harmful inquiries that could lead to age-related reporting or permanent bans.

### Heuristic Vulgarity Filters

Heuristic vulgarity filters analyze message content for patterns that indicate inappropriate or offensive language. By proactively removing such content, the system helps maintain a respectful atmosphere for all users.

### Scam and Auto-Filter Checks

The system checks for known scam links and uses an **auto-filter** to detect harmful or inappropriate content. Messages that match entries from these lists are automatically deleted to uphold server integrity and protect users.

### Developer Commands

Developers can utilize special commands to manage bot permissions and the request queue:
- `%CheckBot`: Verifies whether the bot has permission to respond in a specific channel.
- `%PurgeRequests`: Clears pending moderation requests when necessary.

### Response Management

The bot efficiently processes messages that trigger moderation actions, ensuring quick responses to potential threats. Messages requiring action are systematically queued and handled, helping to maintain a secure environment in line with Discord's TOS and protecting the community from exploitation.
