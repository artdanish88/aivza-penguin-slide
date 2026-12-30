# Penguin Slide

A small browser game in one HTML file. A penguin slides down a snowy mountain, you press one key to jump over rocks, and a polar bear runs after you. Claude (the AI made by Anthropic) wrote all the code from 12 short texts in plain English. We did not write a line of code.

Video about this game: https://youtu.be/jn-3QB70iKo

## Play it (for beginners)

1. On this page click **penguin-slide.html**, then the download button (the arrow above the file). Or click the green **Code** button and **Download ZIP**, then unpack it.
2. Double-click `penguin-slide.html`. It opens in your web browser. It is a page on your own computer, not a website, and it works with the internet switched off.
3. Press the **space key** to start and to jump. On a touch screen: tap.
4. Catch fish, jump over rocks. You have three hearts. A golden star lets you break rocks for six seconds.
5. The igloo stands at 900 metres. If you reach it, you win.

The button at the top right turns the sound off. Your best score stays on your own computer.

## Make your own game

You do not need this file for that. Open Claude, paste this text, and change the animal, the place and the key to what you like:

```text
Make me a game I can play in my browser. A little penguin slides down a snowy mountain on its belly. I press space to jump over rocks and I catch fish. Make it look beautiful. Put everything in one HTML file that works when I double-click it. I have never written code, so give me the finished file.
```

Then play for three minutes and tell Claude what is wrong, in normal words. All 12 prompts, with what was wrong before each one: [PROMPTS.md](PROMPTS.md) (it gives away the answer to the guess in the video).

Good to know:

- We used **Claude Opus 5.6**. The free plan does not have that model. We gave the same first text to Sonnet and Haiku, which the free plan does have, once each: both made a game that ran.
- The same text gives another game every time.
- A Claude account is only for people who are 18 or older. If a child has the ideas, an adult does the typing.

## What was tested

30 December 2026, by programs that press the key, not by people:

| Player | Games with this version | Reached the igloo |
|---|---|---|
| Perfect bot (sees every rock, jumps in time) | 200 | 200 |
| Beginner bot (a bit early or late, sometimes forgets) | 200 | 116 |

- It opened by double click and ran in **Microsoft Edge 157 and Chrome 159 on Windows**, with the network off.
- In the logged test runs it made 0 web requests. There is no web address in the file.
- One simulated phone screen (390 x 844, touch) worked.

## What was not tested, and what is not perfect

- **Not tested:** a real phone, Safari, Firefox, Mac, Linux, and sending the file by e-mail or WhatsApp.
- **No person has played it** in our test, and no child.
- The bear looks dangerous, but he caught the beginner bot in only 1 of 200 games.
- Two fish can sit on a rock. The last line of the end text touches the igloo.

## Licence

MIT, see [LICENSE](LICENSE). Use it, change it, share it.
