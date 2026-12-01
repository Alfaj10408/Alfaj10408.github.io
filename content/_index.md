---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2026-10-07
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/alfaj-uddin-ahmed-cv.pdf
      headings:
        about: About
        education: Education
        interests: Research Interests
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: large
        shape: circle

  - block: focus-areas
    id: research
    content:
      title: Research
      subtitle: Three directions, one question
      text: |-
        How do learned systems fail, and how should we train and evaluate them so that those failures become
        measurable and fixable? Each direction below pairs a precise failure characterization with a method
        that targets it.
      items:
        - name: Teaching Vision-Language Models to Decline
          description: |-
            Vision-language models answer questions about images they were never shown, a failure
            termed *mirage*. TIDE (Training with Informative-Divergence Evidence) trains each question
            with its valid image and with a blank image, an in-domain wrong image, and an out-of-domain
            wrong image, where the target on the three counterfactuals is to decline. On a frozen
            held-out test, one fixed recipe lowers the invalid-evidence mirage rate on all 15 model–seed
            configurations over ten base models, from 0.450–0.882 to 0.029–0.181, and the reduction
            transfers zero-shot to MMStar (0.380 to 0.052). arXiv preprint; manuscript in final
            preparation for CVPR 2027.
          icon: hero/eye
          gradient: from-teal-500 to-emerald-500
          status: active
          topics:
            - VLM grounding
            - Abstention
            - LoRA on ten base models
          cta:
            text: Read the summary
            url: /publications/mirage-tide/
        - name: Temporal Information at the Spiking–Analog Interface
          description: |-
            Hybrid spiking–analog networks summarize event-camera spike trains before classification.
            Modeling that interface as a linear sketch shows rate readout from leak-free spiking
            front-ends cannot distinguish opposite-motion stimuli. MoHI accumulates polynomial temporal
            moments in extra registers, without extra spikes, and transforms linearly under affine time
            warps, enabling speed- and onset-invariant readout. Under review at ICASSP 2027.
          icon: hero/bolt
          gradient: from-amber-500 to-orange-500
          status: active
          topics:
            - Event cameras
            - Spiking networks
            - DVS-Gesture · N-MNIST · CIFAR10-DVS
          cta:
            text: Read the summary
            url: /publications/temporal-moments-snn-ann-interface/
        - name: Generative Augmentation for Pediatric Fracture Detection
          description: |-
            Dissertation work on ML for pediatric fracture and non-accidental trauma detection from
            radiographs, where a center may see only a handful of confirmed cases per year. The pipeline
            couples a mask-conditional latent diffusion model in a VQ-VAE latent space, with
            ControlNet-style conditioning on radiologist-delineated lesion masks, to transformer detection
            and few-shot classification. A multi-view fusion pilot (manuscript in preparation) established
            that cross-view max-fusion recovers recall but inflates false positives at the score level.
            IRB-approved data collection with pediatric radiology collaborators at Riley Hospital for Children.
          icon: hero/beaker
          gradient: from-rose-500 to-pink-500
          status: active
          topics:
            - Latent diffusion
            - Rare-event detection
            - Pediatric radiology
    design:
      layout: cards
      columns: 2

  - block: markdown
    content:
      title: How I work
      text: |-
        **Pre-registered decision gates.** Kill criteria are written before GPU budget is committed; seven
        research directions have been retired this way. **Null results are reported.**
        In the TIDE ablations, random wrong images matched the structured hard negatives, and the paper
        reports that result as it is.
    design:
      columns: '1'

  - block: collection
    id: publications
    content:
      title: Publications & Manuscripts
      text: Status labels are exact. Under-review and in-preparation work is listed as such until accepted.
      count: 0
      filters:
        folders:
          - publications
    design:
      view: citation

  - block: collection
    id: projects
    content:
      title: Selected Open-Source Projects
      text: Code on [GitHub](https://github.com/Alfaj10408).
      count: 6
      filters:
        folders:
          - projects
    design:
      view: article-grid
      columns: 3
      show_date: false
      show_read_time: false
      show_read_more: false

  - block: contact-info
    id: contact
    content:
      title: Contact
      subtitle: Open to research collaborations and Summer 2027 research internships.
      visit_title: Where I am
      connect_title: Reach me
      address:
        lines:
          - Weldon School of Biomedical Engineering
          - Purdue University
          - West Lafayette, IN, USA
      email: ahmed436@purdue.edu
      social:
        - icon: brands/github
          url: https://github.com/Alfaj10408
        - icon: brands/linkedin
          url: https://www.linkedin.com/in/alfaj-uddin-ahmed-0a5ab514a/
        - icon: academicons/google-scholar
          url: https://scholar.google.com/citations?user=mGQcwU4AAAAJ&hl=en
        - icon: academicons/orcid
          url: https://orcid.org/0009-0004-4991-6551
        - icon: brands/x
          url: https://x.com/AlfajUddin10408
      show_form: false
---
