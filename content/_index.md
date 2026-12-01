---
# Homepage. Each "- block:" below is one section of the page, in order.
title: ''
date: 2022-10-24
type: landing

sections:
  # Name, photo, short bio and links (edit them in content/authors/admin/_index.md)
  - block: about.biography
    id: about
    content:
      title: ''
      username: admin

  # News (edit data/news.yaml)
  - block: dpv-news
    id: news
    content:
      title: News
    design:
      columns: '1'

  # Publications (one folder per paper in content/publication/)
  - block: collection
    id: publications
    content:
      title: Publications
      count: 0
      filters:
        folders:
          - publication
    design:
      columns: '1'
      view: publications

  # Talks & posters (edit data/talks.yaml; hidden while the list is empty)
  - block: dpv-talks
    id: talks
    content:
      title: Talks & posters
    design:
      columns: '1'

  # Teaching (edit data/teaching.yaml; hidden while the list is empty)
  - block: dpv-teaching
    id: teaching
    content:
      title: Teaching
    design:
      columns: '1'

  # Photos (in assets/media/albums/demo/)
  - block: markdown
    id: gallery
    content:
      title: Gallery
      text: |-
        {{< gallery album="demo" >}}
    design:
      columns: '1'
---
