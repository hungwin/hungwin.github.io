---
layout: default
title: Home
---
<header class="page-head">
  <h1>{{ site.author.name }}</h1>
  <p class="tagline">{{ site.author.tagline }}</p>
</header>

<div class="prose">
  <figure class="photo">
    <img src="{{ site.author.photo | relative_url }}" alt="Photo of {{ site.author.name }}">
    <figcaption>
      <img id="email-reveal" class="email-img" src="{{ '/assets/img/email.png' | relative_url }}" alt="Email address (image)">
      <ul class="icons">
        <li><button type="button" id="email-toggle" class="email-toggle" aria-label="Show email address" title="Email" aria-expanded="false" aria-controls="email-reveal">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><rect x="1" y="4" width="22" height="16" rx="3" fill="currentColor"/><path d="M3.5 7.5 12 14l8.5-6.5" fill="none" stroke="var(--bg)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button></li>
        {% if site.author.scholar %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.scholar }}" aria-label="Google Scholar" title="Google Scholar">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><path fill="currentColor" d="M5 13.18v4L12 21l7-3.82v-4L12 17l-7-3.82zM12 3L1 9l11 6 9-4.91V17h2V9L12 3z"/></svg>
        </a></li>
        {% endif %}
        {% if site.author.github %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.github }}" aria-label="GitHub" title="GitHub">
          <svg viewBox="0 0 16 16" width="30" height="30" aria-hidden="true"><path fill="currentColor" d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/></svg>
        </a></li>
        {% endif %}
        {% if site.author.linkedin %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.linkedin }}" aria-label="LinkedIn" title="LinkedIn">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><rect x="1" y="1" width="22" height="22" rx="4" fill="currentColor"/><g fill="var(--bg)"><circle cx="7.2" cy="7.4" r="1.8"/><rect x="5.6" y="10" width="3.2" height="8.4"/><path d="M10.6 10h3v1.2c.5-.9 1.5-1.4 2.7-1.4 2.4 0 3.3 1.5 3.3 3.9v4.7h-3.2v-4.2c0-1.1-.4-1.8-1.4-1.8-1 0-1.5.7-1.5 1.8v4.2h-3z"/></g></svg>
        </a></li>
        {% endif %}
      </ul>
      <button type="button" id="backstory-toggle" class="backstory-toggle" aria-expanded="false" aria-controls="backstory">Read my backstory</button>
    </figcaption>
  </figure>
  <script>
    (function () {
      var b = document.getElementById('email-toggle'), img = document.getElementById('email-reveal');
      b.addEventListener('click', function () {
        var show = !img.classList.contains('show');
        img.classList.toggle('show', show);
        b.setAttribute('aria-expanded', show);
        b.setAttribute('aria-label', show ? 'Hide email address' : 'Show email address');
      });
    })();
    (function () {
      var b = document.getElementById('backstory-toggle');
      b.addEventListener('click', function () {
        var box = document.getElementById('backstory');
        var open = box.hasAttribute('hidden');
        if (open) box.removeAttribute('hidden'); else box.setAttribute('hidden', '');
        b.setAttribute('aria-expanded', open);
        b.textContent = open ? 'Hide my backstory' : 'Read my backstory';
        frame();
      });
      // Draw the outline: a rounded box with a rounded notch around the photo column.
      function frame() {
        var box = document.getElementById('backstory');
        if (box.hasAttribute('hidden')) return;
        var fig = document.querySelector('.photo'), path = box.querySelector('path');
        var R = box.getBoundingClientRect(), F = fig.getBoundingClientRect();
        var w = R.width, h = R.height, r = 12, gap = 14;
        var cs = getComputedStyle(fig);
        var nx = F.left - R.left - (parseFloat(cs.marginLeft) || 2 * gap) / 2;
        var ny = F.bottom - R.top + (parseFloat(cs.marginBottom) || 2 * gap) / 2;
        // Place the notch in the gap between the last line beside the photo and the first full-width line below it.
        var rects = [];
        box.querySelectorAll('p').forEach(function (p) {
          var rg = document.createRange(); rg.selectNodeContents(p);
          Array.prototype.forEach.call(rg.getClientRects(), function (r) { if (r.width > 1) rects.push(r); });
        });
        // A line that reaches past the photo's left edge has cleared the float: the notch goes just above the first such line.
        var wide = rects.filter(function (r) { return r.bottom > F.top && r.right > F.left - 2; }).sort(function (a, b) { return a.top - b.top; });
        if (wide.length) {
          var t = wide[0].top, pb = F.top;
          rects.forEach(function (r) { if (r.top < t - 1 && r.bottom > pb) pb = r.bottom; });
          // hug the photo column with the same gap as on its left, unless a full-width line is closer than that
          ny = Math.max(F.bottom - R.top, Math.min(F.bottom - R.top + gap, (t + pb) / 2 - R.top));
        }
        var notch = F.right > R.left && F.left < R.right && F.bottom > R.top && F.top < R.bottom && nx > 2 * r && ny < h - 2 * r;
        var d;
        if (notch) {
          d = 'M' + r + ' 0H' + (nx - r) + 'a' + r + ' ' + r + ' 0 0 1 ' + r + ' ' + r +
              'V' + (ny - r) + 'a' + r + ' ' + r + ' 0 0 0 ' + r + ' ' + r +
              'H' + (w - r) + 'a' + r + ' ' + r + ' 0 0 1 ' + r + ' ' + r;
        } else {
          d = 'M' + r + ' 0H' + (w - r) + 'a' + r + ' ' + r + ' 0 0 1 ' + r + ' ' + r;
        }
        d += 'V' + (h - r) + 'a' + r + ' ' + r + ' 0 0 1 ' + (-r) + ' ' + r +
             'H' + r + 'a' + r + ' ' + r + ' 0 0 1 ' + (-r) + ' ' + (-r) +
             'V' + r + 'a' + r + ' ' + r + ' 0 0 1 ' + r + ' ' + (-r) + 'Z';
        path.setAttribute('d', d);
        box.classList.add('has-frame');
      }
      window.addEventListener('resize', frame);
      window.addEventListener('load', frame);
      if (window.ResizeObserver) { var ro = new ResizeObserver(frame); ro.observe(document.getElementById('backstory')); ro.observe(document.querySelector('.photo')); }
      document.getElementById('email-toggle').addEventListener('click', function () { setTimeout(frame, 0); });
    })();
  </script>

    <p>I'm an undergraduate at <a href="https://www.purdue.edu/">Purdue University</a> studying mathematics and statistics, with a minor in computer science. I'm interested in making AI systems safer to use and in understanding why their reasoning fails.</p>

  <div id="backstory" class="backstory" hidden>
  <svg class="backstory-frame" aria-hidden="true" style="position:absolute;inset:-1px;width:calc(100% + 2px);height:calc(100% + 2px);overflow:visible;pointer-events:none"><path fill="none" stroke="currentColor"/></svg>
  <p>I've always been curious. When I was 8 (my lucky number), a friend told me about SimSimi, a chatbot that was a sort of early ChatGPT. I loved talking to it, but I kept wondering how it could mimic human language so well. For a while I assumed people in other countries were typing the replies in disguise. But the answers came too fast and were too family-friendly (I tested that by throwing some bad words at it, of course), so I decided no one was sitting behind a screen.</p>

  <p>The turning point came when I was 16 and ChatGPT took off. It clicked that a chatbot is a whole system built by a whole company. In my last year of high school I dug in, working through Andrew Ng's deep learning specialization on Coursera (shout out to him), and realized it was all math. So I chose to major in math and statistics. In my first year at Purdue, though, I noticed my coursework had little to do with technology, so I added a CS minor in my sophomore year.</p>

  <p>Early ChatGPT was not very good. It sometimes gave me nonsense, and it followed every command I gave it. That made me think that without safeguards, people with bad intentions could use it to their advantage, and it is why I care about protecting these systems.</p>
  </div>

  <p>In Prof. Shu Hu's M2 Lab, I'm first author on two papers under review on imbalanced learning for deepfake detection. Now I'm studying reasoning models that reach a correct answer and then talk themselves out of it. In industry, I've built LLM agents and retrieval systems. I plan to apply to PhD programs.</p>

  <p>(Off the clock, I'm hooked on yogurt bowls with frozen berries and bananas. One is the little icon in your browser tab!)</p>
</div>

<h2>news</h2>
<dl class="news">
  {% for item in site.data.news limit: 10 %}
    <dt>{{ item.date }}</dt>
    <dd>{{ item.text | markdownify | remove: "<p>" | remove: "</p>" }}</dd>
  {% endfor %}
</dl>