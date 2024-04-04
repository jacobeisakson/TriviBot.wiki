# Welcome to TriviBot!

## Developers
Jacob Isakson

## Setting Up the Question Bank
Here's how it works, you will create a .json file, name it whatever you want. Below is an example:
```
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