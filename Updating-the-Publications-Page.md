# To update my Publications page on Website:

- Update mypubs.bib with new entry
- Add the key to the nocite parameter in the YAML header. For example:

```
---
title: "Publications"
output: md_document
bibliography: mypubs.bib
csl: year-ajae.txt
nocite: |
  @trujillo2012volatility, @ando2012optimal, @mallory2012market
---
```

- Knit: Click the 'knit' button in RStudio

- Front matter in .md document is missing so open publications.md in the root directory and type the following:

```
---
layout: page
title: Publications
comments: False
permalink: /publications/
---
```

# To Update pdf of Publications to Include

To generate pdf: 

- Change YAML "output: pdf_document"
- Comment out the .md r chunk with file.rename() in it at the bottom
- Uncomment the .pdf r chunk with file.rename() in it at the bottom
