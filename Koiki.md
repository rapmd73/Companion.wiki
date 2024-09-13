# Koiki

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
