---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

Hi, I'm **Chunlin Gong (巩春林)**, a first-year Ph.D. student in Computer Science at the **University of Minnesota, Twin Cities**, advised by [Prof.&nbsp;Mattia&nbsp;Fazzini](https://www-users.cse.umn.edu/~mfazzini/) and [Prof.&nbsp;Caiwen&nbsp;Ding](https://caiwending.github.io/). Before my Ph.D., I was a research intern at **Shanghai AI Laboratory** and the **Institute of Automation, Chinese Academy of Sciences (CASIA)**.

My research focuses on **LLM agents**: understanding why they fail, and making them both more capable and more trustworthy.

<div class="research-directions">
  <div class="direction">
    <p class="direction-title"><svg class="direction-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 8V4H8"/><rect width="16" height="12" x="4" y="8" rx="2"/><path d="M2 14h2"/><path d="M20 14h2"/><path d="M15 13v2"/><path d="M9 13v2"/></svg>Agent Intelligence</p>
    <p>Improving how agents reason, plan, and solve long-horizon software engineering tasks, through post-training, reinforcement learning, and self-evolving agents.</p>
  </div>
  <div class="direction">
    <p class="direction-title"><svg class="direction-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/><path d="m9 12 2 2 4-4"/></svg>Trustworthy Agents</p>
    <p>Making agents safe, robust, and interpretable, from mechanistic analysis of reasoning to safety evaluation and defense for agentic systems.</p>
  </div>
</div>

<div class="notice--info" markdown="1">
**I am looking for research internships for Summer 2027** (U.S., May–August) in coding agents, agentic post-training and RL, and AI safety. Please feel free to reach out at [gong0226@umn.edu](mailto:gong0226@umn.edu).
</div>

<span class='anchor' id='news'></span>

# News

- *2026.12*: DELAD was accepted to **ICSE 2027**.
- *2026.09*: Started my Ph.D. in Computer Science at the University of Minnesota.
- *2026.08*: CogniDir was accepted to the **EMNLP 2026** Main Conference.
- *2026.05*: CoT is Not the Chain of Truth was accepted to **ICML 2026**.

<span class='anchor' id='publications'></span>

# Publications (* Equal Contribution)

<div class="paper-box">
  <div class="paper-box-image">
    <div class="badge">ICSE 2027</div>
    <img src="./images/DELAD.png?v=20261220" alt="DELAD overview: feature selection, feature calculation, and temporal anomaly detection" style="width:500px;height:200px;max-width:100%;object-fit:cover;object-position:center;">
  </div>

  <div class="paper-box-text">
    <p><strong>Data-Efficient Log Anomaly Detection Using Frozen LLM Features</strong></p>

    <p><strong>Chunlin Gong</strong>, Kun Chen, Dongyeop Kang, Caiwen Ding, Mattia Fazzini</p>

    <ul>
      <li>DELAD detects anomalous log events from frozen LLM features. Across BGL, Thunderbird, and HDFS, it reaches an average F1 of 0.968 while using 0.105% labeled data on average.</li>
      <li><a href="https://github.com/cheslyn0712/DELAD">Code</a></li>
    </ul>
  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <div class="badge" style="background-color: #e74c3c;">ICML 2026</div>
    <img src="./images/CoT.png" alt="CoT is Not the Chain of Truth project figure" style="width:500px;height:200px;object-fit:cover;">
  </div>

  <div class="paper-box-text">
    <p><a href="/projects/cot-chain-of-truth/">
      <strong>CoT is Not the Chain of Truth: An Empirical Internal Analysis of Reasoning LLMs for Fake News Generation</strong>
    </a></p>


    <p>Zhao Tong*, <strong>Chunlin Gong*</strong>, Yiping Zhang, Haichao Shi, Qiang Liu, Xingcheng Xu, Shu Wu, Xiao-Yu Zhang</p>
    
    <ul>
      <li>We connect chain-of-thought safety, mechanistic interpretability, and targeted attention-head fine-tuning for AI safety in reasoning LLMs. Across five models, updating 0.64%-1.95% of parameters improves CoT safety by 67.1 percentage points on News and 55.0 on HarmBench on average.</li>
      <li><a href="https://proceedings.mlr.press/v306/tong26e.html">Paper</a> · <a href="https://arxiv.org/abs/2602.04856">Preprint</a> · <a href="https://github.com/cheslyn0712/CoT_is_Not_the_Chain_of_Truth">Code</a> · <a href="/projects/cot-chain-of-truth/">Project</a></li>
      <li>Research perspective: <a href="/research/reasoning-trace-safety/">AI Safety and Mechanistic Interpretability of Chain-of-Thought Reasoning</a></li>
    </ul>
  </div>
</div>



<div class="paper-box">
  <div class="paper-box-image">
    <div class="badge">EMNLP 2026 Main</div>
    <img src="./images/AdComment.png" alt="CogniDir project figure" width="500" height="300">
  </div>

  <div class="paper-box-text">
    <p><a href="/projects/cognidir/">
      <strong>CogniDir: Combating Cognitive Malicious Comments via Adaptive Distributional Learning for Robust Fake News Detection</strong>
    </a></p>


    <p>Zhao Tong*, <strong>Chunlin Gong*</strong>, Yimeng Gu, Haichao Shi, Qiang Liu, Shu Wu, Xingcheng Xu, Xiao-Yu Zhang</p>
    
    <ul>
      <li>CogniDir strengthens comment-aware fake news detection with mechanism-specific malicious comments and adaptive adversarial training mixtures. InfoDirichlet Resampling updates exposure across attack groups using vulnerability feedback.</li>
      <li><a href="https://aclanthology.org/2026.emnlp-main.655/">Paper</a> · <a href="https://arxiv.org/abs/2510.09712">Preprint</a> · <a href="https://github.com/cheslyn0712/CogniDir">Code</a> · <a href="/projects/cognidir/">Project</a></li>
      <li>Research perspective: <a href="/research/robust-fake-news-detection/">Robust Fake News Detection under Adversarial Social Context</a></li>
    </ul>
  </div>
</div>


<span class='anchor' id='ongoing-research'></span>

# Ongoing Research

- **Agentic reinforcement learning for long-horizon software engineering.** Training coding agents on repository-scale tasks, evaluated on SWE-bench Pro and DeepSWE.
- **Safety alignment for LLM agents.** Improving the safety of agents, code generation, and question answering, evaluated on AgentDojo, RMCBench, and JailbreakBench.

<span class='anchor' id='research-experience'></span>

# Research Experience

<div class="cv-entry">
  <img class="cv-logo" src="./images/AI_LAB.png" alt="Shanghai AI Laboratory">
  <div class="cv-body">
    <div class="cv-row"><span class="cv-org">Shanghai AI Laboratory</span><span class="cv-date">Nov. 2025 – May 2026</span></div>
    <div class="cv-role">LLM Research Intern · Shanghai, China · Mentor: Prof. Xingcheng Xu</div>
    <ul>
      <li>Studied unsafe reasoning in reasoning LLMs: located safety-relevant attention heads with Jacobian spectral analysis and evaluated targeted fine-tuning across five models (ICML 2026, co-first author).</li>
    </ul>
  </div>
</div>

<div class="cv-entry">
  <img class="cv-logo" src="./images/UMN.jpeg" alt="University of Minnesota">
  <div class="cv-body">
    <div class="cv-row"><span class="cv-org">University of Minnesota</span><span class="cv-date">Aug. 2025 – Present</span></div>
    <div class="cv-role">Research Assistant · Minneapolis, MN · Mentor: Prof. Mattia Fazzini</div>
    <ul>
      <li>Research on log anomaly detection for software systems (DELAD, first author, accepted to ICSE 2027).</li>
    </ul>
  </div>
</div>

<div class="cv-entry">
  <img class="cv-logo" src="./images/CAS.jpg" alt="Chinese Academy of Sciences">
  <div class="cv-body">
    <div class="cv-row"><span class="cv-org">Institute of Automation, Chinese Academy of Sciences</span><span class="cv-date">Jun. 2025 – May 2026</span></div>
    <div class="cv-role">Algorithm Research Intern · Beijing, China · Mentors: Prof. Shu Wu and Prof. Zhao Tong</div>
    <ul>
      <li>Studied the robustness of fake news detectors against LLM-generated adversarial comments and developed adaptive adversarial training (EMNLP 2026 Main, co-first author).</li>
    </ul>
  </div>
</div>

<span class='anchor' id='education'></span>

# Education

<div class="cv-entry">
  <img class="cv-logo" src="./images/UMN.jpeg" alt="University of Minnesota">
  <div class="cv-body">
    <div class="cv-row"><span class="cv-org">University of Minnesota, Twin Cities</span><span class="cv-date"><em>Minneapolis, MN</em></span></div>
    <div class="cv-degree">
      <div class="cv-row"><span class="cv-degree-name">Ph.D. in Computer Science</span><span class="cv-date">Expected Graduation May 2031</span></div>
      <div class="cv-note">Advised by Prof. Mattia Fazzini and Prof. Caiwen Ding</div>
    </div>
    <div class="cv-degree">
      <div class="cv-row"><span class="cv-degree-name">B.A. in Computer Science</span><span class="cv-date">Graduated May 2026</span></div>
    </div>
  </div>
</div>

<span class='anchor' id='honors-and-awards'></span>

# Honors and Awards

- *2025*: Undergraduate Research Opportunities Program (UROP) Award, University of Minnesota.
- *2025*: Shandong Provincial Natural Science Foundation, funded project (sole student member).
- *2023*: Bronze Medal, ACM-ICPC China Invitational Contest.
- *2021*: Second Prize, National Olympiad in Informatics in Provinces (NOIP).
