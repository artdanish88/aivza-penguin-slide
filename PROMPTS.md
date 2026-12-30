# The 12 prompts, word for word

The game was made with **Claude Opus 5.6** on 30 December 2026. Each prompt is printed exactly as it was typed. 12 prompts, 297 words in all. Seconds = Claude's own time in our session. A chat on the website can be slower or faster; we did not measure that.

**Spoiler:** the video asks which version nobody can survive. The answer is on this page. Watch first if you want to guess: https://youtu.be/jn-3QB70iKo

**Honest:** the prompts after the first one were also written by Claude, in the role of a beginner, after it had looked at the recorded game and the counts. "My kid" in prompts 3 and 7 is part of that role. No child and no other person has played the game.

**Your game will look different.** The same text gives another game every time. Use prompt 1 to start, then say what is wrong in your own game.

Two test players, both small programs, not people: the **perfect bot** sees every rock and jumps in time. The **beginner bot** jumps a bit early or late and sometimes forgets.

## Prompt 1 of 12

**What was wrong before:** Nothing yet. This is the first order.

```text
Make me a game I can play in my browser. A little penguin slides down a snowy mountain on its belly. I press space to jump over rocks and I catch fish. Make it look beautiful. Put everything in one HTML file that works when I double-click it. I have never written code, so give me the finished file.
```

59 words, 62 seconds.

## Prompt 2 of 12

**What was wrong before:** It ran at the first try, without an error. But when the penguin gets faster, it flies so far down the hill that it lands on rocks that are not in the picture yet. A bot with perfect timing crashed in 200 of 200 games (its best game lasted 100 seconds).

```text
After a while I land on rocks I could not even see. That is not fair. And the jump feels like floating.
```

22 words, 13 seconds.

## Prompt 3 of 12

**What was wrong before:** The rocks are fair now: the same bot reached the 3 minute limit in 200 of 200 games. But one touch and it is over, and dark rocks are hard to see in front of dark trees.

```text
One touch and it is over, that is too hard for my kid. Give me three hearts. And I can hardly see the rocks in front of the trees.
```

29 words, 12 seconds.

## Prompt 4 of 12

**What was wrong before:** Three hearts, a short safe time after a bump, rocks with a bright rim. Our beginner bot now lasts 80 seconds instead of 22 (median). But the game is silent.

```text
It is so quiet. Add happy music and sounds, and a button to turn them off. Also save my best score.
```

21 words, 25 seconds.

## Prompt 5 of 12

**What was wrong before:** Music, sounds, a sound button and a best score. A mistake that was there since version 1 shows up: if you keep hitting space, the next game starts at once and you see your score for only 0.1 to 0.17 seconds.

```text
When I lose, I am still pressing space, so a new game starts before I can read my score. Fix that please.
```

22 words, 7 seconds.

## Prompt 6 of 12

**What was wrong before:** The score now stays for at least 1.65 seconds. But after a minute nothing new happens.

```text
After a minute it is always the same. Surprise me with something new in the game.
```

16 words, 22 seconds.

## Prompt 7 of 12

**What was wrong before:** Claude chose by itself: a golden star with a rainbow trail that breaks rocks, and a sky that goes from sunset to northern lights to morning. (The sun shines at night. We saw that only later.) Now the wish that broke everything.

```text
My kid says a polar bear should chase the penguin!
```

10 words, 14 seconds.

## Prompt 8 of 12

**What was wrong before:** Only a dark blue page with the title. Space does nothing. The error, for people who like to know: "Cannot access 'gap' before initialization". The game asked for the distance to the bear before that distance existed. You do not need to know this to repair it.

```text
Now the game is gone. I only see dark blue and nothing happens when I press space.
```

17 words, 9 seconds.

## Prompt 9 of 12

**What was wrong before:** The game runs again, and the bear runs too. But he gets a little faster all the time. The perfect bot never touched a rock and was caught in 60 of 60 games, at the latest after 148 seconds. Nobody can win this version.

```text
The bear always catches me, even when I don't hit a single rock. He should only get close when I make a mistake.
```

23 words, 13 seconds.

## Prompt 10 of 12

**What was wrong before:** Too much of a fix: in 100 games with the beginner bot the bear caught nobody. He is decoration.

```text
Now the bear never catches me, he is just decoration. Make him dangerous again, but fair. And I want to win: put an igloo at the end.
```

27 words, 19 seconds.

## Prompt 11 of 12

**What was wrong before:** An igloo at 900 metres, a bar that shows the way, and confetti. The perfect bot wins 100 of 100 games, the beginner bot 60 of 100. But on an upright phone screen the rocks come very late, the sun shines at night, and the end text covers the igloo.

```text
On my phone I see the rocks much too late. Also the sun is shining in the middle of the night, and at the end the text covers the igloo.
```

30 words, 22 seconds.

## Prompt 12 of 12

**What was wrong before:** A moon at night, and a phone screen shows as much of the mountain as a PC. The end text moved up, but its last line still touches the igloo. And the bear still catches nobody.

```text
The bear looks scary but he still never catches me. If I hit two rocks close together, he should get me.
```

21 words, 9 seconds.

## After prompt 12

Final version. In 200 games the bear caught the beginner bot once. So this wish was never really fulfilled: he mostly looks dangerous. The beginner bot reached the igloo in 116 of 200 games, the perfect bot in 200 of 200.
