# $${\color{lightgreen}Light \space GreenWelcome to TriviBot!}$$

## Developers
Jacob Isakson

## Setting Up the Questions
Here's how it works, you will create a .json file, name it whatever you want. Below is an example:}

```diff
{
    "who dis?": {
        "answer": "misato",
        "image_url": "https://otakuusamagazine.com/wp-content/uploads/2020/05/misato-NGE-beer3.png",
        "timer": 10
    },
    "what's this?'": {
        "answer": "kiss",
        "video_url": "https://www.youtube.com/watch?v=B0rqswbOSdI",
        "timer": 30
    },
    "who am I?": {
        "answer":  "IDK"
    }
}
```
There are three possible fields to every question
1. answer - the correct response to the question (needed)
2. image_url or video_url - include an image or video with your question (optional)
3. timer - sets a time limit for that respective question (optional - will default to 30 seconds)

After entering all desired questions for this trivia, you are good to go!

## Controlling the Bot
There are many slash commands for TriviBot, but there are only 2 that are essential.
1. /join_trivia - Registers the user as a trivia participant and will keep track of that user's score
2. /ask_question - This command will only be available to the host. It takes the index of a question as an input and will send that to all participating user's DMs. 

You can discover what the rest of the commands do through the slash command descriptions.

## Features
Current Features include:
- Bonus points for being the only participant to answer correctly (5 points)
- Bonus points for being the only 3 or less participants to answer correctly (2 points)
- Scoreboard that displays after every round
- Image/Video attachment
