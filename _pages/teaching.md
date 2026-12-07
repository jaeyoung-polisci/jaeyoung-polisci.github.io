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

/* Student comments */
.quotes { margin: 0 0 1.6em; }
.quote {
  margin: 0 0 14px;
  padding: 2px 0 2px 16px;
  border-left: 2px solid rgba(59, 91, 146, 0.45);
  font-size: 0.95rem;
  line-height: 1.6;
  font-style: normal;
  color: inherit;
}
.quote p { margin: 0; }
.quote .who {
  display: block;
  margin-top: 4px;
  font-size: 0.8rem;
  color: #6b7280;
}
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
  margin: -0.6em 0 2em;
  line-height: 1.6;
}

/* Certificates */
.cert-row {
  display: grid;
  grid-template-columns: 1fr auto;
  column-gap: 14px;
  padding: 12px 2px;
  border-bottom: 1px solid rgba(128, 128, 128, 0.25);
  font-size: 0.95rem;
  line-height: 1.45;
}
.cert-row .issuer,
.cert-row .desc {
  grid-column: 1 / 3;
  font-size: 0.8rem;
  color: #6b7280;
}
.cert-row .desc { margin-top: 3px; line-height: 1.55; }
.cert-row a { text-decoration: none; border-bottom: 1px solid transparent; }
.cert-row a:hover { border-bottom-color: currentColor; }
.cert-row .cert-title { font-weight: 500; }
.cert-row .cert-links {
  grid-column: 1 / 3;
  margin-top: 6px;
  font-size: 0.78rem;
}
.cert-row .cert-links a { margin-right: 14px; white-space: nowrap; }

/* "More comments" toggle */
.more-quotes summary {
  cursor: pointer;
  list-style: none;
  display: inline-block;
  font-size: 0.88rem;
  color: #3b5b92;
  margin: 2px 0 16px;
}
.more-quotes summary::-webkit-details-marker { display: none; }
.more-quotes summary::after { content: " \25BE"; }
.more-quotes[open] summary::after { content: " \25B4"; }
.more-quotes[open] summary .closed { display: none; }
.more-quotes:not([open]) summary .opened { display: none; }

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
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS272</span>
    <span class="course-title">Women and Politics</span>
    <span class="course-term">Fall 2025</span>
    <div class="course-meta">
      <span class="tag">Facilitating Learning Excellence Award</span>
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS282</span>
    <span class="course-title">Governing Globalization</span>
    <span class="course-term">Fall 2022, Spring 2024</span>
    <div class="course-meta">
      <span class="tag">Ranked Excellent &middot; Outstanding (both terms)</span>
    </div>
  </div>
  <div class="course-row">
    <span class="course-code">PS270</span>
    <span class="course-title">Introduction to Political Theory</span>
    <span class="course-term">Spring 2023</span>
    <div class="course-meta">
      <span class="tag">Ranked Excellent &middot; Outstanding</span>
    </div>
  </div>
</div>

<p class="teaching-note">&ldquo;Ranked Excellent &middot; Outstanding&rdquo; marks semesters in which I was listed with outstanding ratings on the university&rsquo;s List of Teachers Ranked as Excellent by Their Students (department announcements: <a href="https://pol.illinois.edu/news/2023-03-28t140733/summer-and-fall-2022-teachers-ranked-excellent">Fall 2022</a>, <a href="https://pol.illinois.edu/news/2023-09-27t140733/spring-2023-teachers-ranked-excellent">Spring 2023</a>, <a href="https://pol.illinois.edu/news/2024-10-03t141011/spring-2024-teachers-ranked-excellent">Spring 2024</a>). From Fall 2025, that list was replaced by the <a href="https://isg.illinois.edu/teachinginsights">Facilitating Learning Excellence Award</a>, based on student ratings in the new FLEX survey. Full evaluations are available upon request.</p>

## Student Comments

<div class="quotes" markdown="0">
  <blockquote class="quote">
    <p>&ldquo;It is very clear, through the way she has structured discussions, that she has put time and thought into what key takeaways we should glean from that week. Her focus is always on our success, and our discussions are consistently enjoyable.&rdquo;</p>
    <span class="who">Student, PS280 Introduction to International Relations</span>
  </blockquote>
  <blockquote class="quote">
    <p>&ldquo;It was a really difficult semester for me personally. In the midst of this, Jaeyoung showed an extraordinary amount of genuine care and sympathy in a way that allowed me to stay motivated in keeping up with the course content rather than just falling further and further behind. I genuinely believe that the reason I was able to learn so much in this course was because of the understanding, intentional teaching, and personal investment which Jaeyoung demonstrated toward me throughout the semester.&rdquo;</p>
    <span class="who">Student, PS270 Introduction to Political Theory</span>
  </blockquote>
  <blockquote class="quote">
    <p>&ldquo;&hellip;she explained everything clearly and made sure everyone had a general understanding of the topic being covered. Lee welcomed everyone with a kind spirit, which allowed introverted students to engage in the discussion.&rdquo;</p>
    <span class="who">Student, PS272 Women and Politics</span>
  </blockquote>
  <blockquote class="quote">
    <p>&ldquo;A lot of topics that we covered were difficult or controversial but it always felt like it was safe to discuss how we really felt.&rdquo;</p>
    <span class="who">Student, PS270 Introduction to Political Theory</span>
  </blockquote>
  <details class="more-quotes">
    <summary><span class="closed">More comments (11)</span><span class="opened">Show fewer</span></summary>
    <blockquote class="quote">
      <p>&ldquo;Jaeyoung clearly cares about how she teaches and ensuring that the lectures are properly understood through discussion. She also always paused after asking if we have any questions, giving us the time to think about any confusion we had instead of moving on quickly.&rdquo;</p>
      <span class="who">Student, PS270 Introduction to Political Theory</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;Jaeyoung did an excellent job creating a variety of activities to recap the content we had learned through lectures. She meshed lecture-style reviews of required readings with more hands-on group activities wonderfully.&rdquo;</p>
      <span class="who">Student, PS280 Introduction to International Relations</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;The instructor provided very clear detail of what to improve and what was good about the papers. I knew what I could change to make my papers better for the final drafts.&rdquo;</p>
      <span class="who">Student, PS282 Governing Globalization</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;I think that Jaeyoung does an amazing job at showing up to discussion every week excited to lead discussion as well as excited to teach. She was always prepared and was engaging for students. I think the biggest strength was the organization of discussion material and her ability to ask follow up questions after students shared their answers.&rdquo;</p>
      <span class="who">Student, PS270 Introduction to Political Theory</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;Jaeyoung is extremely kind and always willing to help. She has answered countless emails from me and assisted me through this course. &hellip; Additionally, she was the only TA/professor that actually remembered [my] name.&rdquo;</p>
      <span class="who">Student, PS282 Governing Globalization</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;I feel that the TA did a great job trying to push everyone to participate and learn, without making people do anything they are uncomfortable doing. &hellip; I think she was fair with how she cold called, and made the environment less stressful to have to speak in front of the class.&rdquo;</p>
      <span class="who">Student, PS270 Introduction to Political Theory</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;I enjoyed the collaborative classroom environment that was built. I like how we used games like Jeopardy or team games in order to help us learn more about the information we were being told in lecture.&rdquo;</p>
      <span class="who">Student, PS280 Introduction to International Relations</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;She left plenty of comments on my work! This was very helpful considering the more significant assignments required further revisions.&rdquo;</p>
      <span class="who">Student, PS282 Governing Globalization</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;The TA for this course was very kind and wanted her students to succeed. This warmth really encouraged me to participate in class!&rdquo;</p>
      <span class="who">Student, PS282 Governing Globalization</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;That the professor and TA are passionate about what they are teaching about and genuinely want to help the student learn and understand the material.&rdquo;</p>
      <span class="who">Student, PS272 Women and Politics (advice to future students)</span>
    </blockquote>
    <blockquote class="quote">
      <p>&ldquo;Accessible. Returns great feedback. Well-prepared section and beautiful slides.&rdquo;</p>
      <span class="who">Student, PS282 Governing Globalization</span>
    </blockquote>
  </details>
</div>

## Teaching Development

<div class="course-list" markdown="0">
  <div class="cert-row">
    <span class="cert-title">Graduate Teacher Certificate</span>
    <span class="course-term">May 2026</span>
    <span class="issuer">Center for Innovation in Teaching &amp; Learning (CITL), UIUC</span>
    <span class="desc">Requires a pre-semester teaching development program, at least two semesters of teaching at Illinois, a classroom observation with a written reflection, early and end-of-semester student feedback in two semesters, and at least six hours of teaching workshops.</span>
    <span class="cert-links"><a href="/files/graduate_teacher_certificate.pdf" target="_blank" rel="noopener">View certificate (PDF)</a><a href="https://citl.illinois.edu/earn-teaching-certificate/graduate-teacher-certificate" target="_blank" rel="noopener">View full description ↗</a></span>
  </div>
  <div class="cert-row">
    <span class="cert-title">Master Course in Online Teaching</span>
    <span class="course-term">December 2025</span>
    <span class="issuer">Center for Innovation in Teaching &amp; Learning (CITL), UIUC</span>
    <span class="desc">A four-module course on online and hybrid teaching: backward course design, building a learning community, scaffolding instruction, and sustaining student motivation, with a completed deliverable for each module.</span>
    <span class="cert-links"><a href="/files/online_teaching_certificate.pdf" target="_blank" rel="noopener">View certificate (PDF)</a><a href="https://citl.illinois.edu/earn-teaching-certificate/master-course-online-teaching-mcot" target="_blank" rel="noopener">View full description ↗</a></span>
  </div>
  <div class="cert-row">
    <span class="cert-title">Graduate College Mentoring Certificate</span>
    <span class="course-term">July 2026</span>
    <span class="issuer">Graduate College, UIUC</span>
    <span class="desc">Recognizes a sustained research mentoring relationship (at least 15 mentor&ndash;mentee meetings), three hours of mentorship training, and a written mentoring philosophy with reflections on inclusive mentoring.</span>
    <span class="cert-links"><a href="/files/mentoring_certificate.pdf" target="_blank" rel="noopener">View certificate (PDF)</a><a href="https://grad.illinois.edu/professional-development/graduate-college-mentoring-certificate" target="_blank" rel="noopener">View full description ↗</a></span>
  </div>
</div>
