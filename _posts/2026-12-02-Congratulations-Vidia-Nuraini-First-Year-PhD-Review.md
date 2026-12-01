---
layout: news-post
title: "Congratulations to Vidia Nuraini on a Satisfactory First-Year PhD Review"
date: 2026-12-02 09:30:00 +1100
categories: news achievements
excerpt: "The Kumar Research Group congratulates Vidia Afina Nuraini on the successful completion of her first-year PhD review and a satisfactory outcome, and commends her dedication and the guidance of her supervisor, Professor Naresh Kumar."
---

<div class="vidia-stage">
<div class="congrats-rise" aria-hidden="true">
    <img class="rise rise-left rise-a" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-left rise-b" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-left rise-c" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-right rise-a" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-right rise-b" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-right rise-c" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
</div>

<div class="post-content">
    <div class="post-image">
        <img src="{{ site.baseurl }}/assets/images/vidia/IMG_8287.jpg" alt="Vidia Afina Nuraini" class="hero-featured-image">
    </div>

    <p>The Kumar Research Group is delighted to congratulate <strong>Vidia Afina Nuraini</strong> on the successful completion of her first-year PhD review, and on a <strong>satisfactory outcome</strong>.</p>

    <p>A first-year review asks a student to show that the project is underway, the questions are sharp, and the work ahead is worth the years still to come. Vidia met that standard. The group commends her dedication through this first year: the hours at the bench, the care in the chemistry, and the commitment she has brought to the synthesis of fused tetracyclic indoles and cyclic peptide mimics.</p>

    <p>That progress has been shaped by the guidance of her supervisor, <strong>Professor Naresh Kumar</strong>. His support, and the standard he sets for medicinal chemistry in this group, have given Vidia a strong foundation for the years ahead. The group thanks him for the supervision that has carried this project through its first year.</p>

    <p>Vidia's research sits with the group's work on antimicrobial resistance: indole-based peptide mimics designed to act where existing antibiotics fail. The first year is the opening chapter. The Kumar Research Group cannot wait to read more about the groundbreaking discoveries still to come from her PhD.</p>

    <p>Congratulations, Vidia. We are proud of you.</p>
</div>
</div>

<style>
.vidia-stage {
    position: relative;
    overflow: hidden;
    width: 100%;
}

.vidia-stage > .post-content {
    position: relative;
    z-index: 1;
    max-width: 640px;
    margin: 0 auto;
    box-sizing: border-box;
}

.post-image {
    margin: 2rem 0;
    text-align: center;
}

.hero-featured-image,
.featured-image {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.hero-featured-image {
    width: auto;
    max-width: min(100%, 340px);
    max-height: 480px;
    object-fit: contain;
    object-position: center top;
}

.post-content p {
    margin-bottom: 1.5rem;
    line-height: 1.65;
    text-align: justify;
}

.congrats-rise {
    position: absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 0;
    pointer-events: none;
    overflow: hidden;
}

.congrats-rise .rise {
    position: absolute;
    height: auto;
    width: min(150px, calc((100% - 720px) / 2 - 24px));
    max-width: calc((100% - 680px) / 2 - 20px);
    opacity: 0;
}

.rise-left { left: 8px; }
.rise-right { right: 8px; }

.rise-left.rise-a { animation: rise-left 15s linear infinite; }
.rise-left.rise-b { width: min(120px, calc((100% - 720px) / 2 - 36px)); animation: rise-left 18s linear infinite; animation-delay: -6s; }
.rise-left.rise-c { animation: rise-left 21s linear infinite; animation-delay: -12s; }

.rise-right.rise-a { animation: rise-right 16s linear infinite; animation-delay: -4s; }
.rise-right.rise-b { width: min(120px, calc((100% - 720px) / 2 - 36px)); animation: rise-right 19s linear infinite; animation-delay: -10s; }
.rise-right.rise-c { animation: rise-right 14s linear infinite; animation-delay: -7s; }

@keyframes rise-left {
    0%   { top: 100%; opacity: 0; transform: rotate(-6deg); }
    12%  { opacity: 1; }
    100% { top: -36%; opacity: 0; transform: rotate(5deg); }
}

@keyframes rise-right {
    0%   { top: 104%; opacity: 0; transform: rotate(7deg); }
    12%  { opacity: 1; }
    100% { top: -34%; opacity: 0; transform: rotate(-4deg); }
}

@media (max-width: 1000px) {
    .congrats-rise { display: none; }
    .vidia-stage > .post-content { max-width: 800px; }
}

@media (prefers-reduced-motion: reduce) {
    .congrats-rise { display: none; }
}
</style>
