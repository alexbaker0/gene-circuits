# Gene Circuit Lab

Classic gene regulatory network models you can play with:

- **Toggle switch** (Gardner, Cantor and Collins 2000): phase plane with nullclines, pulses that flip it, a hysteresis plot, and a Gillespie mode where molecular noise flips it on its own
- **Repressilator** (Elowitz and Leibler 2000): time series, phase portrait, and a map of where it oscillates from the exact Hopf condition
- **Feedback chains** (Goodwin 1965): why a three-stage loop needs a Hill coefficient above 8, and the secant condition sec(π/N)ᴺ for longer chains
- **Memory and conditioning** (after Biswas, Manicka, Hoel and Levin 2021): a small gene circuit that learns like Pavlov's dogs, with pre-tests, an unpaired control and extinction; plus a search of random Boolean networks for associative memory using the same protocol
- **Boolean networks**: the 11-node yeast cell cycle (Li et al. 2004) with all 2,048 states mapped to their attractors, plus knockouts; and Kauffman random networks with damage spreading

Live: https://alexbaker0.github.io/gene-circuits/

Single file: `index.html`. No build step.
