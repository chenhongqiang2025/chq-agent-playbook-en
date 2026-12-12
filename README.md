# CHQ Agent Playbook · EN — From Idea to Production

A structured, compiled reference playbook: a five-phase, thirteen-step path for taking one agent from idea to production in a large enterprise. Compiled from a public Anthropic FDE field article; non-official.

## Structure

```
web-public/
├── index.html            # access gate
├── main.html            # playbook body (5 phases · 13 steps · 6 redrawn schematics)
├── appendix/
│   ├── sources.html      # primary source + further reading + acknowledgements
│   ├── glossary.html     # bilingual term table
│   └── legal.html       # adaptation, attribution, copyright boundaries
├── assets/
│   ├── css/site.css      # CHQ dark high-end master style
│   ├── js/auth.js        # front-end demo gate (SHA-256, no plaintext password)
│   ├── js/nav.js         # TOC scroll highlight
│   └── img/              # local background imagery
├── .nojekyll
└── README.md
```

## Preview locally

Serve `web-public/` with any static server and open `index.html`. The gate uses the shared CHQ demo account; the password is maintained in the CHQ portal entry memo and is not written into this repository.

## Boundaries

- Body text is a recompiled summary; diagrams are redrawn schematics, not original artwork.
- Original authorship and copyright remain with the original author and Anthropic.
- See `appendix/legal.html` and `appendix/sources.html`.

## Copyright

Copyright © 2026 CHQ Company. All rights reserved.
Compiled & Architected by Richard Chen.
