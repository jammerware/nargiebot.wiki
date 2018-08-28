When programmers use Nargiebot to build a bot, the critical step that tells the framework which chat platform and server to connect and listen to is the call to the `.connect()` method of the `Nargiebot` class:

```typescript
import { Nargiebot, SlackChatProvider } from 'nargiebot';

const bot = Nargiebot.create();
bot.respondsTo("Hello").with("Greetings, my friend!");
// configure other responders that define your bot's behavior

// when we're all ready, we instantiate the provider for the chat
// service to which we want to connect and pass our credentials
bot.connect(new SlackChatProvider(process.env.SLACK_BOT_TOKEN));
// or maybe bot.connect(new DiscordChatProvider(process.env.DISCORD_BOT_TOKEN));
```

While the Nargiebot NPM package contains providers for Slack and Discord, you may find yourself in a situation wherein you want to connect to another service. If you do, you can write your own provider so that you and other Nargiebot fans can use the ease and flexibility of defining bot behavior that Nargiebot provides while still targeting the chat platform of your choice.

To get started, take a look at how to [create a chat provider](https://github.com/jammerware/nargiebot/wiki/Create-a-chat-provider).