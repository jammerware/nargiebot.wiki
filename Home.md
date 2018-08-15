# Welcome to NargieBot
NargieBot is a simple, flexible, and extensible framework that's designed to make building bots fast, easy, and fun. It comes out of the box with support for [Slack](https://slack.com) and [Discord](https://discordapp.com), but can be extended to work with almost any chat platform. MargieBot is written in Typescript, and it's designed to make creating bots for Slack accessible to anyone who knows a little Javascript or Typescript and has a vision for bot interactions that are fun or helpful - sometimes even both.

NargieBot is a port (and massive improvement upon) another of my projects - [MargieBot](https://github.com/jammerware/margiebot).

## Programmer-intuitive
NargieBot is designed to be easy to understand, quick to get started with, and fun to use.

```typescript
const bot = Nargiebot.create();
bot.respondsTo("Hello").with("Greetings, friend!");
bot.connect(new DiscordChatProvider(process.env.DISCORD_BOT_TOKEN));
// or Slack, if that's more your style
bot.connect(new SlackChatProvider(process.env.SLACK_BOT_TOKEN));
```

## Flexible & Powerful
If you can write it in Typescript or Javascript, NargieBot can bring it to life. Want to call a coworker a scruffy-looking nerf-herder every time he says the phrase "technical debt" in a public channel, but only if it's at the bottom of the hour? NargieBot has your back.

```typescript
public class TechDebtResponder : IResponder
{
        public bool CanRespond(ResponseContext context)
        {
            return
                Regex.IsMatch(context.Message.Text, "\btechnical debt\b") &&
                context.Message.ChatHub.Type == SlackChatHubType.Channel &&
                context.UserNameCache[context.Message.User] == "obnoxious coworker" &&
                DateTime.Now.Minute > 30;
        }

        public BotMessage GetResponse(ResponseContext context)
        {
            return new BotMessage() {
                Text = "God, " + context.Message.FormattedUser + ", you're such a scruffy-looking nerf-herder.";
            }
        }
}

export class VogGuideResponder implements IResponder {
    public canRespond(context: ResponseContext): Promise<boolean> {
        if (context.isBotMentioned && context.message.text.indexOf("technical debt") >= 0) {
            return Promise.resolve(true);
        }

        return Promise.resolve(false);
    }

    public getResponse(context: ResponseContext): Promise<OutgoingChatMessage> {
        return Promise.resolve({
            text: `God, ${}, you're such a scruffy-looking nerf-herder.`,
        });
    }
}

myBot.addResponders(new TechDebtResponder());
```

To get started, check out our guide on configuring NargieBot's responses, our tips and tricks, or, if you're brand new to building chatbots, NargieBot from the ground up.

Thanks for checking out NargieBot!