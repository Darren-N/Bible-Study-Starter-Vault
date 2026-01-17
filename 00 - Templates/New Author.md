---
Tags:
  - "#resource/author"
---

# <% tp.file.title %>

# About

# Writings
```base
views:
  - type: table
    name: Works
    filters:
      and:
        - file.hasLink(this.file)
    order:
      - Status
      - file.name
      - Started
      - Finished
      - Rating

```

<% tp.file.move("02 - Resources/04 - Authors/" + tp.file.title) %>