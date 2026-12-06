---
title: "Links for November 2026"
date: 2026-12-06T18:36:31Z
draft: false
---

- Rust Persistent Data Structures
  - [rpds](https://crates.io/crates/rpds)
    - Vector is kind of a [bitwise trie with bitmap](https://en.wikipedia.org/wiki/Bitwise_trie_with_bitmap), but complete, which allows vector length to act as the bitmap
    - ```rust
      use rpds::Vector;
      
      fn main() {
          let mut v1: Vector<i32> = Vector::new();
          let v1 = {
              for i in 0..60 {
                  v1.push_back_mut(i);
              }
              v1
          };
      
          let v2 = v1.set(51, 666).expect("expected index to be within bounds");
          assert_ne!(v1, v2);
      
          let v1 = {
              let mut v1 = v1;
              v1[51] = 666;
              v1
          };
          assert_eq!(v1, v2);
      }
      ```
    - With the default node size of 32 elements the immutable update copies $\log_{32}(n)$ vectors of up to 32 elements each
  - [imbl](https://crates.io/crates/imbl)
    - Similar to rpds, but seems more sophisticated
    - The vector structure this library has is a Relaxed-Radix-Balanced tree
      - Stucki, Nicolas, et al. ‘RRB Vector: A Practical General Purpose Immutable Sequence’. ACM SIGPLAN Notices, vol. 50, no. 9, Dec. 2015, pp. 342–54. DOI.org (Crossref), https://doi.org/10.1145/2858949.2784739 .
- [How to redraw a city](https://worksinprogress.co/issue/how-to-redraw-a-city/)
  - Two thirds of land owners in an area agree on a redevelopment plan, the redevelopment is financed via the increase in density. If there were 6 single family houses on separate land plots, they might get redeveloped as a single apartment house with 8 floors, 6 for existing families and 2 additional to finance the redevelopment.
  - For some practical examples see [World Bank's CASE STUDY LAND READJUSTMENT IN JAPAN](https://documents1.worldbank.org/curated/en/481571569562840686/pdf/Land-Readjustment-in-Japan-Case-Study.pdf)
- [You don’t need to work on hard problems](https://www.benkuhn.net/hard/)
  - > When I first graduated, I was afraid that if I worked with boring technology, I’d get bored. Instead, I learned it was possible—and fun—to optimize on other dimensions, or play a different game. Rather than competing for an A+ on a hard problem, I could try to solve an easy problem as quickly as possible (like Wave’s accounting), or find the easiest problem whose solution would be useful (like identifying Kenyan names), or hire a team to solve easy problems faster than I ever could myself.
- [The beauty of concrete](https://worksinprogress.co/issue/the-beauty-of-concrete/)
  - Argues that the amount of ornament in architecture decreased in the last century and that the "it became more expensive to supply the ornament" argument generally does not hold. More specifically, stonework seems to be the only material that became harder rather than easier to supply.
- [Monument Labs](https://www.monumentallabs.co/)
  - A startup that automates stone carving
  - Their [sculpture page](https://www.monumentallabs.co/artists) shows "robotic milling time" vs "hand finishing time" for some example statues.
  - Their [Carnegie Hall pediment](https://www.monumentallabs.co/work?project=Carnegie+Hall) restoration is pretty impressive.
- [The Decoherence Trap](https://maevyn.codes/decoherence)
  - > In fact, I would venture to say that most companies operate somewhere well below the Sweet Spot, and indeed operate in a continuous cycle where:
    >
    > 1. Decoherence grows to the point that no features can be completed in a reasonable amount of time.
    > 2. A large effort is made to reduce decoherence.
    > 3. The effort produces results and features begin shipping again at a slow-but-acceptable pace.
    > 4. The effort is not completed, or if it is, it still doesn't push us all the way to the Sweet Spot. Resources and focus are shifted, and the system begins to decohere again.
  - I don't fully buy the argument for the limits of recursive self-improvement, but the general logic of coherence/decoherence seems natural, it would be interesting to see this formalized and researched further.
