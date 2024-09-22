# Automated Moderation

The **Companion Moderation System** is designed to protect users within a Discord server from potential age exploit attacks, which exploit Discord's stringent age policies. Discord enforces a zero-tolerance policy against users under the age of 13, and once banned, users cannot appeal their bans. This makes it crucial to safeguard conversations from manipulation and ensure a respectful environment.

## Key Features

### Impersonation Detection

The Impersonation Detection and Moderation System is designed to protect the integrity and safety of our Discord server by identifying and addressing instances where a user attempts to impersonate the server owner. Given the significant consequences of such actions, including confusion among members and potential exploitation of trust, this system is essential for maintaining a respectful and secure environment.

The primary goal of this system is to prevent impersonation of the server owner, ensuring that all users can engage with the community in a safe and genuine manner. Impersonating the server owner can lead to serious misunderstandings and risks, especially given the authority the owner holds within the community.

#### How It Works

1. **Detection of Impersonation**: The system actively monitors messages for any indication that a user is trying to impersonate the server owner. It assesses the information presented in the message to determine if there is any attempt to mimic the owner’s identity.

1. **Immediate Response**: When potential impersonation is detected, the system takes swift action to address the issue. It sends a clear and visually engaging notification to the server, alerting members to the situation. This notification emphasizes the seriousness of the matter and advises members not to engage with the user in question.

1. **Actions Taken**: In cases where impersonation is confirmed, the system will take decisive action:
   - The message from the impersonating user will be deleted to prevent further confusion.
   - The user attempting to impersonate the owner will be removed from the server to uphold the safety and integrity of the community.

1. **User Awareness**: The notification not only informs members about the impersonation but also includes specific details about the incident, ensuring transparency in the moderation process. This helps reinforce community trust and awareness of the measures being taken to maintain a secure environment.

#### Importance of the System

The Impersonation Detection and Moderation System is crucial for several reasons:

- **Community Safety**: By preventing impersonation, the system helps protect members from potential scams or harmful interactions that could arise from misrepresentations of authority.
  
- **Trust and Integrity**: Maintaining clear lines of authority and authenticity within the server is vital for fostering a trustworthy community atmosphere.

- **Proactive Moderation**: This system exemplifies a proactive approach to moderation, demonstrating the server’s commitment to creating a safe and enjoyable environment for all users.

### 1. Age Exploit Detection

The system identifies messages that consist solely of numbers or lack context, rendering users vulnerable to exploitation. For example, if a user responds to "How many sides does an octagon have?" with just "8," it becomes a target for manipulation. An attacker could later edit the question to "How old are you?" and report the user for allegedly claiming to be underage.

### 1. Message Deletion and Wrapping

When a message is deemed vulnerable, the system deletes the original message and replaces it with a wrapped version. This wrapped message shows both the original and modified content, providing a transparent record of the conversation. This helps maintain clarity in moderation actions.

### 1. Leet Code Filtering

To combat potential exploits, the system employs a **leet code filter**. This filter detects disguised age-related inquiries and variations in phrasing. For instance, the question "How old are you?" could be obscured as "h0w 01d r u." By identifying these variations, the bot can take preventive action to mitigate risks.

### 1. Heuristic Vulgarity Filters

The moderation system incorporates heuristic vulgarity filters to detect inappropriate or offensive language. These filters analyze message content for patterns and contextual cues that indicate vulgarity or harassment. By proactively removing such content, the system helps maintain a respectful atmosphere.

### 1. Scam and Auto-Filter Checks

The system also checks for known scam links and employs an **auto-filter** to detect harmful or inappropriate content. Messages that match entries from these lists are automatically deleted to uphold server integrity and user safety.

### 1. Developer Commands

Special commands are available for server developers to check bot permissions and manage the request queue. This includes:
- `%CheckBot`: Verifies if the bot is allowed to respond in a specific channel.
- `%PurgeRequests`: Clears pending moderation requests when necessary.

### 1. Response Management

The bot collects messages that trigger moderation actions and processes them efficiently. This allows for quick responses to potential threats, ensuring a secure environment for users. Messages that require action are queued and handled systematically.
