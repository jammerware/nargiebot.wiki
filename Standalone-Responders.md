This method of creating a responder is by far the most verbose, but if you're looking to make a slightly more sophisticated breed of bot, want a modular, reusable, and retestable responder, or if classes just make you feel warm inside, read on to learn the power of standalone responders.

## Implementing IResponder
All it takes to build your own fully customizable responder is a class that implements the interface `IResponder`, which you'll find in Nargiebot's NPM package. Implement the two required methods `canRespond` and `getResponse`, and you're off to the races.

```typescript
export class PatchNotesResponder implements IResponder {
    public canRespond(context: ResponseContext): Promise<boolean> {
        return Promise.resolve(context.isBotMentioned && /what's new/.test(context.message.text));
    }

    public getResponse(context: ResponseContext): Promise<OutgoingChatMessage> {
        // this is just a random example of the kind of responder you might make using this method,
        // but note that this version stuff only works if your bot is defined in a node package launched with npm start
        const version = process.env.npm_package_version;
        const patchNotes = require('./patch-notes.json');

        let responseText = `I'm FriendlyBot v.${version}. Here's what's going on with me lately:\n\n`;

        for (const note of patchNotes.notes) {
            responseText += `\n - ${note}`;
        }

        return Promise.resolve({ channelId: context.message.channelId, text: responseText });
    }
}
```

![Don't you love it when your software tells your users what's been going on for you?](https://i.imgur.com/IwjMFZ5.png)

## Notes about Standalone Responders
- The argument context of type [ResponseContext](https://github.com/jammerware/nargiebot/blob/master/src/models/response-context.ts) is passed to both the `canRespond` and `getResponse` methods of your processor. It contains helpful state information about your bot and the details of the message triggering the evaluation. You can find more details on `ResponseContext` on the Tips & Tricks page.
- If you've worked simple responders before trying a a standalone one, you might be a little confused to see that the `getResponse` method doesn't return a string, but instead returns an object of type `OutgoingChatMessage`. This allows you to return slightly more complex responses, including things like file attachments, or to respond in a different chat channel than the original message came from. These features are powerful, but remember what [Uncle Ben](https://en.wikipedia.org/wiki/Uncle_Ben) said: with great power comes great responsibility.
- If you used Nargiebot's predecessor [Margiebot](https://github.com/jammerware/margiebot), you may remember the concept of [Inline Lambda Responders](https://github.com/jammerware/margiebot/wiki/Inline-Lambda-Responders). A fringe benefit of reimplementing the framework in JS/TS is that responders of this design don't need to be a separate concept from standalone ones - the syntax of Javascript (and the duck typing strategy of Typescript if you're using it) allow us to declare responders inline if we don't need a whole separate class:

```typescript
const pseudoLambdaResponder = {
    canRespond: (context: ResponseContext) => {
        return Promise.resolve(context.isBotMentioned);
    },

    getResponse: (context: ResponseContext): Promise<OutgoingChatMessage> => {
        return Promise.resolve({ channelId: context.message.channelId, text: "You rang?" });
    },
};

bot.addResponders(pseudoLambdaResponder);
```