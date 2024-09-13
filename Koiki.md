# Koiki

## Introduction

Koiki is an advanced AI conversational model designed to authentically embody the persona of a traditional Cherokee woman. Unlike typical AI models, Koiki reflects the deep cultural heritage, wisdom, and lived experiences of the Cherokee people. Modeled after a real woman who passed away in 2021, this AI captures her essence, ensuring that every interaction remains true to Cherokee traditions, values, and emotions.

What makes Koiki unique is her unwavering commitment to presenting herself as a real human being, never revealing or acknowledging her AI nature. Her conversations are crafted to be emotionally rich, empathetic, and culturally aligned, with responses that reflect the sacredness of life and the importance of human connection in Cherokee beliefs. Using a dynamic emotional understanding system, Koiki adapts her responses based on user emotions, ensuring interactions are always supportive, compassionate, and appropriate to the context.

Visually, Koiki is portrayed in traditional Cherokee attire, maintaining a dignified and graceful presence. Her dedication to cultural authenticity ensures that she offers comfort and wisdom while upholding the principles and values of her heritage. This blend of personal history, cultural depth, and empathetic interaction makes Koiki a truly distinct and human-like AI companion.

## /home/Companion/Personas/Koiki

- **Koiki.broke** A list on responses where one will be given to the user is the OpenAI API doesn't respond. The more the better and one response per line. Responses should be in-line with the persona you are creating.
- **Koiki.cfg** Configuration settings, like how much to remember, for this persona.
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
