---
permalink: /
title: "About My Lab"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Welcome to my lab homepage! We are an interdisciplinary research team who are interest in bioactive smart-delivery system design based in Department of Food Science and Nutrition at **The Hong Kong Polytechnic University (PolyU)**, Hong Kong.

## Research Interests
My lab focuses on developing **bioactive smart-delivery systems** to enhance the stability, control-release, bioaccessibility, and functional efficacy of various bioactives (phytochemicals, probiotics, small gene sequences, peptides, etc.) for food, pharmaceutical, and personal care applications, including:
* **"Green" colloidal emulsifiers and Pickering emulsions**
* **Emulsions and gels delivery system**
* **3D-printed food & dysphagia food**
* **Smart biomass-based nano/microparticle delivery system for diseases prevention/treatment**
* **Machine-learning/AI oriented delivery system development**

<div class="lab-carousel" id="labCarousel">
  <div class="lab-carousel-track">
    <div class="lab-carousel-slide active">
      <img src="/images/Pickering-1.png" alt="Pickering emulsion research highlight">
    </div>
    <div class="lab-carousel-slide">
      <img src="/images/3D-1.png" alt="3D-printed food research highlight">
    </div>
    <div class="lab-carousel-slide">
      <img src="/images/soft-1.png" alt="Soft matter research highlight">
    </div>
    <div class="lab-carousel-slide">
      <img src="/images/cancer-1.png" alt="Cancer therapy research highlight">
    </div>
  </div>

  <button class="lab-carousel-btn prev" type="button" onclick="moveSlide(-1)" aria-label="Previous slide">&#10094;</button>
  <button class="lab-carousel-btn next" type="button" onclick="moveSlide(1)" aria-label="Next slide">&#10095;</button>
</div>

<style>
  .lab-carousel {
    position: relative;
    width: 100%;
    max-width: 100%;
    margin: 12px 0;
    overflow: hidden;
    border-radius: 4px;
    background: #000;
  }

  .lab-carousel-slide {
    display: none;
    width: 100%;
  }

  .lab-carousel-slide.active {
    display: block;
  }

  .lab-carousel-slide img {
    width: 100%;
    height: auto;
    display: block;
    object-fit: cover;
    margin: 0;
  }

  .lab-carousel-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0, 0, 0, 0.35);
    color: #fff;
    border: none;
    font-size: 28px;
    font-weight: bold;
    padding: 12px 14px;
    cursor: pointer;
    z-index: 10;
    line-height: 1;
    transition: background 0.2s;
  }

  .lab-carousel-btn:hover {
    background: rgba(0, 0, 0, 0.65);
  }

  .lab-carousel-btn.prev {
    left: 0;
  }

  .lab-carousel-btn.next {
    right: 0;
  }
</style>

<script>
  let currentSlide = 0;
  function moveSlide(step) {
    const slides = document.querySelectorAll('#labCarousel .lab-carousel-slide');
    if (!slides.length) return;
    slides[currentSlide].classList.remove('active');
    currentSlide = (currentSlide + step + slides.length) % slides.length;
    slides[currentSlide].classList.add('active');
  }
</script>

We welcome responsible and passionate students/researchers to join our team.
Please send your CV and cover letter to Prof. Xuanxuan Lu via email **xuanxuan.lu@polyu.edu.hk**. 
