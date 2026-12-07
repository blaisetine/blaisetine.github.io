---
layout: archive
title: "ORCAS Lab"
permalink: /lab/
author_profile: true
---

<img class="lab-hero" src="/images/orcas-banner.svg" alt="Vortex GPU architecture: the GPU core pipeline above a chip with GPU, CPU, and NPU">

The **Open-Source Research in Computer Architecture and Systems (ORCAS)** lab at UCLA builds open GPU hardware and software, and uses it to explore new GPU architectures for AI, graphics, and ray tracing. Our main platform is [Vortex](https://vortexgpgpu.github.io/), a full-stack, open-source RISC-V GPU. Students at every level, from first-year undergraduates to PhD candidates, make real research contributions on it.

## People

### Current Students

* Yanggon Kim
* Chengxuan Wang
* Nikhil Rout
* Jacob Leigh
* Xinle Song
* Mingxin Liu
* Pritam Mukhopadhyaya
{: .people-list}

### Former Students

* Kuan Fu Chen
* Mark Diaz
* Sagar Jain
* Brandon Kam
* Jacob Levinson
* Randall Liu
* Swastik Purathepparambil
* Injae Shin
* Michael Srouji
* Chenchen Tang
* Alex Tao
* Georgios Triantafyllou
* Nathan Wei
* Eliot Yoon
* Steve Zang
{: .people-list}

## Join ORCAS

We welcome students who want to build real hardware and software. Projects span GPU architecture, compilers, and open-source hardware, and most build on Vortex, so your work runs on a real GPU stack you can modify end to end.

- **Undergraduates** can join for credit through **CS 199** (Directed Research in Computer Science).
- **Master's students** can carry out their **M.S. capstone project** or **M.S. thesis** (CS 598) in the lab.
- **Prospective PhD students** should apply to the [UCLA Computer Science PhD program](https://www.cs.ucla.edu/graduate-admissions/) and mention ORCAS in their application.

Taking CS M151B, CS 254A, or CS 259 is a good way to prepare. To get started, email me at [blaisetine@cs.ucla.edu](mailto:blaisetine@cs.ucla.edu) with your CV, the program you plan to enroll in (CS 199, capstone, or thesis), and a short note about what you would like to work on.

## Lab Publications

{% assign pubs = site.publications | where: "lab", "orcas" | sort: "date" | reverse %}
{% for post in pubs %}
  {% include pub-item.html %}
{% endfor %}
