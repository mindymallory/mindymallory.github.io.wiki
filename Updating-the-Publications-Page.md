# To update my publications:

- Update mypubs.bib with new entry
- Add the key to the nocite parameter in the YAML header. For example:

```
---
layout: page
title: "Publications"
bibliography: mypubs.bib
csl: year-ajae.txt
nocite: |
  @trujillo2012volatility, @ando2012optimal, @mallory2012market
---
```

- Knit

```
library(knitr)

filename = 'publications.Rmd'

# Knit and place in root directory.
  output = paste0(sub('.Rmd', '.md', filename))
  knit(paste0("_drafts/",filename))

```
- Front matter in .md document is missing so open publications.md in the root directory and type the following:

```
---
layout: page
title: Publications
comments: False
permalink: /publications/
---
```