---
layout: single
title: "Teaching"
permalink: /teaching/
author_profile: true
excerpt: "Teaching experience of Jaeyoung Lee at the University of Illinois Urbana-Champaign."
read_time: false
show_date: false
---

<style>
/* ── Teaching page styles ───────────────────────────────────────── */
/* Edit values here once — they apply to every course card below.    */

/* Compact course list: one row per course */
.course-list {
  border-top: 1px solid rgba(128, 128, 128, 0.25);
  margin: 0 0 1.6em;
}
.course-row {
  display: grid;
  grid-template-columns: 64px 1fr auto;
  column-gap: 14px;
  row-gap: 3px;
  padding: 11px 2px;
  border-bottom: 1px solid rgba(128, 128, 128, 0.25);
  font-size: 0.95rem;
  line-height: 1.45;
}
.course-code { font-weight: 600; white-space: nowrap; }
.course-title { min-width: 0; }
.course-term {
  font-size: 0.85rem;
  color: #6b7280;
  white-space: nowrap;
  text-align: right;
}
.course-meta {
  grid-column: 2 / 4;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px 12px;
  font-size: 0.8rem;
  color: #6b7280;
}
.course-meta .tag {
  color: #3b5b92;
  border: 1px solid rgba(59, 91, 146, 0.35);
  border-radius: 4px;
  padding: 0 7px;
}
.course-meta a {
  text-decoration: none;
  border-bottom: 1px solid transparent;
}
.course-meta a:hover { border-bottom-color: currentColor; }
@media (max-width: 600px) {
  .course-row { grid-template-columns: 1fr auto; }
  .course-code { grid-column: 1; }
  .course-term { grid-column: 2; grid-row: 1; }
  .course-title { grid-column: 1 / 3; }
  .course-meta { grid-column: 1 / 3; }
}

.teaching-note {
  font-size: 0.85rem;
  opacity: 0.6;
  margin-top: 18px;
  line-height: 1.6;
}

/* Award heading + photo gallery */
.gallery {
  position: relative;
  border: 1px solid rgba(128, 128, 128, 0.25);
  border-radius: 10px;
  background: rgba(128, 128, 128, 0.04);
  margin-bottom: 28px;
  padding: 14px 0 10px;
}
.gallery-track {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  scrollbar-width: none;
}
.gallery-track::-webkit-scrollbar { display: none; }
.gallery-slide {
  flex: 0 0 100%;
  scroll-snap-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: zoom-in;
  border-bottom: none !important;
  text-decoration: none;
}
.gallery-slide img {
  display: block;
  height: 240px;
  width: auto;
  max-width: calc(100% - 96px);
  object-fit: contain;
  border-radius: 6px;
}
.gallery-slide .cap {
  margin-top: 10px;
  padding: 0 56px;
  max-width: 640px;
  text-align: center;
  font-size: 0.8rem;
  line-height: 1.5;
  color: #6b7280;
}
.gallery-slide .cap b {
  display: block;
  font-size: 0.92rem;
  font-weight: 500;
  color: #313131;
}
.gallery-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 34px;
  height: 34px;
  border-radius: 50%;
  border: 1px solid rgba(128, 128, 128, 0.3);
  background: #fff;
  color: #333;
  font-size: 1.1rem;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}
.gallery-btn.prev { left: 12px; }
.gallery-btn.next { right: 12px; }
.gallery-dots {
  display: flex;
  justify-content: center;
  gap: 6px;
  margin-top: 8px;
}
.gallery-dots button {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  border: 0;
  padding: 0;
  background: rgba(128, 128, 128, 0.35);
  cursor: pointer;
}
.gallery-dots button.on { background: #3b5b92; }

/* Full-size photo overlay */
.photo-overlay {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0, 0, 0, 0.85);
  align-items: center;
  justify-content: center;
  padding: 24px;
  cursor: zoom-out;
}
.photo-overlay.open { display: flex; }
.photo-overlay img {
  max-width: 100%;
  max-height: 100%;
  border-radius: 6px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}
@media (max-width: 600px) {
  .gallery-slide img { height: 200px; max-width: calc(100% - 80px); }
}
</style>

## Teaching Award

<div class="gallery" id="award-gallery" markdown="0">
  <div class="gallery-track">
    <a class="gallery-slide" href="{{ '/images/teaching_award_2025_card.jpg' | relative_url }}">
      <img src="{{ '/images/teaching_award_2025_card.jpg' | relative_url }}" alt="Jaeyoung Lee receiving the A. Belden Fields Award at the 2025 Political Science Awards Banquet">
      <span class="cap"><b>A. Belden Fields Award for Excellence in Undergraduate Teaching as a Teaching Assistant</b>Department of Political Science, UIUC &middot; 2025 Awards Banquet</span>
    </a>
    <a class="gallery-slide" href="{{ '/images/student_card_1.jpg' | relative_url }}">
      <img src="{{ '/images/student_card_1.jpg' | relative_url }}" alt="Handwritten thank-you card from a student">
      <span class="cap"><b>A thank-you card from a student</b>PS280 Introduction to International Relations &middot; Spring 2026</span>
    </a>
  </div>
  <button type="button" class="gallery-btn prev" aria-label="Previous photo">&#8249;</button>
  <button type="button" class="gallery-btn next" aria-label="Next photo">&#8250;</button>
  <div class="gallery-dots"></div>
</div>

<div class="photo-overlay" id="photo-overlay" markdown="0">
  <img src="" alt="">
</div>

<script>
(function () {
  var g = document.getElementById('award-gallery');
  var overlay = document.getElementById('photo-overlay');
  if (!g || !overlay) { return; }
  var track = g.querySelector('.gallery-track');
  var slides = g.querySelectorAll('.gallery-slide');
  var prev = g.querySelector('.prev'), next = g.querySelector('.next');
  var dotsBox = g.querySelector('.gallery-dots');
  var big = overlay.querySelector('img');
  var cur = 0, open = -1;

  if (slides.length < 2) { prev.style.display = 'none'; next.style.display = 'none'; }

  Array.prototype.forEach.call(slides, function (s, i) {
    var d = document.createElement('button');
    d.type = 'button';
    d.setAttribute('aria-label', 'Photo ' + (i + 1));
    d.addEventListener('click', function () { go(i); });
    dotsBox.appendChild(d);
    s.addEventListener('click', function (e) { e.preventDefault(); show(i); });
  });
  var dots = dotsBox.querySelectorAll('button');

  function update() {
    Array.prototype.forEach.call(dots, function (d, i) { d.className = i === cur ? 'on' : ''; });
  }
  function go(i) {
    cur = (i + slides.length) % slides.length;
    track.scrollTo({ left: cur * track.clientWidth });
    update();
  }
  prev.addEventListener('click', function () { go(cur - 1); });
  next.addEventListener('click', function () { go(cur + 1); });
  track.addEventListener('scroll', function () {
    var i = Math.round(track.scrollLeft / track.clientWidth);
    if (i !== cur) { cur = i; update(); }
  });

  function show(i) {
    open = (i + slides.length) % slides.length;
    big.src = slides[open].getAttribute('href');
    big.alt = slides[open].querySelector('img').alt;
    overlay.className = 'photo-overlay open';
  }
  function hide() { overlay.className = 'photo-overlay'; open = -1; }
  overlay.addEventListener('click', hide);
  document.addEventListener('keydown', function (e) {
    if (open < 0) { return; }
    if (e.key === 'Escape') { hide(); }
    if (e.key === 'ArrowRight') { show(open + 1); }
    if (e.key === 'ArrowLeft') { show(open - 1); }
  });
  update();
})();
</script>

## Instructor of Record

<div class="course-list" markdown="0">
  <div class="course-row">
    <span class="course-code">PS241</span>
    <span class="course-title">Comparative Politics in Developing Nations</span>
    <span class="course-term">Summer 2025</span>
    <!-- To add a report link, uncomment:
    <div class="course-meta">
      <a href="/files/ps241_evaluation.pdf">Report</a>
    </div>
    -->
  </div>
</div>

## Teaching Assistant

<div class="course-list" markdown="0">
  <div class="course-row">
    <span class="course-code">PS280</span>
    <span class="course-title">Introduction to International Relations</span>
    <span class="course-term">Spring 2026</span>
    <div class="course-meta">
      <span class="tag">Facilitating Learning Excellence Award</span>
      <a href="/files/ps280_evaluation.pdf">Report</a>
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS272</span>
    <span class="course-title">Women and Politics</span>
    <span class="course-term">Fall 2025</span>
    <div class="course-meta">
      <span class="tag">Facilitating Learning Excellence Award</span>
      <a href="/files/ps272_evaluation.pdf">Report</a>
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS282</span>
    <span class="course-title">Governing Globalization</span>
    <span class="course-term">Fall 2022, Spring 2024</span>
    <div class="course-meta">
      <span class="tag">Ranked Excellent &middot; Outstanding (both terms)</span>
      <a href="/files/ps282_evaluation.pdf">Report (Spring 2024)</a>
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS270</span>
    <span class="course-title">Introduction to Political Theory</span>
    <span class="course-term">Spring 2023</span>
    <div class="course-meta">
      <span class="tag">Ranked Excellent &middot; Outstanding</span>
      <a href="/files/ps270_evaluation.pdf">Report</a>
    </div>
  </div>
</div>

<p class="teaching-note">&ldquo;Ranked Excellent &middot; Outstanding&rdquo; marks semesters in which I was listed with outstanding ratings on the university&rsquo;s List of Teachers Ranked as Excellent by Their Students (department announcements: <a href="https://pol.illinois.edu/news/2023-03-28t140733/summer-and-fall-2022-teachers-ranked-excellent">Fall 2022</a>, <a href="https://pol.illinois.edu/news/2023-09-27t140733/spring-2023-teachers-ranked-excellent">Spring 2023</a>, <a href="https://pol.illinois.edu/news/2024-10-03t141011/spring-2024-teachers-ranked-excellent">Spring 2024</a>). From Fall 2025, that list was replaced by the <a href="https://isg.illinois.edu/teachinginsights">Facilitating Learning Excellence Award</a>, based on student ratings in the new FLEX survey.</p>
