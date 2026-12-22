---
layout: default
title: About CAOS
nav_title: About
permalink: /about/
description: The CAOS mission and team.
---

The Center for Accessibility and Open Source is a disability-led open-source organization, with the accessibility of open source being its single mission.

---

## Vision

A world where open source drives disability equity.

---

## Mission Statement

With the goal of expanding opportunities and inclusion for people with disabilities globally, the Center for Accessibility and Open Source supports the creation of accessible open-source projects through explicit disability inclusion in mainstream open-source communities. We are equally committed to supporting the visibility and sustainability of communities developing open-source assistive technologies.

---

## Our Story

CAOS was founded by Dr. Joshua A. Miele, whose work at the intersection of blindness, technology, and open source led to the recognition that no organization existed to champion accessibility as a first-class value in the open-source world. CAOS is based in the San Francisco Bay Area and built on a global community of contributors and collaborators.

> "We need to build a future in which the educational and economic opportunities promised by open source are also open to people with disabilities."
> — Dr. Joshua A. Miele, CAOS Founder

---

## Officers and Board Members

{% assign leaders = site.leadership | sort: "path" %}
{% for leader in leaders %}
  {% include leadership-card.html leader=leader %}
{% endfor %}

---

## Advisory Board

The CAOS Advisory Board is a group of volunteers from disability and open-source communities across all demographics and identities. Advisors provide strategic counsel and help connect CAOS with their communities. Learn more about the advisors and how to join on the [CAOS Advisory Board]({{ "/advisory-board/" | relative_url }}) page.
