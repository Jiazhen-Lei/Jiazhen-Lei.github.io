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

Hi, I'm currently third-year Ph.D. candidate at [Xtian Group](https://xtian.sjtu.edu.cn/), [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/), where I have the honor to be supervised by [Prof. Xiaohua Tian](https://xtian.sjtu.edu.cn/).

I received my bachelor’s degree from [the School of Electronics and Information](https://dianzi.nwpu.edu.cn/), [Northwestern Polytechnical University](https://www.nwpu.edu.cn/index.htm), Xi’an, China, in 2023. (Rank: 1/98).

My research centers on a simple question: ***how can we make radio easier for people to use?*** I pursue this along two lines. My work on **Hybrid Active-Passive Communication** makes it easier to prototype hybrid radio systems without specialized RF hardware expertise. I also study how **radio agents** can help people turn their ideas into wireless experiments and make sense of the results.

I was selected for the 2026 Tencent Rhino-bird Research Elite Program (2026腾讯犀牛鸟精英人才计划) and am currently interning at Tencent IEG, working closely with [Wenjin Wang](https://scholar.google.co.cr/citations?user=doeQD9kAAAAJ&hl=nl) on game narrative agents and foundation models.

<!-- I am looking for collaborations and am also open to **interested undergraduate interns**. Please feel free to contact me! -->

<!-- My research interest includes neural machine translation and computer vision.  -->

# 🔥 News

- _2026.12_: One first-author paper accepted by <span class='paper-badge'>CHI 2027</span> **DeepRadio: A Human–Agent Workspace for Physical Radio Development**.
- _2026.12_: One first-author paper accepted by <span class='paper-badge'>JCIN 2026</span> **RadioMaster: Multi-Agent Autonomous Radio Signal Generation**.
- _2026.05_: Selected for the 2026 Tencent Rhino-bird Research Elite Program (2026腾讯犀牛鸟精英人才计划) and will intern at Tencent IEG, working on game narrative agents and foundation models.
- _2026.03_: One first-author paper accepted by <span class='paper-badge'>TMC 2026</span> **Tiga: Autonomous Hybrid Active-Passive Communication for Ambient IoT System**.

# 🔍 Research Interests

<div class="interest-grid">
  <div class="interest-card interest-card--purple">
    <h3>Hybrid Active-Passive Communication</h3>
    <p>Designing hybrid radios and networking stacks for Ambient IoT systems.</p>
    <p class="interest-works">
      <a href="https://ieeexplore.ieee.org/abstract/document/11433082">Tiga <span class="paper-badge">TMC</span></a>
      <a href="https://arxiv.org/abs/2605.18314">Janus <span class="paper-prebadge">arXiv</span></a>
    </p>
  </div>
  <div class="interest-card interest-card--blue">
    <h3>Radio Agent</h3>
    <p>Building agents for radio signal generation and hardware experiments.</p>
    <p class="interest-works">
      <a href="https://arxiv.org/abs/2606.01862">RadioMaster <span class="paper-badge">JCIN</span></a>
      <a href="/deepradio/">DeepRadio <span class="paper-badge">CHI</span></a>
    </p>
  </div>
  <div class="interest-card interest-card--teal">
    <h3>Game World Narrative</h3>
    <p>Exploring narrative agents and foundation models for games.</p>
    <p class="interest-works">
      <a href="https://arxiv.org/abs/2609.39333">NarrativeSteward <span class="paper-prebadge">arXiv</span></a>
    </p>
  </div>
</div>

# 📝 Publications

## Selected Publications
- <span class='paper-purple'>CHI 2027</span> **DeepRadio: A Human–Agent Workspace for Physical Radio Development**<br>
  _<u><b>Jiazhen Lei*</b></u>, Yuxin Sha*, Sihan Wang, Wenhui Li, Jinyang Sun, Chengyu Lu, Xiaohua Tian_<br>
  _Proceedings of the ACM CHI Conference on Human Factors in Computing Systems_, 2027 (CCF-A)<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2611.09418">arXiv</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2611.09418">PDF</a></span> <span class='paper-asset'><a href="/deepradio/"><i class="fas fa-globe"></i> Project Page</a></span> <span class='paper-asset'><a href="https://github.com/Jiazhen-Lei/DeepRadio_release"><i class="fab fa-github"></i> Code</a></span>

- <span class='paper-purple'>TMC 2026</span> **Tiga: Autonomous Hybrid Active-Passive Communication for Ambient IoT System**<br>
  _<u><b>Jiazhen Lei</b></u>, Bingbing Wang, Fengyuan Zhu, Tianze Cao, Wenhui Li, Linling Zhong, Xiaohua Tian_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11433082">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11433082">PDF</a></span> 
  <!-- <span class='paper-asset'><a href="https://github.com/JeremyChou28/MagiNet">Code</a></span> -->

- <span class='paper-purple'>JCIN 2026</span> **RadioMaster: Multi-Agent Autonomous Radio Signal Generation**<br>
  _<u><b>Jiazhen Lei</b></u>, Yuxin Sha, Tianze Cao, Sihan Wang, Bingbing Wang, Fengyuan Zhu, Xiaohua Tian_<br>
  _Journal of Communications and Information Networks_, 2026<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2606.01862">arXiv</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2606.01862">PDF</a></span>

- <span class='paper-prebadge'>arXiv</span> **Enabling Agile Ambient IoT Networking via a Parameterized Hybrid Radio**<br>
  _<u><b>Jiazhen Lei</b></u>, Fengyuan Zhu, Tianze Cao, Yuxin Sha, Linling Zhong, Wenhui Li, Bingbing Wang, Zeming Yang, Jinyang Sun, Yibin Deng, Xiaohua Tian_<br>
  <!-- _IEEE/ACM Transcations on Networking_, 2026 (CCF-A)(In Submission)<br> -->
  <span class='paper-asset'><a href="https://arxiv.org/abs/2605.18314">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2605.18314">PDF</a></span>   <span class='paper-asset'><a href="https://github.com/Jiazhen-Lei/Janus">Code</a></span>  

## Journal
- <span class='paper-badge'>TMC 2026</span> **Tiga: Autonomous Hybrid Active-Passive Communication for Ambient IoT System**<br>
  _<u><b>Jiazhen Lei</b></u>, Bingbing Wang, Fengyuan Zhu, Tianze Cao, Wenhui Li, Linling Zhong, Xiaohua Tian_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11433082">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11433082">PDF</a></span> 

- <span class='paper-badge'>JCIN 2026</span> **RadioMaster: Multi-Agent Autonomous Radio Signal Generation**<br>
  _<u><b>Jiazhen Lei</b></u>, Yuxin Sha, Tianze Cao, Sihan Wang, Bingbing Wang, Fengyuan Zhu, Xiaohua Tian_<br>
  _Journal of Communications and Information Networks_, 2026<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2606.01862">arXiv</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2606.01862">PDF</a></span>

- <span class='paper-badge'>TMC 2026</span> **iMAC: Squeeze More from Random Access with MARL for Densely-deployed IoT**<br>
  _Wenhui Li, <u><b>Jiazhen Lei</b></u>, Fengyuan Zhu, Bingbing Wang, Linling Zhong, Zeming Yang, Xiaohua Tian_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11841719">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11841719">PDF</a></span>

- <span class='paper-badge'>TMC 2026</span> **High-Throughput Wi-Fi Downlink for Ambient IoT via Physical-Layer Waveform Emulation**<br>
  _Bingbing Wang, Xiaohua Tian, <u><b>Jiazhen Lei</b></u>, Zeming Yang, Fengyuan Zhu, Linling Zhong, Yibin Deng, Pei Lv, Mingliang Xu_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11781240">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11781240">PDF</a></span>

- <span class='paper-badge'>TMC 2026</span> **Hi-MAC: An Intelligent MAC for Heterogeneous Wireless Network**<br>
  _Wenhui Li, Yibin Deng, Fengyuan Zhu, <u><b>Jiazhen Lei</b></u>, Linling Zhong, Zeming Yang, Bingbing Wang, Xiaohua Tian_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11491897">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11491897">PDF</a></span> 

- <span class='paper-badge'>TMC 2026</span> **Towards Beamform Charging without Chicken-or-egg Dilemma**<br>
  _Linling Zhong, Tao Qiang, Yuxin Sha, Zeming Yang, <u><b>Jiazhen Lei</b></u>, Wenhui Li, Fengyuan Zhu, Jinyang Sun, Bingbing Wang, Xiaohua Tian_<br>
  _IEEE Transactions on Mobile Computing_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/abstract/document/11481656">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11481656">PDF</a></span> 

- <span class='paper-badge'>TON 2025</span> **Constellation Mapping for Frequency-Agile OFDM Backscatter Network**<br>
_Bingbing Wang, Wenhui Li, Fengyuan Zhu, <u><b>Jiazhen Lei</b></u>, Zeming Yang, Linling Zhong, Meng Jin, Xiaohua Tian_<br>
_IEEE Transactions on Networking_, 2025 (CCF-A)<br>
<span class='paper-asset'><a href="https://ieeexplore.ieee.org/document/11024204">Page</a></span> <span class='paper-asset'><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11024204">PDF</a></span> 

## Conference
- <span class='paper-prebadge'>CHI 2027</span> **DeepRadio: A Human–Agent Workspace for Physical Radio Development**<br>
  _<u><b>Jiazhen Lei*</b></u>, Yuxin Sha*, Sihan Wang, Wenhui Li, Jinyang Sun, Chengyu Lu, Xiaohua Tian_<br>
  _Proceedings of the ACM CHI Conference on Human Factors in Computing Systems_, 2027 (CCF-A)<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2611.09418">arXiv</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2611.09418">PDF</a></span> <span class='paper-asset'><a href="/deepradio/"><i class="fas fa-globe"></i> Project Page</a></span> <span class='paper-asset'><a href="https://github.com/Jiazhen-Lei/DeepRadio_release"><i class="fab fa-github"></i> Code</a></span>

- <span class='paper-prebadge'>MobiCom 2026</span> **ORNet: OFDMA-Enabled mmWave Radar ISAC Networks**<br>
  _Zeming Yang, Linling Zhong, Wenhui Li, Yinbin Deng, <u><b>Jiazhen Lei</b></u>, Fengyuan Zhu, Bingbing Wang, Haiming Jin, Xiaohua Tian_<br>
  _The International Conference on Mobile Computing and Networking_, 2026 (CCF-A)<br>
  <!-- <span class='paper-asset'><a href="https://arxiv.org/abs/2406.03511">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2406.03511">PDF</a></span> <span class='paper-asset'><a href="https://github.com/JeremyChou28/MagiNet">Code</a></span> -->

- <span class='paper-prebadge'>MobiCom 2025</span> **Wook: Enabling High-Throughput Wi-Fi Downlink with Ultra-Low Power**<br>
  _Bingbing Wang, Zeming Yang, Wenhui Li, Linling Zhong, Fengyuan Zhu, <u><b>Jiazhen Lei</b></u>, Meng Jin, Xiaohua Tian_<br>
  _The International Conference on Mobile Computing and Networking_, 2025 (CCF-A)<br>
 <span class='paper-asset'><a href="https://dl.acm.org/doi/abs/10.1145/3680207.3723475">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/pdf/10.1145/3680207.3723475">PDF</a></span> 

## arXiv
- <span class='paper-prebadge'>arXiv</span> **Enabling Agile Ambient IoT Networking via a Parameterized Hybrid Radio**<br>
  _<u><b>Jiazhen Lei</b></u>, Fengyuan Zhu, Tianze Cao, Yuxin Sha, Linling Zhong, Wenhui Li, Bingbing Wang, Zeming Yang, Jinyang Sun, Yibin Deng, Xiaohua Tian_<br>
  <!-- _IEEE/ACM Transcations on Networking_, 2026 (CCF-A)(In Submission)<br> -->
  <span class='paper-asset'><a href="https://arxiv.org/abs/2605.18314">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2605.18314">PDF</a></span>   <span class='paper-asset'><a href="https://github.com/Jiazhen-Lei/Janus">Code</a></span>  

- <span class='paper-prebadge'>arXiv</span> **NarrativeSteward: Coordinating Delegation, Guidance, and Verification in AI-Assisted Interactive Narrative Authoring**<br>
_Wenjin Wang, <u><b>Jiazhen Lei</b></u>, Nuwa Xi, Bruce Zhao, Xingxi Yin, Qi Liu, Yuliang Shen, Zixun Sun_<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2609.39333">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2609.39333">PDF</a></span> <span class='paper-asset'><a href="https://github.com/Tencent/NarrativeSteward">Code</a></span>  

# 🚀 Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">beta</div><img src='images/zero.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[International SparkLink Alliance](https://www.isla.org/)

<!-- - We designed a novel backscatter communication prototype system based on concurrent OFDMA. The system integrates comprehensive modules for energy harvesting, synchronization, wake-up receiver, and backscattering, achieving concurrent transmission for 128 tags. Our ultimate objective is to develop a robust alternative to RFID and integrate this technology into the International SparkLink Alliance standard system.
 -->
- Our ultimate objective is to develop a robust alternative to RFID and integrate this technology into the International SparkLink Alliance standard system.
- The physical prototypes and artifacts related to this work are exhibited at the Science and Technology Achievement Exhibition Hall of Shanghai Jiao Tong University (Wenbo Building, Minhang Campus)

<!-- - <span class='paper-badge'>Remote Sensing 2024</span> **GeoKnowledgeFusion: A Platform for Multimodal Data Compilation from Geoscience Literature** (SCI Q2)<br>
  <span class='paper-asset'><a href="https://www.mdpi.com/2072-4292/16/9/1484">Page</a></span> <span class='paper-asset'><a href="https://www.mdpi.com/2072-4292/16/9/1484/pdf">PDF</a></span> <span class='paper-asset'><a href="https://github.com/sjtugzx/GeoKnowledgeFusion">Code</a></span>

- <span class='paper-badge'>EGU 2024</span> **Accelerating Geoscience Research: An Advanced Platform for Efficient Multimodal Data Integration from Geoscience Literature** (清华 A 类)<br>
  <span class='paper-asset'><a href="https://meetingorganizer.copernicus.org/EGU24/EGU24-13715.html">Page</a></span> <span class='paper-asset'><a href="https://jeremychou28.github.io/files/EGU2024-poster.pdf">Poster</a></span> -->

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">beta</div><img src='images/lion.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dance Robot](https://github.com/Jiazhen-Lei/Dance-Robot)

- We independently design and build two transformable dance robots from scratch. One is a bipedal humanoid robot inspired by a lion, and the other is a quadrupedal heteromorphic robot designed in the shape of a jellyfish. We showcase these platforms at the 2021 China Robot Competition and proudly won the National Champion in the Dance Robot category. [\[bilibili\]](https://www.bilibili.com/video/BV1MYcQz1EET/)

</div>
</div>

# 💻 Internships

- _2026.05 - now_, Agent Intern, Tencent IEG, 2026 Tencent Rhino-bird Research Elite Program (入选2026腾讯犀牛鸟精英人才计划)

# 📖 Teaching
- Teaching Assistant, Design and Analysis of Computer Communication Networks (ICE6303H), Shanghai Jiao Tong University. (Spring 2026)
- Teaching Assistant, Engineering Practice and Technological Innovation I (EE1503), Shanghai Jiao Tong University. (Spring 2026)
- Teaching Assistant, Principles of Wireless Communications and Mobile Networks (ICE3307), Shanghai Jiao Tong University. (Spring 2025)

# 📑 Academic Services

- Conference Reviewer: IEEE Globecom'2024
- Journal Reviewer: TMC(CCF-A), TON(CCF-A)

# 🎖 Honors and Awards

- _2020.12_, _2021.12_, _2022.12_ National Scholarship in China [\[news\]](https://mp.weixin.qq.com/s/I5s_5t0hVbq4TXnVCmUjUg)
- _2023.7_ Outstanding Graduate of Shaanxi Province 
- _2022.12_ Outstanding Student Model & Special-Class Scholarship [\[news\]](https://mp.weixin.qq.com/s/dVAA46lXCFqPnobHr9lcmQ)
- _2022.12_ Baosteel Scholarship
- _2021.12_ Thanks for the Chinese Modern Scientist Scholarship
- _2021.12_, _2020.12_ Outstanding Student & First-Class Scholarship
- _2021.6_ National Champion of China Robotics Competition Dance Robot Project

# 📖 Educations

<div class='paper-box'><div class='paper-box-image'><div><img src='images/sjtu.png' alt="SJTU" width="100%" style="max-width:120px;"></div></div>
<div class='paper-box-text' markdown="1">

**Shanghai Jiao Tong University**  
**Degree:** Ph.D.  
**Period:** 2023.09 - 2028.06 (now)  
**Major:** Information and Communication Engineering  
**GPA:** 3.76/4.0

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/nwpu.jpg' alt="NWPU" width="100%" style="max-width:120px;"></div></div>
<div class='paper-box-text' markdown="1">

**Northwestern Polytechnical University**    
**Degree:** Bachelor  
**Period:** 2019.09 - 2023.06  
**Major:** Electronic Information Engineering  
**GPA:** 3.91/4.1 (Rank: 1/98)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/sdfz.jpg' alt="SDFZ" width="100%" style="max-width:120px;"></div></div>
<div class='paper-box-text' markdown="1">

**The High School Affiliated to Shaanxi Normal University**  
**Degree:** Junior/Senior high school student  
**Period:** 2013.09 - 2019.06  
**Major:** Science Track

</div>
</div>

<!-- # 💬 Invited Talks

- _2021.06_, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.
- _2021.03_, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. \| [\[video\]](https://github.com/) -->

# 🏃 Life

Beyond research, I am deeply passionate about the outdoors. To date, I have finished four half-marathons and completed five long-distance cycling rides of over 100km. I hope to keep this adventurous spirit alive as I continue to explore the world.

- 2026 BIGK 2026 Suzhou 100 Urban Trail Race, _27 KM_, 2026.11.21
- 2026 Taizhou Marathon, _Half Marathon Category_, 2026.10.25 **(PB 1:59'48", Congratulations!)**
- 2026 Bank of Jiangsu Hangzhou Xianghu Half Marathon, _Half Marathon Category_, 2026.10.18
- 2026 HYROX Shanghai, _MEN OPEN_, 2026.5.16 **(PB 1:57'19", Congratulations!)**
- 2026 SPARTAN Shanghai, _5KM Racing_, 2026.4.25
- 2026 Bank of Jiangsu Nanjing Half Marathon, _Half Marathon Category_, 2026.3.15
- 2025 Daishan Headlands Half Marathon, _Half Marathon Category_, 2025.3.30
- 2025 Nantong Marathon, _Half Marathon Category_, 2025.3.23
- 2024 Taicang Sino-German Half Marathon, _Half Marathon Category_, 2024.11.17
- 2022 Qinling Mountains, _Cycling to the North-South Watershed_, 2022.5.29 [\[bilibili\]](https://www.bilibili.com/video/BV1Ra411j73S/)

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 1em;">
  <img src="images/outdoor1.jpg" alt="outdoor1" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
  <img src="images/cycling1.jpg" alt="cycling1" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
  <img src="images/hyrox2.jpg" alt="hyrox2" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
</div>

<div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-top: 1em;">
  <img src="images/run1.jpg" alt="run1" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 5px;">
  <img src="images/run2.jpg" alt="run2" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 5px;">
  <img src="images/spartan.jpg" alt="spartan" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 5px;">
  <img src="images/hyrox1.jpg" alt="hyrox1" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 5px;">
</div>

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 1em;">
  <img src="images/run3.jpg" alt="run3" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
  <img src="images/cycling2.jpg" alt="cycling2" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
  <img src="images/run4.jpg" alt="run4" style="width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 5px;">
</div>

# 📫 Contact

Email: leijiazhen@gmail.com

<div>

<a href="https://info.flagcounter.com/3xtv"><img src="https://s01.flagcounter.com/map/3xtv/size_l/txt_000000/border_CCCCCC/pageviews_1/viewers_0/flags_0/" alt="Flag Counter" border="0"></a>

</div>
