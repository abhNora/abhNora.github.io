---
title: 'Experience'
date: 2023-10-24
type: landing

design:
  spacing: '5rem'

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: resume-experience
    content:
      username: admin
    design:
      # Hugo date format
      date_format: 'January 2006'
      # Education or Experience section first?
      is_education_first: false
  - block: collection
    id: stays
    content:
      title: Research stays & visits
      text: ''
      count: 0
      filters:
        folders:
          - stays
      sort_by: Date
      sort_ascending: false
    design:
      view: date-title-summary
  - block: collection
    id: attended
    content:
      title: Conferences & events
      text: ''
      count: 0
      filters:
        folders:
          - attended
      sort_by: Date
      sort_ascending: false
    design:
      view: date-title-summary
  - block: markdown
    id: societies
    content:
      title: Professional societies
      text: |-
        Member since 2025 of the [Royal Statistical Society (RSS)](https://rss.org.uk/), the [BIOSTATNET Network](https://biostatnet.com/en/), the [Sociedad de Estadística e Investigación Operativa (SEIO)](https://www.seio.es/home/), the [Societat Catalana d’Estadística (SoCE)](https://soce.iec.cat/) and the [Association for the Advancement of Artificial Intelligence (AAAI)](https://aaai.org/).
    design:
      columns: '1'
  - block: resume-skills
    content:
      title: Skills & Hobbies
      username: admin
    design:
      show_skill_percentage: false
  - block: resume-awards
    content:
      title: Awards
      username: admin
  - block: resume-languages
    content:
      title: Languages
      username: admin
---
