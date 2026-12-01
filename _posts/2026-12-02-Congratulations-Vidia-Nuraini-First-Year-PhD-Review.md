---
layout: news-post
title: "Congratulations to Vidia Nuraini on a Satisfactory First-Year PhD Review"
date: 2026-12-02 09:30:00 +1100
categories: news achievements
excerpt: "The Kumar Research Group congratulates Vidia Afina Nuraini on the successful completion of her first-year PhD review and a satisfactory outcome, and commends her dedication and the guidance of her supervisor, Professor Naresh Kumar."
---

<div class="vidia-stage">
<div class="lane lane-left" aria-hidden="true">
    <img class="rise rise-a" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-b" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-c" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
</div>

<div class="post-content">
    <div class="post-image">
        <img src="{{ site.baseurl }}/assets/images/vidia/IMG_8287.jpg" alt="Vidia Afina Nuraini" class="hero-featured-image">
    </div>

    <p>The Kumar Research Group is delighted to congratulate <strong>Vidia Afina Nuraini</strong> on the successful completion of her first-year PhD review, and on a <strong>satisfactory outcome</strong>.</p>

    <p>A first-year review asks a student to show that the project is underway, the questions are sharp, and the work ahead is worth the years still to come. Vidia met that standard. The group commends her dedication through this first year: the hours at the bench, the care in the chemistry, and the commitment she has brought to the synthesis of fused tetracyclic indoles and cyclic peptide mimics.</p>

    <p>That progress has been shaped by the guidance of her supervisor, Professor Naresh Kumar. His support, and the standard he sets for medicinal chemistry in this group, have given Vidia a strong foundation for the years ahead. The group thanks him for the supervision that has carried this project through its first year.</p>

    <p>Vidia's research sits with the group's work on antimicrobial resistance: indole-based peptide mimics designed to act where existing antibiotics fail. The first year is the opening chapter. The Kumar Research Group cannot wait to read more about the groundbreaking discoveries still to come from her PhD.</p>

    <p>Congratulations, Vidia. We are proud of you.</p>
</div>

<div class="lane lane-right" aria-hidden="true">
    <img class="rise rise-a" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-b" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
    <img class="rise rise-c" src="{{ site.baseurl }}/assets/images/vidia/congratulations-flow.png" alt="">
</div>
</div>

<style>
.vidia-stage {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 680px) minmax(0, 1fr);
    column-gap: 28px;
    align-items: stretch;
    width: 100%;
}

.lane {
    position: relative;
    overflow: hidden;
    min-height: 100%;
    pointer-events: none;
}

.vidia-stage > .post-content {
    position: relative;
    z-index: 1;
    max-width: 680px;
    margin: 0;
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

.lane .rise {
    position: absolute;
    width: min(100%, 190px);
    height: auto;
    opacity: 0;
}

.lane-left .rise { right: 0; left: auto; }
.lane-right .rise { left: 0; right: auto; }

.lane-left .rise-a { animation: rise-side 15s linear infinite; }
.lane-left .rise-b { width: min(100%, 140px); animation: rise-side 18s linear infinite; animation-delay: -6s; }
.lane-left .rise-c { animation: rise-side 21s linear infinite; animation-delay: -12s; }

.lane-right .rise-a { animation: rise-side 16s linear infinite; animation-delay: -4s; }
.lane-right .rise-b { width: min(100%, 145px); animation: rise-side 19s linear infinite; animation-delay: -10s; }
.lane-right .rise-c { animation: rise-side 14s linear infinite; animation-delay: -7s; }

@keyframes rise-side {
    0%   { top: 100%; opacity: 0; transform: rotate(-4deg); }
    14%  { opacity: 1; }
    100% { top: -42%; opacity: 0; transform: rotate(4deg); }
}

@media (max-width: 860px) {
    .vidia-stage {
        display: block;
    }

    .lane { display: none; }

    .vidia-stage > .post-content {
        max-width: 800px;
        margin: 0 auto;
    }
}

@media (prefers-reduced-motion: reduce) {
    .lane { display: none; }
    .vidia-stage { display: block; }
    .vidia-stage > .post-content { max-width: 800px; margin: 0 auto; }
}
</style>
