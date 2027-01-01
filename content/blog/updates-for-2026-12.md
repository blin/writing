---
title: "Updates for December 2026"
date: 2027-01-01T16:42:59Z
draft: false
---

- [Abstraction, intuition, and the “monad tutorial fallacy”](https://byorgey.wordpress.com/2009/01/12/abstraction-intuition-and-the-monad-tutorial-fallacy/)
  - > the week of struggling through details was a necessary and integral part of forming Joe’s Burrito intuition, not a sad consequence of his failure to hit upon the idea sooner.
  - I am worried that learning with LLMs results in shallower learning, precisely because there is less struggle. I would guess that the struggle creates lots of mental nodes in the exploration, and connects these nodes in a dense network. When LLMs give you answer, even if the answers are correct, fewer mental nodes are created and there are fewer connections between them.
    - See [How to write good (spaced repetition) prompts by Andy Matuschak](https://andymatuschak.org/prompts)
  - See also https://supermemo.guru/wiki/Myth:_Google_makes_memorization_obsolete
- [Avoid Public Functions Calling Other Public Functions](https://matklad.github.io/2026/10/29/pub-calls-pub.html)
  - Generally good advice, but also
  - > You shouldn’t be mocking your methods, you should mock your IO.
    - This point is similar to [[Testing Without Mocks: A Pattern Language]]
    - I thought that Golang have picked up on this idea, but the advice in https://go.dev/wiki/CodeReviewComments#interfaces is broader
      - > Do not define interfaces on the implementor side of an API “for mocking”; instead, design the API so that it can be tested using the public API of the real implementation.
- ["What it means to be open" by Lu Wilson at Heart of Clojure 2024](https://www.youtube.com/watch?v=MJzV0CX0q8o)
  - Reminded me of [Working in the open ≠ comms](https://gilest.org/notes/2026/open/)
- [Collections: The Fate of Classics](https://acoup.blog/2026/12/04/collections-the-fate-of-classics/)
  - Why does it behoove us to think of the Roman empire (and to fund institutions that think of the Roman empire)? Read more to find out!
  - The regular reminder of Ancient China being a peer to Ancient Rome is something I appreciated in this article.
- [Fireside Friday, December 11, 2026 (On ‘Western Civilization’)](https://acoup.blog/2026/12/11/fireside-friday-december-11-2026-on-western-civilization/)
  - > What we have here, thus, are fundamentally ‘fuzzy’ sets: these cultures are clearly related to each other, progressively less as we move further away from any starting point and thus any exercise in line-drawing is fundamentally arbitrary. I think there is a colorable argument for including the Islamic World within this Greco-Latin tradition, but I think I would split them myself: a Greco-Latin tradition (in term divisible into a Latin half and a Greek half by the Middle Ages) and an Arabic-Persian tradition (which draws from Greece and Rome but also pre-Islamic Arabic culture and Persia’s own ancient political traditions, all of which are within the ‘western civilization’ bucket). However, if that is the division it would be crucial to remember that the Arabic-Persian tradition is not some mirror opposite of the Greco-Latin tradition but in fact a very close sibling which shares more than divides.
- [Functional options for friendly APIs](https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis)
  - This is a cute solution for the specific combination of Go limitations. Of TIOBE top 20 only maybe Java and C do not have language-level idiomatic solutions to the same problem (no sum types, no default values in structs).
- [Adobe Must Die.](https://www.youtube.com/watch?v=5Xhs11FMI0w)
  - I long had a hunch that big companies are bad for the world, but this video puts it into a much stronger focus, I now see monopoly effects everywhere.
  - [The curse of bigness by Tim Wu](https://search.worldcat.org/title/1029205194) is one of the sources for the video, and goes much deeper into the history of monopoly and anti-monopoly. Fun fact, anti-monopoly laws in the US used to work! See https://en.wikipedia.org/wiki/Standard_Oil#Breakup for an example.
    - See also https://en.wikipedia.org/wiki/New_Brandeis_movement
    - The book ends by talking about enforcing existing laws for mergers and acquisitions and also performing breakups in the presence of https://en.wikipedia.org/wiki/Market_concentration , which I am in favour of, but am not sure if it is sufficient.
    - Number of employees should be a merger/breakup consideration, including contractors. Companies compete not only fore the consumers, but also for employees, and fewer larger companies means less competition in hiring. https://en.wikipedia.org/wiki/High-Tech_Employee_Antitrust_Litigation is a classic example of few large companies in an industry organizing to suppress wage growth. My hunch is that no company should have more than ten thousand employees.
    - Revenue should be a merger/breakup consideration. Revenue is a proxy for power, and limiting power is a pre-requisite for any of the anti-monopoly laws working in the first place.
    - There is power over consumers, power over employees and power in general, all are worth limiting.
