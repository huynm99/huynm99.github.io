---
permalink: /
title: "About"
excerpt: "About me"
author_profile: true
redirect_from:
  - "/wordpress/"
  - "/wordpress/index.html"
---

{% include base_path %}

I am **Huy Nguyen**, a final-year Ph.D. candidate in Statistics at [The University of Texas at Austin](https://stat.utexas.edu/), where I am fortunate enough to be advised by Prof. [Nhat Ho](https://nhatptnk8912.github.io/) and Prof. [Alessandro Rinaldo](https://arinaldo.github.io/). 

My research develops **statistical foundations for modern AI**, with a particular focus on **mixture-of-experts (MoE), multimodal learning, and efficient adaptation of large-scale models**, which is organized around three closely connected themes:

- **Statistical understanding of modern AI architectures.** I study how gating mechanisms, expert structures, and routing rules determine statistical sample complexity and expert specialization in MoE. Beyond MoE, I also investigate the statistical properties of self-attention mechanisms, including how different attention formulations affect sample efficiency.
- **Statistical principles for AI architecture design.** I study how these statistical insights can be translated into architectural principles for modern AI systems. This perspective motivates new designs for sparse MoE, multimodal learning, and attention-based models that aim to improve scalability, specialization and efficiency.
- **Efficient adaptation of large-scale models.** I investigate how the structure and capacity of lightweight adaptation mechanisms affect the efficiency of adapting large pretrained models. My work focuses on methods such as low-rank adaptation and prompt-based tuning, with an emphasis on their statistical efficiency and principled design.

## Industry Experience

- **Morgan Stanley**, Machine Learning Research --- Summer Associate, Summer 2026.
- **Microsoft AI** --- Research Intern, Summer 2024.

## Recent News

<style>
.recent-news-scroll {
  max-height: 300px;
  overflow-y: auto;
  padding: 0.75rem 1rem;
  margin-bottom: 1.5rem;
  border: 1px solid #d5d9dc;
  border-radius: 6px;
  scrollbar-gutter: stable;
}
.recent-news-scroll:focus {
  outline: 2px solid #3273a8;
  outline-offset: 3px;
}
.recent-news-scroll > ul {
  margin: 0;
  padding-left: 1.25rem;
}
.recent-news-scroll li + li {
  margin-top: 0.65rem;
}
@media print {
  .recent-news-scroll {
    max-height: none;
    overflow: visible;
    border: 0;
    padding: 0;
  }
  .recent-news-hint {
    display: none;
  }
}
</style>

<p class="recent-news-hint" id="recent-news-hint"><small>Scroll to see older updates.</small></p>

<div class="recent-news-scroll" role="region" aria-label="Recent news" aria-describedby="recent-news-hint" tabindex="0" markdown="1">

- **[Dec 2026]** Our paper [*Sigmoid Self-Attention has Lower Sample Complexity than Softmax Self-Attention: A Mixture-of-Experts Perspective*](https://arxiv.org/pdf/2502.00281) was accepted with minor revision to *JMLR*.
- **[Nov 2026]** Our new paper [*When Does Sparse Routing Help? The Geometry of Expert Separation in Mixture of Experts*](https://arxiv.org/abs/2611.01602) is now available on arXiv.
- **[Sep 2026]** Our paper [*A Statistical Theory of Gated Attention through the Lens of Hierarchical Mixture of Experts*](https://arxiv.org/abs/2602.01468) was accepted to NeurIPS 2026.
- **[Sep 2026]** Our new paper [*Characterizing Heterogeneous Rates in Finite Mixture Estimation via Partial Optimal Transport*](https://arxiv.org/abs/2609.16622) is available on arXiv.
- **[Sep 2026]** I was selected as a recipient of the *Outstanding Graduate Research Fellowship* at UT Austin.
- **[Aug 2026]** I will serve as a Senior Program Committee member for AAAI 2027.
- **[Jun 2026]** Our new paper [*On the Geometry of Separation in Finite Gaussian Mixtures*](https://arxiv.org/abs/2606.16179) is available on arXiv.
- **[May 2026]** I was recognized as an ICML 2026 Silver Reviewer.
- **[Jan 2026]** Two papers on prompt-based tuning ([1](https://arxiv.org/pdf/2509.24483), [2](https://arxiv.org/abs/2501.18936)) were accepted to ICLR 2026.
- **[Dec 2025]** Our paper [*Convergence Rates for Softmax Gating Mixture of Experts*](https://ieeexplore.ieee.org/document/11311504) was accepted to *IEEE Transactions on Information Theory*.
- **[Sep 2025]** Our paper [*On Minimax Estimation of Parameters in Softmax-Contaminated Mixture of Experts*](https://arxiv.org/abs/2505.18455) was accepted to NeurIPS 2025.
- **[May 2025]** Two papers on parameter-efficient adaptation ([1](https://arxiv.org/abs/2502.03044), [2](https://arxiv.org/abs/2502.03029)) were accepted to ICML 2025.

</div>

## Professional Service

- **Senior Program Committee:** AAAI 2027.
- **Conference Reviewer:** ICML (2022--2027), NeurIPS (2022--2026), AISTATS (2022--2027), ICLR (2024--2027), AAAI (2025--2026).
- **Journal Reviewer:** *Journal of Machine Learning Research (JMLR)*, *Electronic Journal of Statistics (EJS)*, *IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)*, *Transactions on Machine Learning Research (TMLR)*.
- **Seminar Co-organizer:** [StatML@UT](https://sites.google.com/view/statmlut/people?authuser=0), The University of Texas at Austin.

## Visitors

<div class="homepage-visitor-map" style="width: 100%; max-width: 350px; margin: 0 auto;" role="region" aria-label="Homepage visitor map and pageview count">
  <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?d=ANjKo8tCUIVuLyqM-OYBbrFrnCKEV-HsK5RyT4UtEWY&amp;cl=ffffff&amp;w=a"></script>
  <noscript>
    <a href="https://mapmyvisitors.com/web/1c9gx" title="View homepage visitor statistics">
      <img src="https://mapmyvisitors.com/map.png?d=ANjKo8tCUIVuLyqM-OYBbrFrnCKEV-HsK5RyT4UtEWY&amp;cl=ffffff" alt="World map of homepage visitors" style="max-width: 100%; height: auto;" />
    </a>
  </noscript>
</div>
