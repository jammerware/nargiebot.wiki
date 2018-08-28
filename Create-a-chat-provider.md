A chat provider is simply a wrapper around the chat service of your choice that standardizes its capabilities to the API surface that Nargiebot offers. The [IChatProvider](https://github.com/jammerware/nargiebot/blob/master/src/chatProviders/chat-provider.ts) interface describes its required functionality, but in general, if you want to write a custom chat provider, you'll need to be able to:

- Define how to connect to the chat service
- Raise events when the bot signs in or receives a message
- Determine if an incoming message mentions the bot given the raw JSON content of the message
- Describe how the bot should send messages to the chat service

To get started writing a custom chat provider, you might find it useful to refer to the existing ones for [Slack](https://github.com/jammerware/nargiebot/blob/master/src/chatProviders/slack-chat-provider.ts) and [Discord](https://github.com/jammerware/nargiebot/blob/master/src/chatProviders/discord-chat-provider.ts). Both are relatively simple wrappers that utilize the [@slack/client](https://www.npmjs.com/package/@slack/client) and [Discord.js](https://www.npmjs.com/package/discord.js) libraries respectively to communicate with their services. If you're working with a less open-source-supported platform, you might have to delve into websockets or similar technologies to deliver the functionality that Nargiebot requires.

In the future, I plan to add a walkthrough describing the process of building a provider - I'm considering IRC. Updates to follow!