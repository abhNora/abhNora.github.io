---
# Leave the homepage title empty to use the site title
title: ''
date: 2024-02-01
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ''
      # Show a call-to-action button under your biography? (optional)
      # Two CV downloads (handled by layouts/_partials/hbx/blocks/resume-biography-3/block.html)
      buttons:
        - text: Download academic CV
          url: uploads/resume.pdf
        # No url yet: shows as a 'coming soon' button until the 1-page resume is uploaded
        - text: Resume (1 page)
          url: ''
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
         My research focuses on the validation of synthetic tabular data from a statistical perspective. I work on evaluating and comparing existing validation metrics, establishing guidelines for their correct use, and developing new measures that better capture the relationship between utility and privacy.
         
         A key part of my work involves exploring the full landscape of quality assessments in the synthetic data validation pipeline, including resemblance, utility, privacy, and their inherent trade-offs. My goal is to contribute to a rigorous, well-defined framework that helps researchers and practitioners evaluate synthetic data safely, effectively, and transparently.

         👉 Feel free to reach out — I love connecting with researchers and practitioners!  
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Publications
      text: ''
      # Main publications on the homepage; the full list is on the Publications page.
      count: 4
      filters:
        folders:
          - publications
      # Order set by `weight` in each publication: published first, then under review, then in preparation
      sort_by: Weight
      sort_ascending: true
      archive:
        enable: true
        text: See all publications
        link: publications/
    design:
      view: citation
  - block: collection
    id: software
    content:
      title: Software
      subtitle: R packages & Shiny apps
      text: ''
      count: 4
      filters:
        folders:
          - software
      sort_by: Date
      sort_ascending: false
      archive:
        enable: true
        text: See all software
        link: software/
    design:
      view: date-title-summary
  - block: collection
    id: talks
    content:
      title: Recent Talks
      text: ''
      # Most recent talks on the homepage; the full list is on the Talks page.
      count: 3
      filters:
        folders:
          - events
      sort_by: Date
      sort_ascending: false
      archive:
        enable: true
        text: See all talks
        link: events/
    design:
      view: date-title-summary
  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: 'The latest updates from across the site: talks, research stays, events, newsletter mentions and projects.'
      # Every dated page in these folders feeds the news automatically, newest first.
      count: 2
      filters:
        folders:
          - stays
          - events
          - attended
          - newsletter
          - updates
          - personal-projects
          - projects
      sort_by: Date
      sort_ascending: false
      archive:
        enable: true
        text: See all news
        link: news/
    design:
      view: date-title-summary
      spacing:
        padding: [0, 0, 0, 0]
  - block: markdown
    id: contact
    content:
      title: Contact
      text: |-
        📧 <a href="mailto:nora.amama@upc.edu?subject=Hello%20Nora">nora.amama@upc.edu</a>
        <span class="text-sm">· write from
        <a href="https://mail.google.com/mail/?view=cm&fs=1&to=nora.amama@upc.edu&su=Hello%20Nora" target="_blank" rel="noopener">Gmail</a> ·
        <a href="https://outlook.office.com/mail/deeplink/compose?to=nora.amama@upc.edu&subject=Hello%20Nora" target="_blank" rel="noopener">Outlook</a> ·
        <button type="button" onclick="navigator.clipboard.writeText('nora.amama@upc.edu').then(()=>{this.textContent='Copied ✓'})" class="underline">Copy address</button></span><br>
        📍 Carrer de Jordi Girona, 1-3, 08034 Barcelona, Spain
    design:
      columns: '1'
  - block: cta-card
    demo: true # Only display this section in the Hugo Blox Builder demo site
    content:
      title: 👉 Build your own academic website like this
      text: |-
        This site is generated by Hugo Blox Builder - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

        <a class="github-button" href="https://github.com/HugoBlox/hugo-blox-builder" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/hugo-blox-builder on GitHub">Star</a>

        Easily build anything with blocks - no-code required!

        From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
      button:
        text: Get Started
        url: https://hugoblox.com/templates/
    design:
      card:
        # Card background color (CSS class)
        css_class: 'bg-primary-300 dark:bg-primary-700'
        css_style: ''
---
