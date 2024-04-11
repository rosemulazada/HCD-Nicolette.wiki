In my repo, you can find folders containing the prototypes for each week. Here is the [folder for week 1](https://github.com/rosemulazada/HCD-Nicolette/tree/main/prototype-week-1) and here is the [link to the live site](https://hcd-nicolette.vercel.app/prototype-week-1/prototype-week-1.html) if you don't feel like bothering with that. _Note that it only really works on the first paragraph._

## The what and how

### In this prototype, I had the following functionality, briefly summarised;
- **On hover, a word gets larger.** This is done because she struggles to specifically select words, and websites don't usually support a large font-size: I wanted to simulate the problem with websites and how a potential 'software' (although that is of course not what we're making) could help solve this without needing to adapt further. We were encouraged to add a bit of nonsense, and this was my version of that.
- **Once something is selected, you can press the 'K' key on your keyboard (K for kopieëren, the Dutch verb for copy) and the text will automatically get added to the clipboard.** I did this because she said that she was okay with shortcuts under some circumstances, on the condition that it should be one keypress. I wanted to experiment with this and see how comfortable it was for her.
- **There is a - though not currently entirely functional - button for pasting.** I intended to do this with a keypress as well, but kept it a button for now. 

### Questions
I had a couple questions going into this. 
- Can she hover using her Wacom tablet? I found out quickly that she indeed can, she essentially only clicks by pressing her stylus to the tablet. This is what is registered as a click. Hovering over the tablet with the stylus is what allows her to move the cursor, and thus enables her to hover.
- Is the text enlargement feature nice, and if it is, would you still like the text to be bigger? She did say that she liked the text enlargement. It made it easier for her to see what specifically she was selecting. 

### How did we conduct this test?
On our laptops, we had to install the driver software for her Wacom Intuos tablet to make it work. This didn't take long and it seemed to work first try! Which was nice. She did not bring her own laptop so we opened our sites on a localhost/our own deployment.

## The results
1. **The text enlargement:** She found the text-enlargement to come quite naturally and found it nice to see where specifically she had her cursor; this was important to her. She found that it added a meaningful addition.
2. **Shortcuts:** As mentioned above, I experimented with a shortcut on the keyboard, wanting to see how she would react to this. As also mentioned before, I made sure to make this one keypress. This seemed to still not be very comfortable for her. She requested to have a button on the screen to press for this functionality. I was glad to get a clear idea of how she experiences this; she was open to it, she tested, and she found that she still didn't like it - which I know now for my second iteration.
3. **The paste button:** As is not surprising following the second result, she liked the paste button. This was simpler for her.

### Answers to my questions
- **Can she hover using her Wacom tablet?** I found out quickly that she indeed can, she essentially only clicks by pressing her stylus to the tablet. This is what is registered as a click. Hovering over the tablet with the stylus is what allows her to move the cursor, and thus enables her to hover.
- **Is the text enlargement feature nice, and if it is, would you still like the text to be bigger?** She did say that she liked the text enlargement. It made it easier for her to see what specifically she was selecting. 

### Other findings
1. She makes her cursor bigger on her screen. I could do this on my laptop next time we test to simulate how she navigates on her own laptop.
2. I observed that she has buttons on her tablet, from experience with tablets myself I know that these can be mapped to encompass features such as pasting and copying.. as well as scrolling, I believe.
3. A re-iteration of what I found during the enlargement test; she finds it important to know where her cursor is. This also ties into the fact she has her cursor bigger on the screen.

### Ideas resulting from this
- Other students highlighted the text when it was selected. I could do something like this, too, to make it all a bit clearer for her where she is in the process.
- Add text that signify what she has copied..? Maybe 'Currently copies: [range of words]'. Or, 'You copied your text successfully!' etc. etc.

### Nicolette's other request
She would like to see something about scrolling next week.