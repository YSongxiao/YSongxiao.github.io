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

# Welcome to my homepage!
I received my Ph.D. from [Institute of Science Tokyo](https://www.isct.ac.jp/en) (formerly [Tokyo Institute of Technology](https://www.titech.ac.jp/)), where I worked with Prof. [Masatoshi Okutomi](http://www.ok.sc.e.titech.ac.jp/mem/mxo/okutomi.html) at the [Okutomi Lab](http://www.ok.sc.e.titech.ac.jp/).
My research interest includes medical imaging, computer vision, LLM Agent and VLA.  <a href='https://scholar.google.com/citations?user=YOUR_GOOGLE_SCHOLAR_ID&user=DA_FIFkAAAAJ'>

[//]: # (google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> &#40;You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>&#41;.)


# 🔥 News

<div class='news-scroll' markdown='1' tabindex='0' role='region' aria-label='News'>

- *2026.12*: &nbsp;🎉🎉 One paper is accepted by **AAAI 2027**.
- *2026.10*: &nbsp;🎉🎉 I received Financial Assistance Award from **NeurIPS 2026**.
- *2026.10*: &nbsp;🎉🎉 I was recognized as a **Top Reviewer at NeurIPS 2026**.
- *2026.09*: &nbsp;🎉🎉 I received my **Doctor of Engineering** degree from **Institute of Science Tokyo (formerly Tokyo Institute of Technology)**.
- *2026.09*: &nbsp;🎉🎉 Our paper on RAM-H1200 has been accepted at **NeurIPS 2026**.
- *2026.07*: &nbsp;🎉🎉 Our EMBC 2026 paper was selected as one of the open finalists for the **Student Paper Competition**.
- *2026.05*: &nbsp;🎉🎉 New paper on Pipeline Magnetic Flux Leakage Imaging is accepted by **SIGKDD 2026**.
- *2026.05*: &nbsp;🎉🎉 New paper on Segmentation of Bone Erosion is accepted by IEEE EMBC 2026.
- *2025.10*: &nbsp;🎉🎉 New paper on Segmentation of Wrist Carpal Bones is accepted by IEEE BIBM 2025.
- *2025.10*: &nbsp;🎉🎉 The extension of IEEE EMBC2024 paper is accepted by BSPC 2026.
- *2025.09*: &nbsp;🎉🎉 New paper on Multi-task X-Ray Rheumatoid Arthritis Database is accepted by **NeurIPS 2025**.
- *2024.06*: &nbsp;🎉🎉 We achieved Top-5 in the CVPR 2024: Segment Anything In Medical Images On Laptop.
- *2024.04*: &nbsp;🎉🎉 New paper on MRI reconstruction is accepted by IEEE EMBC 2024. 


</div>

# 🚀 Featured Datasets

<div class="dataset-feature">
  <div class="dataset-feature__hero">
    <div class="dataset-feature__tag">NeurIPS 2026 · Full-hand RA benchmark</div>
    <h3>RAM-H1200</h3>
    <p>
      A unified hand radiograph dataset for rheumatoid arthritis analysis, covering whole-hand bone instance segmentation,
      pixel-level bone erosion masks, SvdH joint regions, and joint-level BE/JSN scoring.
    </p>
    <div class="dataset-feature__links">
      <a href="https://arxiv.org/abs/2605.05616">Paper</a>
      <a href="https://huggingface.co/datasets/TokyoTechMagicYang/RAM-H1200-v1">Dataset</a>
      <a href="https://github.com/YSongxiao/RAM-H1200">Code</a>
    </div>
  </div>
  <div class="dataset-feature__side">
    <div class="dataset-feature__tag">NeurIPS 2025 · Wrist RA benchmark</div>
    <h3>RAM-W600</h3>
    <p>
      A multi-task wrist X-ray dataset and benchmark for rheumatoid arthritis, designed for anatomical structure
      understanding and clinically relevant RA assessment.
    </p>
    <div class="dataset-feature__links dataset-feature__links--dark">
      <a style="color:#00369f;background:rgba(0,54,159,.06);border-color:rgba(0,54,159,.28);" href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/92059c0ca1f2db0018e49b588d4f05e9-Abstract-Datasets_and_Benchmarks_Track.html">Paper</a>
      <a style="color:#00369f;background:rgba(0,54,159,.06);border-color:rgba(0,54,159,.28);" href="https://huggingface.co/datasets/TokyoTechMagicYang/RAM-W600">Dataset</a>
      <a style="color:#00369f;background:rgba(0,54,159,.06);border-color:rgba(0,54,159,.28);" href="https://github.com/YSongxiao/RAM-W600">Code</a>
    </div>
  </div>
</div>


# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class='badge'>NeurIPS 2026</div><img src='/images/nips26.png' alt='RAM-H1200 dataset overview' width='100%'></div></div>
<div class='paper-box-text' markdown='1'>

[RAM-H1200: A Unified Evaluation and Dataset on Hand Radiographs for Rheumatoid Arthritis](https://arxiv.org/abs/2605.05616)

**Songxiao Yang**, Haolin Wang, Yao Fu, Junmu Peng, Lin Fan, Hongruixuan Chen, Jian Song, Masayuki Ikebe, Shinya Takamaeda-Yamazaki, Masatoshi Okutomi, Tamotsu Kamishima, Yafei Ou

[**Dataset**](https://huggingface.co/datasets/TokyoTechMagicYang/RAM-H1200-v1) | [**Code**](https://github.com/YSongxiao/RAM-H1200)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2026</div><img src='/images/kdd26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PipeMFL-240K: A Dataset and Benchmark for Object Detection in Pipeline Magnetic Flux Leakage Imaging](https://arxiv.org/abs/2602.07044)

Tianyi Qu\*, **Songxiao Yang**\*, Haolin Wang*, Huadong Song, Xiaoting Guo, Wenguang Hu, Guanlin Liu, Honghe Chen, Yafei Ou

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMBC 2026 (Oral)<span style="color: red; font-weight: bold;">(Student Paper Competition Open Finalist)</span></div><img src='/images/embc26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[//]: # ([BESegNet: BESegNet: A Bone Erosion Segmentation Network for Rheumatoid Arthritis in Conventional Radiography]&#40;https://ieeexplore.ieee.org/abstract/document/11356216&#41;&#41;)
BESegNet: A Bone Erosion Segmentation Network for Rheumatoid Arthritis in Conventional Radiography (to appear)

**Songxiao Yang**, Haolin Wang, Tamotsu Kamishima, Masayuki Ikebe, Yafei Ou, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BIBM 2025</div><img src='/images/bibm25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[//]: # ([AP-DPM: A Dual-Path Merging Network via Adversarial Anatomical Prior Guidance for Wrist Bone Segmentation]&#40;https://www.sciencedirect.com/science/article/pii/S1746809425013497&#41;&#41;)

[AP-DPM: A Dual-Path Merging Network via Adversarial Anatomical Prior Guidance for Wrist Bone Segmentation](https://ieeexplore.ieee.org/abstract/document/11356216)


**Songxiao Yang**, Haolin Wang, Masayuki Ikebe, Tamotsu Kamishima, Yafei Ou, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BSPC 2026</div><img src='/images/bspc26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PixelINR: Scan-specific self-supervised MRI reconstruction based on implicit neural representations](https://www.sciencedirect.com/science/article/pii/S1746809425013497)

[//]: # (A Light-weight Universal Medical Segmentation Network for Laptops Based on Knowledge Distillation &#40;to appear&#41;)

**Songxiao Yang**, Yafei Ou, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='/images/nips25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RAM-W600: A Multi-Task Wrist Dataset and Benchmark for Rheumatoid Arthritis](https://openreview.net/forum?id=a61AArHrMO&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DNeurIPS.cc%2F2025%2FDatasets_and_Benchmarks_Track%2FAuthors%23your-submissions))

[//]: # (A Light-weight Universal Medical Segmentation Network for Laptops Based on Knowledge Distillation &#40;to appear&#41;)

**Songxiao Yang**, Haolin Wang, Yao Fu, Ye Tian, Tamotsu Kamishima, Masayuki Ikebe, Yafei Ou, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024 Workshop</div><img src='/images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Light-weight Universal Medical Segmentation Network for Laptops Based on Knowledge Distillation](https://link.springer.com/chapter/10.1007/978-3-031-81854-7_6)

[//]: # (A Light-weight Universal Medical Segmentation Network for Laptops Based on Knowledge Distillation &#40;to appear&#41;)

**Songxiao Yang**, Yizhou Li, Ye Chen, Zhuofeng Wu, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMBC 2024</div><img src='/images/embc24.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Instance-Wise MRI Reconstruction Based on Self-Supervised Implicit Neural Representation](https://ieeexplore.ieee.org/abstract/document/10781752)

[//]: # (Instance-Wise MRI Reconstruction Based on Self-Supervised Implicit Neural Representation &#40;to appear&#41;)

**Songxiao Yang**, Yizhou Li, Masatoshi Okutomi

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CIKM 2022</div><img src='/images/cikm22-500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Hammer pdf: An intelligent pdf reader for scientific papers](https://arxiv.org/pdf/2204.02809)

Sheng-Fu Wang, Shu-Hang Liu, Tian-Yi Che, Yi-Fan Lu, **Song-Xiao Yang**, Heyan Huang, Xian-Ling Mao

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u-x6o8ySG0sC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SPIE MI 2021</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[U-SDRC: a novel deep learning-based method for lesion enhancement in liver CT images](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/11596/115962O/U-SDRC--a-novel-deep-learning-based-method-for/10.1117/12.2580805.short)

Zhongshu Zheng, Ling Ma, **Songxiao Yang**, Said Boumaraf, Xiabi Liu, Xiaohong Ma

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DA_FIFkAAAAJ&citation_for_view=DA_FIFkAAAAJ:u5HHmVD_uO8C&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)

[//]: # (- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. )
</div>
</div>

[//]: # (- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet]&#40;https://github.com&#41;, A, B, C, **CVPR 2020**)

# 🎖 Honors and Awards
- *2026.10* I received the Financial Assistance Award from NeurIPS 2026.
- *2026.07* I was selected as one of the Open Finalists of Student Paper Competition of IEEE EMBC 2026.
- *2026.05* I received the Student Travel Grant from IEEE EMBC 2026.
- *2025.11* I received the Student Award from IEEE BIBM 2025.
- *2025.10* I received the Scholar Award from NeurIPS 2025.
- *2024.06* I received the "Meritorious Winner Award"(Top5) from CVPR 2024: Segment Anything In Medical Images On Laptop.
- *2023.09* I received the "ICT Outstanding Student Award (Masters)" from the Department of Information and Communication Engineering.  
- *2022.06* I received the "Best Research Proposal Presentation Award" from the Department of Information and Communication Engineering. 

# ⚖️ Academic Service
- Reviewer of NeurIPS. (2026)
- Reviewer of British Machine Vision Conference. (2026)
- Reviewer of IEEE International Conference on Bioinformatics and Biomedicine. (2024~)

# 📖 Educations
- *2023.09 - present*, Tokyo Institute of Technology, System and Control Engineering, Doctor of Engineering.
- *2021.09 - 2023.09*, Tokyo Institute of Technology, Information and Communication Engineering, Master of Engineering.
- *2017.09 - 2021.06*, Beijing Institute of Technology, Computer Science and Technology, Bachelor of Engineering.

[//]: # (# 💬 Invited Talks)
[//]: # (- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. )
[//]: # (- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]]&#40;https://github.com/&#41;)

# 💻 Internships
- *2026.01 - 2026.09*, AI Research Engineer, [Splink,inc.](https://www.splinkns.com/), Minato, Tokyo, Japan.
- *2025.06 - 2025.12*, Computer Vision Algorithm Engineer, [Huawei Japan Research Center](https://www.huawei.com/jp/), Shinagawa, Tokyo, Japan.
- *2024.01 - 2024.06*, Computer Vision Algorithm Engineer, [Oppo Japan Research Center](https://www.oppo.com/jp/), Yokohama, Kanagawa, Japan.
- *2022.09 - 2023.04*, Research Assistant, [Tokyo Institute of Technology](https://www.titech.ac.jp/english), Yokohama, Kanagawa, Japan.
- *2021.11 - 2022.06*, Research Assistant, [Beijing Institute of Technology](https://english.bit.edu.cn/), Beijing, China. Project URL: [HammerPDF](https://pdf.hammerscholar.net/)
