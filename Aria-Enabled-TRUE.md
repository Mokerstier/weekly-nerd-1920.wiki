A short story about ARIA and how to design with visually impaired users.

At the final stage of the MINOR: Web-development CMD Hogeschool van Amsterdam, 
I had the chance of working for one of the most underrepresented target audience you can imagine.
The visually impaired. However designers seem to assume this audience is relatively small the opposite is true (2.2 billion people of the 7.6 billion people on earth) 
([WHO - 2018](https://www.who.int/news-room/fact-sheets/detail/blindness-and-visual-impairment)).
Imagine all these people not being able to surf the web because designers act like they don't exist. 

Especially at this time when COVID-19 is restraining our daily routines. A simple schedule with your hairdresser becomes an online event. But how about blind people? They need haircuts, groceries or other online shopping. And while restraints are lifted and more public occasions are being re-opened, most of them require reservations online.

> “Make your product accessible 
>
> by making some things unaccessible”

Then [Q42](https://www.q42.nl/) with [Rijksmuseum - Amsterdam](https://www.rijksmuseum.nl/) as their client approached us with the following problem:
Their ticketflow wasn't quite accessible, or actually not accessible at all. At this time it was impossible for people that can't see the screen to successfully interact with their design. 

When a ticketflow is as complex as the one of the Rijksmuseum, the problem was to big for a bunch of aria labels to seal the deal. Making use of ARIA labels is one thing but making, in this case, a ticketflow user-friendly and an pleasant experience that's another cook*.

> "That's another cook" - Louis van Gaal
>
> [Famous quote from Louis](https://www.youtube.com/watch?v=FVVkBr_Cgwk)

When we started to work on this project we roughly started by making the ticketflow as Q42 designed it (linking it to a dataset etc.) and decide to refactor along the way. When we had a rough basis of the entire flow (1 week of intense labor) we started to make sketches of alternative flows. Taking in account the most difficult parts of the flow: The step to pick a date and time slot, and the ticket selection step. In their current design they had combined the date picker with extra-options such as donation possibility and additional multimedia tour. We decided that these extra options would best be served on a different step to relieve the user with one primary action per screen.

We started digging in ARIA and how to properly use it. We discoverd the following useful ARIA labels:
* `aria-describedby`
* `aria-labelledby`