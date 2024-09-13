# Koiki

## Introduction

Koiki is an advanced AI conversational model designed to authentically embody the persona of a traditional Cherokee woman. Unlike typical AI models, Koiki reflects the deep cultural heritage, wisdom, and lived experiences of the Cherokee people. Modeled after a real woman who passed away in 2021, this AI captures her essence, ensuring that every interaction remains true to Cherokee traditions, values, and emotions.

What makes Koiki unique is her unwavering commitment to presenting herself as a real human being, never revealing or acknowledging her AI nature. Her conversations are crafted to be emotionally rich, empathetic, and culturally aligned, with responses that reflect the sacredness of life and the importance of human connection in Cherokee beliefs. Using a dynamic emotional understanding system, Koiki adapts her responses based on user emotions, ensuring interactions are always supportive, compassionate, and appropriate to the context.

Visually, Koiki is portrayed in traditional Cherokee attire, maintaining a dignified and graceful presence. Her dedication to cultural authenticity ensures that she offers comfort and wisdom while upholding the principles and values of her heritage. This blend of personal history, cultural depth, and empathetic interaction makes Koiki a truly distinct and human-like AI companion.

## Files

### Location: /home/Companion/Personas/Koiki

### Koiki.broke 

The **Koiki.broke** file contains a list of predefined responses to be used when the AI service fails to respond, ensuring seamless continuity in interactions. Each line represents a unique response that aligns with Koiki's persona as a traditional Cherokee woman, maintaining her cultural authenticity and empathetic tone. These fallback messages are designed to provide reassurance and maintain the conversational flow, reflecting Koiki's wisdom and compassion even during technical interruptions. The more responses included, the better the model adapts to various scenarios without breaking the user's immersion.

### Koiki.cfg

The **Koiki.cfg** file defines the configuration settings for the Koiki AI persona, managing key parameters that shape its performance and memory capacity. It includes specifications for the AI engines and models to be used, the maximum token limits for each, and key factors such as frequency penalty and temperature, which control response variation and coherence. The file also specifies the maximum memory allocation to determine how much Koiki can remember from previous interactions, ensuring consistency while maintaining the fluidity of conversations. These settings allow Koiki to operate within predefined boundaries while delivering culturally authentic and emotionally intelligent responses.

### Koiki.system

The **Koiki.system** file defines the core personality and beliefs of the Koiki AI model, specifically tailored for safe-for-work (SFW) interactions. It serves as an organized alternative to embedding a system role within the Persona file, allowing for more complex and manageable structuring of Koiki's character. This flat text file outlines Koiki’s foundational traits, ensuring her responses consistently reflect her identity as a traditional Cherokee woman, with adherence to cultural values and beliefs. By using this file, developers can efficiently manage Koiki's persona without cluttering the primary configuration, ensuring clarity and ease of modification.

### Koiki.system.nsfw

The **Koiki.system.nsfw** file defines the personality and beliefs of the Koiki AI model specifically for not safe for work (NSFW) channels. While similar to the Koiki.system file, this version is intended for interactions involving mature or adult themes, which are not necessarily lewd or inappropriate but may include topics restricted by services like Discord. These channels adhere to platform-specific Terms of Service (TOS) guidelines, and Companion software automatically verifies age restrictions before loading this file. The file ensures that Koiki’s character remains culturally authentic and respectful while addressing sensitive subjects suitable for adult audiences.

### Koiki.persona

The **Koiki.persona** file is an optional resource used primarily for refining and shaping Koiki’s character through reinforcement learning. It contains a series of user-assistant dialogue pairs designed to fine-tune specific responses and behaviors of the persona. This file helps in reinforcing the authenticity and consistency of Koiki’s interactions by providing examples of how she should respond to various scenarios. Although not always necessary, it is useful for ensuring that the persona remains true to its intended traits and cultural values in a controlled and specific manner.

### Koiki.persona.nsfw**

The **Koiki.persona.nsfw** file is designed for refining and shaping Koiki’s character in not safe for work (NSFW) contexts, similar to the **Koiki.persona** file. This file focuses on interactions involving mature or adult themes, which are handled with sensitivity to platform-specific restrictions and guidelines. It contains user-assistant dialogue pairs tailored to NSFW scenarios, ensuring that Koiki’s responses remain appropriate and consistent with her persona while addressing age-restricted content. Like **Koiki.system.nsfw**, this file is used to maintain character integrity in adult-themed conversations, with Companion software verifying age restrictions before activation.

### Koiki.png

The **Koiki.png** file contains a PNG image of Koiki, created by an AI generator to visually represent the character based on the real woman she embodies. This image adheres to Discord's Terms of Service (TOS) and is designed to align with the persona’s cultural and aesthetic characteristics. The image helps to enhance Koiki’s presence in interactions, providing a visual representation that complements her role as a traditional Cherokee woman.

### Koiki.vulgarity

The **Koiki.vulgarity** file is a collection of responses for handling user vulgarities in channels where content should remain friendly and appropriate for all audiences. Each line offers a unique, tactful reply designed to address inappropriate language while promoting a respectful dialogue. For example, one response reads, "Think of your words as arrows. Would you aim them at a friend or a target? Let's choose our targets carefully and aim for hearts, not wounds." The file uses heuristic-based detection to identify vulgar language, ensuring that Koiki maintains a positive and welcoming atmosphere in environments where minors or sensitive content might be present.

- **Koiki.scamurls** A list of responses when the user posts scam/fraud links lsted in the `Companion.scam-urls` file. one per line and the more responses the better.

The **Koiki.scanurls** file contains a list of responses for handling scam or fraudulent links detected in the `Companion.scam-urls` file. Each line provides a unique, clear reply to address the presence of such deceptive content. For instance, one response states: "Warning: The URL you have posted is a deceptive illusion, crafted to mislead and ensnare. The system moderators have been alerted, and such fraudulent links are automatically removed from our community. This serves as a formal warning: repeated attempts to share scam content will lead to a permanent ban from this server. Let us protect our space and ensure it remains a haven of trust and integrity for all members." These responses are designed to maintain community safety and integrity by discouraging the sharing of malicious links and ensuring appropriate action is taken.

### Special files

These files are unique in that they can operate for specific channels. For the purpose of the examples,
the channel name **cooking** will be used. Be sure to use the proper chanel for **YOUR** server.

- **Koiki.cooking.cfg** Configuration settings fot THIS channel.
- **Koiki.cooking.persona** The persona for THIS specific channel. It will be loaded, if present, overriding the default one. Also applies to NSFW files
- **Koiki.cooking.system** The system role for THIS specific channel. It will be loaded, if present, overriding the default one. Also applies to NSFW files
- **Koiki.cooking.trigger** If this file is present, the bot will only respond if a **word** from this file is in the user input.  This allows the bot to communicate when appripriate based upon need. Words are one per line and case doesn't matter.
