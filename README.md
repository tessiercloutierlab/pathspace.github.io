# PathSpace website (draft)

One-page static site: plain HTML and CSS, no build step and no scripts.

- `index.html`: all sections, in English.
- `fr/index.html`: the same page in French. The two files are kept in step by hand: a change to one is made in the other. The FR / EN button in the header switches between them.
- `css/site.css`: styles (white ground, dark text, one teal accent). Type is Source Serif 4 for headings and Source Sans 3 for the rest, served from the site (SIL Open Font License 1.1).
- `assets/img/`: photographs and cell maps (real tissue and real spatial transcriptomics data).
- `assets/img/schematic/`: the drawn tissue tiles of the two step-by-step figures. They are illustrations, not data.

Draft: `index.html` and `fr/index.html` carry `<meta name="robots" content="noindex">`. Remove it from both at launch.
