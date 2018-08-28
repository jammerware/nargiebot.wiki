A chat provider is simply a wrapper around the chat service of your choice that standardizes its capabilities to the API surface that Nargiebot offers. The [IChatProvider](https://github.com/jammerware/nargiebot/blob/master/src/chatProviders/chat-provider.ts) interface describes its required functionality, but in general, if you want to write a custom chat provider, you'll need to be able to:

- Define how to connect to the chat service
- Raise events when the bot signs in or receives a message
- Determine if an incoming message mentions the bot given the raw JSON content of the message
- Describe how the bot should send messages to the chat service