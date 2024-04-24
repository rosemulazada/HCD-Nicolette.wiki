In my repo, you can find folders containing the prototypes for each week. Here is the [folder for week 2](https://github.com/rosemulazada/HCD-Nicolette/tree/main/prototype-week-2) and here is the [link to the live site](https://hcd-nicolette.vercel.app/prototype-week-2/prototype-week-2.html) if you don't feel like bothering with that. _Note that it only really works on the paragraph._


### In this prototype, I had the following functionality, briefly summarised;
- On hover, a word gets bigger and gets a 'marked' style.
- You can select a sentence by clicking on two words. 
- If you then press on the 'copy' button, it will copy your text to the clipboard.
- If you then press on the 'paste' button, it will paste your text to the textarea on the right. You can edit this to your desire, Nicolette could for example do this using her Dragon speech software.
- If you press the 'tweet' button, your copied text will automatically open Twitter in a post. All you have to do then is hit 'post.'

### Questions
- How does she feel about the share button? Is this a feature she would like to see expanded upon?
- Does she like this for Twitter?
- What other applications does she frequently use for which she would like me to create this functionality?
- A feature I did not quite get around to getting to work, was to apply the marked style to all selected words. Can she understand where she is in the process as it is right now?


### How did we conduct this test?
On our laptops, we had to install the driver software for her Wacom Intuos tablet to make it work. This didn't take long and it seemed to work first try! Which was nice. She did not bring her own laptop so we opened our sites on a localhost/our own deployment.

## The results
She was very impressed by the addition of the marked style, but mostly what worked for her was the share button! She expressed a lot of concerns about desiring to share texts about geology with her grandson. I set out to make this possible, and though this is of course only an example because she wouldn't be sharing on Twitter with her grandson, I'm glad to see her so enthusiastic.

I used Twitter because it was the simplest to achieve for the sake of the prototype and I knew she used it. But I want to expand this.

### Answers to my questions
- She loved the share feature! She frequents Twitter, so for her, this was an amazing way to share content easily off the web. However she did express, when I asked, that she would like it for WhatsApp so she can finally share content from the web about ex. geology with her grandson.
- **A feature I did not quite get around to getting to work, was to apply the marked style to all selected words. Can she understand where she is in the process as it is right now?** She didn't say anything about my work, but she did remark a handful of times that there was not enough feedback. Even though this was because they had absolutely no initial marking on click or hover or anything of the sort, I think it would be beneficial to attempt to achieve my idea as well for clarity's sake.


### Other findings
- Others had a lot more feedback than I did. 'Copy' becomes 'copied', 'paste' becomes 'pasted', etc. I found this would help her a lot.
- I thought maybe other visual cues would be nice - how about little icons for each button?

### Ideas resulting from this
- I had an idea to make two buttons; one for scrolling up, one for scrolling down. I did not get around to making this. My classmate, Ferhat, however, did! And this worked excellently for her. I know now that this is a good idea to implement.
- Classmate Kevin attempted something with drag-and-drop functionality. Nicolette was instructed to click something, then she could move her cursor and drop the element to drop it and swap the two. I don't know if he had it so that when you click an element, it keeps holding onto it, meaning that you don't have to keep holding 'click' down, but that would be very nice. However, is simply requiring two clicks (one on the element you want to move, and the element it should swap with), not more practical?
- Sena Nur had a heading and paragraph on each page. If you press her 'down' button, it goes to the next 'page' with seemingly a scroll-snap?This is a nice way to display the scroll. I'm not sure it's a good example of how real websites work however, but it's certainly worth taking inspiration from.
- She has the desire to clear out a textarea before pasting again, even if pressing paste again will replace the old text. A 'clear' button may be best.
