In my repo, you can find folders containing the prototypes for each week. Here is the [folder for week 3](https://github.com/rosemulazada/HCD-Nicolette/tree/main/prototype-week-3) and here is the [link to the live site](https://hcd-nicolette.vercel.app/prototype-week-3/prototype-week-3.html) if you don't feel like bothering with that. _Note that it only really works on the paragraph._


### In this prototype, I had the following functionality, briefly summarised;
- When you click a first and last word, they get highlighted to show where you are in the process. When you've finished selecting, it gets removed and replaced by the OS selection style. I had initially written a code that adds a custom selection style to each word but this conflicted with the OS selection and made it illegible.
- I added a clear button, because she expressed wanting to be able to clear the textarea.
- I added a placeholder and title to the clipboard for clarity, as well as gave it a border for distinction from the background.
- When you paste a text twice, it gets added under the previous pasted text instead of replacing it, allowing her to select more than one sentence from for example different paragraphs if my prototype would have those.
- I added a WebShare option for her on mobile, if I were to expand this further to mobile which I'd love to do, so she can share the text on WhatsApp with her grandson. I did not think it was worth it to make this functional for mobile as she does not use WhatsApp Desktop, and she uses Edge instead of Safari - so all it needed to do was work on mobile.
- When you share something be it with Twitter or WebShare/WhatsApp, it will always take the current value of the textarea, meaning it's always up to date - even if she were to edit the text herself using her Dragon speech software.
- When you hover over text, the cursor turns into a 'copy' cursor. This also should help to show her the difference in state.

### Questions
- Does the marked style for indication of where you are actually help her? Does she like this over what I had the last time? 
- Not a question, but something I want to observe; does she seem to have less trouble navigating and knowing where her cursor is now that I've given the textarea a border and given more feedback when she navigates the page?
- Is she pleased with the WebShare feature?

### How did we conduct this test?
On our laptops, we had to install the driver software for her Wacom Intuos tablet to make it work. This didn't take long and it seemed to work first try! Which was nice. She did not bring her own laptop so we opened our sites on a localhost/our own deployment.

## The results
### Answers to my questions
- She seemed delighted to see the marking style, she told me that this helps her keep track of what she'd done and that although she had not mentioned it the last time we tested, she did note that last time she couldn't see what she had clicked first and where she had started.
- She seemed to navigate quite effortlessly through the page - the hover effect allowed her to find back where she was nicely, and she did lose her cursor against the whiteness of the page but on her own laptop she uses a larger cursor which avoids this problem.
- She was really happy with the fact that she could finally share with her grandson on WhatsApp. But I wasn't really pleased, myself. She'd have to use her phone, and this website wasn't made for phone.. and if it was, she'd have to navigate the OS menu - I just wasn't happy about it. I wanted to make it simpler, and I did, as you can read in the last iteration page.


### Other findings
- I still hadn't applied this but a scroll function would really benefit her. I had been focused on making sure the selection and sharing was as seamless as could be, but I want to make sure I have this for her at the end. But two simple buttons for up and down scrolling seemed to be simple enough for her, this was the idea classmates and I both had.


### Ideas resulting from this for a future iteration, if given the possibility to test with her again
- Kevin seems to be the one inspiring me a lot during all of this.. he, and Yeliz as well, each had a sound-effect paired with the two clicks of the words to select a selection. This helped her a lot to be aware of where she is in the process. I think my site works fine for her without but a little extra never hurts! She said that it makes it memorable and easy to remember the order of events, and to recognise when something has gone right or wrong.
