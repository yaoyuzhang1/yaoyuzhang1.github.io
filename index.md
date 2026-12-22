---
layout: page
description: Yaoyu Zhang is an associate professor working on the theoretical foundations of deep learning.
home_style: true
body_class: "site-surface academic-surface home-surface"
---

<div class="home-page" markdown="1">

<section class="home-hero" aria-labelledby="home-title">
  <p class="home-eyebrow">About Me</p>
  <h1 id="home-title">Yaoyu Zhang <span>张耀宇</span></h1>
  <figure class="home-portrait">
    <img src="{{ '/images/head.jpg' | relative_url }}" width="295" height="413" alt="Portrait of Yaoyu Zhang">
  </figure>
  <p class="home-hero__bio">I am a tenure-track Associate Professor at the Institute of Natural Sciences and the School of Mathematical Sciences at Shanghai Jiao Tong University. I received my B.S. in Applied Physics, with a minor in Applied Mathematics, in 2012 and my Ph.D. in Applied Mathematics in 2016, both from Shanghai Jiao Tong University. My doctoral advisors were David Cai and Douglas Zhou. From 2016 to 2020, I conducted postdoctoral research at New York University Abu Dhabi, the Courant Institute of Mathematical Sciences at New York University, and the Institute for Advanced Study in Princeton. My research focuses on the theoretical foundations of deep learning, particularly nonlinear training dynamics and the condensation phenomenon.</p>
  <nav class="home-actions" aria-label="Profile links">
    <a href="mailto:zhyy.sjtu@sjtu.edu.cn">Email</a>
    <a href="{{ '/file/CV.pdf' | relative_url }}">My CV</a>
    <a href="https://scholar.google.com/citations?hl=en&amp;user=ZSZ0TkIAAAAJ">Google Scholar</a>
    <a href="https://github.com/yaoyuzhang1">Github</a>
  </nav>
</section>

<section class="home-section home-research" aria-labelledby="research-title">
  <header class="home-section__header">
    <p class="home-eyebrow">Research</p>
    <h2 id="research-title">Research Interests</h2>
  </header>
  <div class="home-research__grid">
    <div class="home-focus">
      <h3>Deep Learning Theory</h3>
      <ul>
        <li>Nonlinear training dynamics and implicit bias</li>
        <li>Condensation phenomenon and theory</li>
        <li>Loss landscape structure</li>
        <li>Optimization dynamics</li>
      </ul>
    </div>
    <p class="home-research__statement">My research studies the theoretical foundations of deep learning through nonlinear training dynamics. A central focus is the condensation phenomenon, in which neurons in the same layer become aligned during training. Our work examines the regimes and early stages of condensation, loss landscape structure through the Embedding Principle, and sample efficiency through the Optimistic Estimate. Recent projects also investigate optimization dynamics, including loss spikes in Adam and convergence on degenerate objectives. My goal is to develop a more unified understanding of how training dynamics shape the solutions learned by neural networks.</p>
  </div>
</section>

<section class="home-section home-work" aria-labelledby="work-title">
  <header class="home-section__header home-section__header--with-link">
    <div>
      <p class="home-eyebrow">Publications</p>
      <h2 id="work-title">Recent Work</h2>
    </div>
    <a class="home-text-link" href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">→</span></a>
  </header>

  <div class="home-work__list">
    <article class="home-work__item">
      <p class="home-work__meta">ICML 2026</p>
      <div>
        <h3><a href="https://arxiv.org/abs/2506.04805">Adaptive Preconditioners Trigger Loss Spikes in Adam</a></h3>
        <p>Zhiwei Bai, Zhangchen Zhou, Jiajie Zhao, Xiaolong Li, Zhiyu Li, Feiyu Xiong, Hongkang Yang, Yaoyu Zhang, Zhi-Qin John Xu.</p>
      </div>
    </article>
    <article class="home-work__item">
      <p class="home-work__meta">ICML 2026 Spotlight</p>
      <div>
        <h3><a href="{{ '/file/E/Towards%20Understanding%20Adam%20Convergence%20on%20Highly%20Degenerate%20Polynomials.pdf' | relative_url }}">Towards Understanding Adam Convergence on Highly Degenerate Polynomials</a></h3>
        <p>Zhiwei Bai, Jiajie Zhao, Zhangchen Zhou, Zhi-Qin John Xu, Yaoyu Zhang.</p>
      </div>
    </article>
    <article class="home-work__item">
      <p class="home-work__meta">ICML 2026</p>
      <div>
        <h3><a href="{{ '/file/A4/14474_Gradient_Flow_Dynamics_a.pdf' | relative_url }}">Gradient Flow Dynamics and Implicit Bias of Diagonal Linear Networks under Infinitesimal Initialization</a></h3>
        <p>Jiajie Zhao, Jianxing Wang, Junjie Yang, Zhiwei Bai, Yaoyu Zhang.</p>
      </div>
    </article>
    <article class="home-work__item home-work__item--new">
      <p class="home-work__meta">M3AS 2026</p>
      <div>
        <h3><a href="{{ '/file/A4/Architecture%20Induces%20Structural%20Invariant%20Manifolds%20of%20Neural%20Network%20Training%20Dynamics.pdf' | relative_url }}">Architecture Induces Structural Invariant Manifolds of Neural Network Training Dynamics</a></h3>
        <p>Jiajie Zhao, Tao Luo, Yaoyu Zhang.</p>
      </div>
    </article>
  </div>
</section>

<section class="home-section home-materials" aria-labelledby="materials-title">
  <header class="home-section__header">
    <p class="home-eyebrow">Resources</p>
    <h2 id="materials-title">Selected Materials</h2>
  </header>

  <article class="home-program" aria-labelledby="program-title">
    <div class="home-program__copy">
      <h3 id="program-title">Overview of Current Research Program</h3>
    </div>
    <figure class="home-program__visual">
      {% include condensation-overview.html %}
    </figure>
    <div class="home-program__copy">
      <p>An overview of our research on condensation, from dynamical regimes and loss landscape structure to sample efficiency, implicit bias, and language models. These connections guide our ongoing work toward a more unified theory of neural network training. See <a href="{{ '/publications/' | relative_url }}">Publications</a> for details.</p>
    </div>
  </article>

  <div class="home-materials__grid">
    <article class="home-resource home-resource--course">
      <h3>Short Courses</h3>
      <p><strong>Towards a Mathematical Foundation of Deep Learning: From Phenomena to Theory.</strong> (<a href="https://tianyuanmc.jlu.edu.cn/info/1009/3436.htm">web</a>)</p>
      <p>Tianyuan Mathematical Center in Northeast China, Jilin University, Changchun, China, Sep. 13-15, 2026.</p>
      <p><strong>深度学习的数学基础（从现象到理论）</strong> (<a href="https://math.xtu.edu.cn/info/1059/5498.htm">web</a>)</p>
      <p>Graduate Summer School, Xiangtan University, Xiangtan, China, Jul. 13-17, 2026.</p>
      <p><strong>Precourse Lecture at MLPDES25:</strong></p>
      <p>The condensation phenomenon of Deep Neural Networks (<a href="https://mod.fau.eu/wp-content/uploads/FAUMoD_MLPDES25_slides_zhangY_29apr2025.pdf">slides</a>, <a href="https://vp-cdn-balance.rrze.uni-erlangen.de/symlinks/bb5607d0-a8d3-41b1-b48e-4d06b1275b34.m4v">video</a>)</p>
      <p><strong>Towards a Mathematical Foundation of Deep Learning: From Phenomena to Theory.</strong> (<a href="https://mod.fau.eu/fau-mod-course-towards-a-mathematical-foundation-of-deep-learning-from-phenomena-to-theory/">web</a>)</p>
      <p>FAU MoD Course, Friedrich-Alexander-Universität Erlangen-Nürnberg, Germany, May 2-8, 2025.</p>
      <p class="home-resource__label">Session titles:</p>
      <ol class="home-session-list">
        <li><strong>Mysteries of Deep Learning</strong> (<a href="{{ '/file/Lectures/I.Mysteries%20of%20deep%20learning.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/twDeoSX1IRk?si=bSj1a1LWxM4kgsuJ">video</a>)</li>
        <li><strong>Frequency Principle/Spectral Bias</strong> (<a href="{{ '/file/Lectures/II.Frequency%20principle.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/lviWVkXlbSE?si=U78KCM4TPWKFsV8I">video</a>)</li>
        <li><strong>Condensation Phenomenon</strong> (<a href="{{ '/file/Lectures/III.Condensation%20phenomenon.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/O6ozmtC-ggs?si=0B8pXHVhGuQKTQBU">video</a>)</li>
        <li><strong>From Condensation to Loss Landscape Analysis</strong> (<a href="{{ '/file/Lectures/IV.From%20condensation%20to%20loss%20landscape%20analysis.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/9NqWWw6n6fQ?si=hjhqRghDK_EuM9pG">video</a>)</li>
        <li><strong>From Condensation to Generalization Theory</strong> (<a href="{{ '/file/Lectures/V.From%20condensation%20to%20generalization%20theory.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/D3PRkF3zC7M?si=knUXC_kJfu-vstwV">video</a>)</li>
      </ol>
    </article>

    <div class="home-materials__side">
      <article class="home-resource">
        <h3>Selected Presentations</h3>
        <ul class="home-presentation-list">
          <li><strong>Towards the Foundation of Deep Learning.</strong> XAGI 2026, Physics of Deep Learning session, Beijing, China, Oct. 18, 2026. (<a href="https://www.x-agi.cc/schedule/">web</a>)</li>
          <li><strong>The Condensation Phenomenon of Deep Neural Networks.</strong> MaD Seminar, New York University, U.S.A., Feb. 13, 2025. (<a href="{{ '/file/Lectures/condensation_courant_0213.pdf' | relative_url }}">slides</a>)</li>
          <li><strong>Optimistic Sample Size Estimate for Deep Neural Networks.</strong> One World Seminar Series on the Mathematics of Machine Learning, Oct. 9, 2024. (<a href="{{ '/file/Lectures/Optimistic%20estimate.pdf' | relative_url }}">slides</a>, <a href="https://youtu.be/s2jNsXmga6A">video</a>)</li>
          <li><strong>Embedding Principle of Loss Landscape of Deep Neural Networks.</strong> Online, 机器学习联合研讨计划, Oct. 16, 2021. (<a href="{{ '/file/Lectures/E-Principle_slides.pdf' | relative_url }}">slides</a>, <a href="https://www.bilibili.com/video/BV1x44y1x7Qg">video</a>)</li>
          <li><strong>Dynamics of Deep Neural Networks--A Fourier Analysis Perspective.</strong> Institute for Advanced Study, Princeton, Oct. 4, 2019. (<a href="{{ '/file/Lectures/dynamics%20of%20DNN.pdf' | relative_url }}">slides</a>, <a href="https://www.ias.edu/video/postdoc/2019/1004-YaoyuZhang">video</a>)</li>
        </ul>
      </article>

      <article class="home-resource home-resource--textbook">
        <h3>Textbook</h3>
        <p><strong>深度学习现象导论：从感知机到大模型</strong><br>Deep Learning Phenomena: From Perceptrons to Large Models</p>
        <p>Zhi-Qin John Xu (许志钦) and Yaoyu Zhang (张耀宇). Publishing House of Electronics Industry (电子工业出版社), 2026. In Chinese.</p>
        <p><a href="{{ '/file/Lectures/Intro_DL_Phenomena_EN.pdf' | relative_url }}">English PDF</a> · <a href="{{ '/file/Lectures/Intro_DL_Phenomena.pdf' | relative_url }}">Chinese lecture notes (2025)</a> · <a href="https://github.com/xuzhiqin1990/understanding_dl">Git Repo</a> · <a href="https://book.douban.com/subject/38376760/">Douban</a></p>
      </article>
    </div>
  </div>
</section>

<section id="artworks" class="home-section home-artworks" aria-labelledby="artworks-title">
  <header class="home-section__header">
    <h2 id="artworks-title">Artworks</h2>
  </header>
  <figure class="home-artwork">
    <a href="{{ '/images/artwork-gifted-by-students.jpg' | relative_url }}" aria-label="View full-size artwork gifted to me by my students">
      <img src="{{ '/images/artwork-gifted-by-students.jpg' | relative_url }}" width="3072" height="4096" loading="lazy" decoding="async" alt="Framed artwork with colorful handwritten ribbons and swirling patterns, gifted to me by my students.">
    </a>
    <figcaption><strong>Artwork Gifted to Me by My Students</strong></figcaption>
  </figure>
</section>

</div>
