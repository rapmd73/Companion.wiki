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

- **Koiki.system** For more complex modeling, the system role can be unweildy in the Persona file. This is a flat text file that allows structuring complex personas in a way that is easier to manage. If you use this file, do NOT include a system role in the persona file.


- **Koiki.system.nsfw** The NSFW version of the system. It is only loaded if the channel is age restricted.


- **Koiki.persona** The actual persona of the character you are creating. Consists os a system role that define the personality amd multiple user/assissant line the refine/shape the persona with mock questions/responses.


- **Koiki.persona.nsfw** The NSFW version of the persona. It is only loaded if the channel is age restricted.


- **Koiki.png** Any PNG allowed by the Discord TOS. This one was created by an AI generator.


- **Koiki.vulgarity** A list of responses when the user uses vulgarities, one per line and the more responses the better.


- **Koiki.scamurls** A list of responses when the user posts scam/fraud links lsted in the `Companion.scam-urls` file. one per line and the more responses the better.



### Special files

These files are unique in that they can operate for specific channels. For the purpose of the examples,
the channel name **cooking** will be used. Be sure to use the proper chanel for **YOUR** server.

- **Koiki.cooking.cfg** Configuration settings fot THIS channel.
- **Koiki.cooking.persona** The persona for THIS specific channel. It will be loaded, if present, overriding the default one. Also applies to NSFW files
- **Koiki.cooking.system** The system role for THIS specific channel. It will be loaded, if present, overriding the default one. Also applies to NSFW files
- **Koiki.cooking.trigger** If this file is present, the bot will only respond if a **word** from this file is in the user input.  This allows the bot to communicate when appripriate based upon need. Words are one per line and case doesn't matter.
