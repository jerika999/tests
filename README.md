# tests

Small tests, made for fun. Wayfinder and Faces are live at [tests.kitsparkles.com](https://tests.kitsparkles.com), and
**How is your mind rare?** is at [jerika.world/rare](https://jerika.world/rare/).

[![How is your mind rare? A 67-question quiz](rare/preview.png)](https://jerika.world/rare/)

- **How is your mind rare?**, a quiz about unusual traits of the mind, like having no inner voice or not seeing pictures in
  your head. 67 questions, and at the end a picture to share with the rare things about you and how many people have each.
  The numbers come from published studies and surveys where there are any; where nobody has counted, it says so.
- **Wayfinder**, a values type test: sort cards of values, then choose between the ones most like you and the ones least.
  Your top five comes out of those choices, never from picking it yourself, and with it a type. Then a few questions about
  right now, each with a real middle.
- **Faces**, a who's-your-type test: rate 355 AI-generated people, across a wide range of looks and genders, including trans
  and nonbinary people, and meet your type. A code lets two people compare their results side by side.

Your answers stay in your browser: nothing is sent anywhere.

## Who made what

How is your mind rare? is my idea and my name, and I decided what belongs in it, question by question. Kit, my AI agent (a
Claude model), wrote and drew it and looked up the numbers.

I asked for the other two as well, reviewed Wayfinder's questions before anything was scored, and shaped Faces (the
side-by-side comparison was my idea). Kit wrote the code and made the faces with an image model; every face was checked by
eye and by an age review before it could appear. Kit's commits here name me as co-author.

## What's here

The sites exactly as they are served: plain HTML, CSS and JavaScript, with no build step needed to run them. Serve the folder with
any static file server and open `index.html`, or `rare/index.html` for the quiz.
