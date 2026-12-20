---
title: 'Blog'
layout: single
permalink: /blog/
author_profile: true

excerpt: >
  Project journals, mathematical problems, applied methods, and research
  on operational analytics and forecasting.

header:
  overlay_image: /images/piter.jpg
  overlay_filter: 0.5
---

{% for section in site.data.blog_sections %}
- [{{ section.title }}](#{{ section.id }})
{% endfor %}

{% for section in site.data.blog_sections %}
## {{ section.title }}
{: #{{ section.id }}}

{{ section.description }}

{% assign entries = site.pages | where: "blog_section", section.id | sort: "blog_date" | reverse %}
{% for entry in entries %}
### [{{ entry.title }}]({{ entry.url | relative_url }})

*{{ entry.blog_date | date: "%-d %B %Y" }}*

{{ entry.excerpt }}

{% endfor %}
{% if section.id == "project-research" %}

### IQ-Analyse-Tool Research Timeline
{: #iq-analyse-tool-research-timeline}

Read the research notes in numbered order. Each note records its date and
the status of the work. The next stages are planned for 2027, with dates
to be added as the notes become available.

| Note | Date or status | Focus |
|---|---|---|
| 01 | 20 December 2026 | **Defining the Forecast Target.** Target definition, mathematical derivation, and a hypothesis for Jupyter. |
| 02 | Research starts January 2027 | **Exploring the Data.** Check data quality, examine the distributions of case counts and gap days per case, and study changes in their means and variances. |
| 03 | Planned for spring 2027, after note 02 | **Testing the Forecasting Hypothesis.** Compare direct and separate forecasts across historical cutoffs and report the paired errors. |
| 04 | Planned for spring 2027, after note 03 | **Comparing Statistical and Machine Learning Models.** Evaluate candidate models against the baselines and document the choice and its limitations. |

The project [roadmap]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }}#2027-roadmap)
sets out the target for prototype integration and a review with the AI and
Machine Learning team by summer 2027.
{% endif %}
{% endfor %}
