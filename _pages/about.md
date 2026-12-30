---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


# 🔥 About Me

- Current research mainly includes **AI for Lithium Battery Design and Optimization**.

- Familiar with **machine learning potential (MLP)** and common computer program language and tools such as **Python, MATLAB, R and Pytorch**.



# 🔥 News
- *2023.07*: Individual website Building.
- *2025.07*: **Graduation from NPU and QMUL**.
- *2025.09*: Begin study at PKUSZ. 
- *2026.06*: **Reusability report: Exploring the utility and extensibility of an integrated modelling framework for liquid electrolyte design** was accepted by **Nature Machine Intelligence** as co-author.
- *2026.11*: **AI-Driven Cross-Scale Simulation of Lithium Batteries** was accepted by **ACS Nano**, as **co-first** author.
- *2026.12*: One Research paper is under review, as **co-first** author.

# 📝 Publications 
[1] **Nat Mach Intell 8, 1251–1260 (2026)**, https://doi.org/10.1038/s42256-026-01277-x.

[2] **ACS Nano 20, 32828−32876 (2026)**, https://doi.org/10.1021/acsnano.6c15838.

[3] **Under Review**.



# 🎖 Honors and Awards
- *2022.10* Northwestern Polytechnical University **Second Scholarship**. 


# 📖 Educations
- *2021.07 - 2025.06*, BEng Materials Science and Engineering, Northwestern Polytechnical University & Queen Mary University of London. 
- *2025.09 - 2028.06*, MSc Materials Physics and Chemistry, Peking University (Shenzhen Graduate School).



# 💻 Internships
- 2026.7-2026.8 Science and Technology Comittment, *Huairou District*, Beijing.

# 🔥 Trip Trajectory Gallery 2026
<style>
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);   /* 关键：一行固定 4 张 */
  gap: 12px;
  margin: 1.5rem 0;
}
.gallery-item {
  margin: 0;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  background: #fff;
}
.gallery-item img {
  display: block;
  width: 100%;
  height: 160px;          /* 缩略图统一高度，可按需调整 */
  object-fit: cover;      /* 裁剪填充，不变形 */
}
.gallery-item figcaption {
  padding: 6px 8px;
  font-size: 0.8rem;
  color: #555;
  background: #f8f8f8;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  min-height: 2.6em;   /* 让有标签和没标签的 caption 高度一致，视觉更齐 */
  justify-content: center;
}
.gallery-tag {
  display: inline-block;
  background: #eef2f7;
  color: #4a5568;
  font-size: 0.68rem;
  padding: 1px 5px;
  border-radius: 4px;
  margin-right: 0;     /* 原来给的是 4px，改成 0，因为现在是上下排 */
}
/* 窄屏时自动降为 2 列，避免手机上一行挤 4 张 */
@media (max-width: 768px) {
  .gallery-grid { grid-template-columns: repeat(2, 1fr); }
}
</style>

<div class="gallery-container">
  <div class="gallery-grid">
    {% for item in site.data.gallery %}
      <figure class="gallery-item">
        <img src="{{ item.image | relative_url }}" alt="{{ item.alt }}" loading="lazy">
        {% if item.caption %}
          <figcaption>{{ item.caption }}</figcaption>
        {% endif %}
      </figure>
    {% endfor %}
  </div>
</div>
