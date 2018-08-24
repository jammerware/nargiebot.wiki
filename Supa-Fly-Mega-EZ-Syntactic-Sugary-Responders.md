This method of defining response behavior is highly limited, but the tradeoff is that the responders are super easy to create.

```typescript
myBot.respondsTo("Heya").with("Heya, amigo!");
```

Unsurprisingly, this does exactly what it says on the tin: 

![Super simple syntactically sugar-like response](https://i.imgur.com/GRMrg5S.png)

They only fire when you directly mention the bot:

![Only if mentioned directly](https://i.imgur.com/2oSsBtL.png)

The default behavior stops your bot from rudely interrupting if users are "heya"-ing each other and not intending to engage the bot. However, if you want the bot to be able to respond to the provided phrase even if it isn't directly mentioned, you can do so by appending `.evenIfNotMentioned()` to the end of the call like this:

```typescript
myBot
    .respondsTo("Heya")
    .with("Heya, amigo!")
    .evenIfNotMentioned();
```

![Nargie REALLY wants to help](https://i.imgur.com/xaaOH77.png)

# Notes about SFMEZSSRs
- Unless the bool isRegex argument is passed to the .RespondsTo() method, the expression will be matched case-insensitively.
- You can chain `.with()` calls when configuring this way to provide multiple responses to a specific expression (like this: `myBot.respondsTo("Heya").with("Hey!").with("Hi.").with("How are ya?"))`. Your bot will choose a random response if multiple responses are provided.