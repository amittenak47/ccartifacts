# ccartifacts

Interactive explainers on hyperbolic geometry, greedy routing, coloring the plane, frequency reuse, antenna interference, spacetime diagrams, the internal state of ciphers and the structure of AI chats.

Every page is plain HTML with inline JavaScript. There is no build step and nothing to install: open `index.html` in a browser, or browse the site at https://amittenak47.github.io/ccartifacts/.

`index.html` shows every explainer on one scrolling page, each in its own iframe. `assets/embed.js` is what lets a page sit in that frame: it hides the page's own navigation and reports its height so the frame fits. Every page still works on its own too.

## Contents

| Folder | Page | What it shows |
| --- | --- | --- |
| `ai-chat/` | `ai-chat-navigation.html` | A sample AI chat as a transit map with express lanes, seven ways to arrange a conversation, what each one sends to the model, measured weights between messages, max flow and min cut, merging two and three branches, vertex cover, NP-hardness reductions, claims that contradict each other, problems passed between groups of agents, a critique of "Problem Reductions at Scale", and Kurowire compared with a software factory |
| `cryptography/` | `cipher-latent-space.html` | The hidden state of AES-128, ChaCha20, Ascon, Keccak and RC4 mapped like a latent space, round by round: operation steppers, an AES trace and decryption of your own string, S-box tables, wide-trail formulas, measured avalanche, a trained distinguisher, what language models can see in ciphertext, and diffusion models compared with LWE |
| `hyperbolic-routing-lab/` | `index.html` | The full lab: saddle and pseudosphere, Poincaré disk coordinates, Möbius maps and Kleinberg's tiling, a live re-run of Kleinberg's greedy routing experiment, the Poincaré ball, coloring flat and hyperbolic planes, frequency reuse on a hyperbolic tiling, and Shannon capacity versus cluster size |
| `hyperbolic-geometry/` | `tree-in-poincare-disk.html` | A tree embedded in the Poincaré disk |
| | `hyperboloid-to-poincare.html` | Projecting the hyperbola t² − x² = 1 to the unit interval, landing at tanh(r/2) |
| `plane-coloring/` | `hex-lattice-distances.html` | The √3, √4 and √7 lattice walks, and why only the 7-color hex pattern is a valid unit-distance coloring |
| | `two-steps-60-degree-turn.html` | The √3·d walk with its exterior and interior angles |
| `wireless-interference/` | `two-antenna-interference.html` | Peak and null hyperbolas from two antennas |
| `spacetime/` | `minkowski-to-penrose.html` | A Minkowski diagram squeezed into a Penrose diamond |
| | `focal-difference-antenna-vs-spacetime.html` | The constant distance difference on antenna and spacetime hyperbolas, compared |

`assets/widget.css` holds the shared colors and type for the smaller pages, with light and dark themes.

`hyperbolic-routing-lab/src/` has the lab's JavaScript as separate files for reading: `core.js` (complex numbers, Möbius maps, Kleinberg's embedding), `net.js` (random networks and the three routing schemes) and `ui.js` (the page). The lab's `index.html` already contains all of it inline.

## Simulation notes

The routing experiment follows the setup in Kleinberg's paper: 50 nodes placed uniformly in a circle of radius √5, links between nodes at most 1 apart, and a minimum spanning tree embedded in the hyperbolic plane. Greedy routing runs over all links. Results vary from run to run; typical numbers are about 7–10% Euclidean delivery failure, 0% hyperbolic failure, and 80th-percentile stretch near 1.25 (hyperbolic) versus 4.0 (tree path). The paper doesn't say how its spanning tree was rooted, so the lab roots it at the tree's center node.

## References

- R. Kleinberg, "Geographic Routing Using Hyperbolic Space," IEEE INFOCOM 2007.
- E. Izgorodin, "Semantic Level of Detail for Knowledge Graphs," GRAAI @ WCCI 2026 ([arXiv:2603.08965](https://arxiv.org/abs/2603.08965)).
- A. Cvetkovski and M. Crovella, "Hyperbolic Embedding and Routing for Dynamic Graphs," IEEE INFOCOM 2009.
- H. Parlier and C. Petit, "Chromatic numbers for the hyperbolic plane and discrete analogs" ([arXiv:1701.08648](https://arxiv.org/abs/1701.08648)).
- E. DeCorte and K. Golubev, "Lower bounds for the measurable chromatic number of the hyperbolic plane" ([arXiv:1708.01081](https://arxiv.org/abs/1708.01081)).
- OpenAI, "The Euclidean plane is not five-colorable," preprint, September 23, 2026 ([summary](https://www.emergentmind.com/openai-math-explorer/results/158)). Not yet peer reviewed.
