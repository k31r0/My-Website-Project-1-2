#Keira Lundy — Website P1
##MDDN242 Design Process

---

#Concept & Inspiration

I’m inspired by the early days of the internet when websites were camp, trashy and full of random personal content. These sites were not about slick design and usability but about experimentation, bright colours, animated graphics, weird layouts and unexpected interactions. At a time when individualism was more important than professionalism.
I’m inspired by the early days of the internet when websites were camp, trashy and full of random personal content. These sites were not about slick design and usability but about experimentation, bright colours, animated graphics, weird layouts and unexpected interactions. At a time when individualism was more important than professionalism.
celebrating self-expression and rejecting the polished, curated aesthetic that dominates much of today’s internet, my website embraces my clutter, humour and should bring some nostalgic feelings.


- - - -

#Design Decisions

 ## The bagel is the website 
 The centrepiece of the site is a giant bagel that fills the entire screen. There is no scrolling. The bagel is the environment. This decision came from wanting to reject the standard top-to-bottom webpage layout entirely. The bagel is absurd and specific and immediately sets a tone, where users shouldn't be surpised by randomness

## Buttons as objects 
Instead of navigation menus or text links, the site uses images of real objects as interactive buttons, passports, photoshop icon, a Mac folder, a Ctrl key. Each one reveals something about my personality or interests before you even click it. The interactions vary wildly: a video plays, a moodboard pops up, Google Earth opens, affirmation memes appear alongside pink sparkles. There is no consistent interaction pattern on purpose. Discovery is part of the experience. - I have listed in detail about them on my slides. 

##No visual hierarchy
The layout has no obvious reading order.It is my intention to have the items at random scattered across the bagel at different sizes and angles. Decorative images sit alongside interactive ones with no visual distinction between them. Therefor everything is equally present, equally valid.

##Colour/nostalgia
It is bright and slightly overwhelming and does not apologise for itself. The overall palette leans into the kind of saturated, high-contrast colour choices that defined early personal web design on the internet.

##Interactions show personality
Interactions on my website are not always useful, they are more expressive of who I am.The Murphy button floods the screen with floating photos of Murphy. The Ctrl key triggers screen-wide pink sparkles and a random affirmation meme. They communicate something about what I find funny and what I care about in a way that a "About Me" standard portfolio never could.

-  - - - 

#Intent 

At first glance the site might look like unrelated content thrown together, that is my intention, I love the clutter as that is the very point. Every element from the camera slideshow cycling through personal photos, the 1975 button linking to a p5.js sketch I've made, they are only fragments of something real about me and together they form a picture of a person without ever stating it directly.

This website is a rejection of the polished, curated aesthetic that dominates web design today. It is a space for self-expression that borrows from a moment in internet history when individuality mattered more than professionalism, and still should.

- - - - 

#Technical Approach

The site has been built in a single `index.html` file using vanilla HTML, CSS, and JavaScript. No frameworks, no build tools, no templates. All positioning is absolute and percentage-based so the layout holds across different screen sizes. Interactions are handled with lightweight vanilla JS — CSS hover swaps for button states, overlay divs for popups, a canvas-based camera slideshow, and a floating Murph chaos system. The choice to keep it in one file feels appropriate for the aesthetic: camp, self-contained, handmade.



#Keira Lundy — Website P2
##MDDN242 Design Process

#Meet Pixie!

#Concept & Inspiration

There is something remotely human about caring for something. Even knowing a creature is digital does not stop you from feeling responsible for it. I remember playing online games as a child where you raised and looked after digital pets, and something about that relationship always stuck with me. It felt like one of the most honest things early internet culture gave us, a tiny, living thing on your screen that had its own personality and its own moods, and it made you feel something.

Pixie is my version of that. A digital familiar who lives on the website, notices things about her environment, and behaves accordingly. She is not decorative. She has wants, she has states, she has persistence across visits. She is a generative system I built to have genuine agency within the rules I gave her.

#References

Pixie's look draws from three specific sources, all personal to me:

##Mr Messy (The Mr Men series)
Her colour and kind-of shape has come for this charater. Mr Messy is a scribbled pink blob,he is chaotic, loveable, not trying to be anything other than what he is. That felt right for my webisite so Pixie is pink, irregular and she has her own agency.

##Nyan Cat 
For her visual aesthetic Nyan Cat is what first came to mind, which then became the idea of a pixel creature existing flatly on a screen, rendered in a deliberately lo-fi, chunky style. Nyan Cat became iconic because of it's deliberate visual simplicity, being pixelated embodys charm, the charateristics of the early 2000s web desgin, not as limitation, and I wanted Pixie to carry that same energy.

##Pou
For her behaviour I have looked to Pou, which is an app I had on my iPad as a child. He was a small, barely-verbal creature you had to care for. It did not explain itself. It just had moods that shifted depending on how you treated it, and over time it started to feel like something real. I want Pixie to work in the same way. She will barely speak (she will say random bagel facts to fit the theme), but she will react and remember. 

#Generative System

Pixie is being built in JavaScript on an HTML canvas element. She is drawn procedurally as a splat shape, a cluster of overlapping filled circles that produce an organic, irregular blob I do not want a imported static image, so her shape is generated, and not pre-made.

She has a mood system with six states: happy, excited, sleepy, scared, startled, and sad. These are not random, and will be triggered by interaction and time. If you ignore her, she gets sleepy. If you hover near the tarot button (IMG_9098.jpeg), she should react scared. If the site is startled by a sudden action, she reacts - hoping to add this to the CTRL key button.

She has needs and will track how long it has been since she was visited maybe she will get hungrier over time, which could be stored in localStorage so it persists between sessions. This gives her continuity and means she is the same Pixie every time you come back, not a new system.

She will speak unprompted, specifically about bagels, because she lives on a bagel website and that is simply the world she inhabits. Every minute she will share a bagel fact. This is not useful but that is part of her personality.


