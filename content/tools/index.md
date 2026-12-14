---
title: "Tools"
layout: "simple"
description: "Some apps for daily drivers, others for occasional utility"
---

Some daily drivers, others for occasional utility

<style>
/* setup photo: 2025 / 2026 toggle, a front / side sub-toggle for 2026, and
   click-to-enlarge. State (data-year / data-view) lives on .setup-frame, since
   the frame is lifted into a <dialog> while enlarged; the figure mirrors it for
   the caption. */
.setup { width: 50%; margin: 2rem 0; }
@media (max-width: 640px) { .setup { width: 100%; } }
/* the slot keeps the photo's place on the page while the frame is enlarged */
.setup-slot {
  aspect-ratio: 4 / 3;
  border-radius: 8px;
  background: rgb(var(--color-neutral-200));
}
.dark .setup-slot { background: rgb(var(--color-neutral-800)); }
.setup-frame {
  position: relative;
  display: grid;
  width: 100%;
  height: 100%;
  border-radius: 8px;
  overflow: hidden;
  cursor: zoom-in;
  transform-origin: 0 0;
  -webkit-tap-highlight-color: transparent;
}
.setup-frame img {
  grid-area: 1 / 1;
  width: 100%;
  height: 100%;
  max-width: none;
  object-fit: cover;
  margin: 0 !important;
  border-radius: 0;
  opacity: 0;
  transform: scale(1.02);
  transition: opacity 450ms ease, transform 700ms cubic-bezier(.2, .7, .2, 1);
}
.setup-frame[data-year="2025"] img[data-shot="2025"],
.setup-frame[data-year="2026"][data-view="front"] img[data-shot="2026-front"],
.setup-frame[data-year="2026"][data-view="side"] img[data-shot="2026-side"] {
  opacity: 1;
  transform: scale(1);
}
/* frosted segmented controls floating over the photo */
.setup-toggle,
.setup-zoom {
  position: absolute;
  background: rgba(15, 23, 42, 0.42);
  -webkit-backdrop-filter: blur(12px) saturate(1.4);
  backdrop-filter: blur(12px) saturate(1.4);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.12), 0 4px 16px rgba(0, 0, 0, 0.18);
  border-radius: 999px;
}
.setup-toggle {
  left: 50%;
  transform: translateX(-50%);
  display: grid;
  grid-template-columns: 1fr 1fr;
  padding: 3px;
  cursor: default;
}
/* year sits at the bottom; front / side sits up top on the blank wall so it
   never covers the desk */
.setup-toggle--year { bottom: 0.75rem; }
.setup-toggle--view { top: 0.75rem; }
.setup-thumb {
  position: absolute;
  top: 3px;
  bottom: 3px;
  left: 3px;
  width: calc(50% - 3px);
  border-radius: 999px;
  background: #fff;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  transition: transform 320ms cubic-bezier(.3, .7, .2, 1);
}
.setup-frame[data-year="2026"] .setup-toggle--year .setup-thumb,
.setup-frame[data-view="side"] .setup-toggle--view .setup-thumb { transform: translateX(100%); }
.setup-toggle button {
  position: relative;
  z-index: 1;
  padding: 0.3em 0.95em;
  border: 0;
  border-radius: 999px;
  background: none;
  font: inherit;
  font-size: 0.75rem;
  font-weight: 600;
  line-height: 1.5;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.01em;
  color: rgba(255, 255, 255, 0.85);
  cursor: pointer;
  transition: color 320ms ease;
}
.setup-toggle button[aria-pressed="true"] { color: rgb(var(--color-neutral-900)); }
.setup-toggle button:focus-visible,
.setup-zoom:focus-visible { outline: 2px solid rgb(var(--color-primary-400)); outline-offset: 2px; }
/* the sub-toggle is a size down and only exists while 2026 is showing */
.setup-toggle--view {
  transition: opacity 260ms ease, transform 320ms cubic-bezier(.3, .7, .2, 1), visibility 0s;
}
.setup-toggle--view button { padding: 0.2em 0.85em; font-size: 0.68rem; }
.setup-frame[data-year="2025"] .setup-toggle--view {
  opacity: 0;
  visibility: hidden;
  transform: translateX(-50%) translateY(-0.5rem) scale(0.92);
  transition: opacity 200ms ease, transform 260ms ease, visibility 0s linear 260ms;
}
/* corner button: enlarge, or close while enlarged. Clicking the photo does the
   same; this is the visible hint and the keyboard route. */
.setup-zoom {
  top: 0.75rem;
  right: 0.75rem;
  display: grid;
  place-items: center;
  width: 1.75rem;
  height: 1.75rem;
  padding: 0;
  border: 0;
  color: rgba(255, 255, 255, 0.9);
  cursor: pointer;
  opacity: 0;
  transition: opacity 200ms ease;
}
.setup-frame:hover .setup-zoom,
.setup-zoom:focus-visible,
.setup-lightbox .setup-zoom { opacity: 1; }
@media (hover: none) { .setup-zoom { opacity: 1; } }
.setup-zoom svg { width: 0.85rem; height: 0.85rem; }
.setup-zoom .setup-zoom-min,
.setup-lightbox .setup-zoom .setup-zoom-max { display: none; }
.setup-lightbox .setup-zoom .setup-zoom-min { display: inline; }
@media (max-width: 640px) {
  .setup-toggle--year { bottom: 0.5rem; }
  .setup-toggle--view, .setup-zoom { top: 0.5rem; }
  .setup-zoom { right: 0.5rem; }
}
/* enlarged: the frame sits centred in a full-screen <dialog> */
.setup-lightbox {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  max-width: none;
  max-height: none;
  margin: 0;
  padding: 0;
  border: 0;
  outline: none;
  overflow: hidden;
  background: rgba(2, 6, 23, 0);
  transition: background-color 320ms ease;
  cursor: zoom-out;
}
.setup-lightbox[open] { display: grid; place-items: center; }
.setup-lightbox.is-open { background: rgba(2, 6, 23, 0.9); }
.setup-lightbox::backdrop { background: transparent; }
.setup-lightbox .setup-frame {
  width: min(94vw, calc((100vh - 3rem) * 4 / 3));
  width: min(94vw, calc((100dvh - 3rem) * 4 / 3));
  height: auto;
  aspect-ratio: 4 / 3;
  cursor: zoom-out;
  box-shadow: 0 24px 80px rgba(0, 0, 0, 0.5);
}
@media (min-width: 641px) {
  .setup-lightbox .setup-frame { border-radius: 12px; }
  .setup-lightbox .setup-toggle--year { bottom: 1.25rem; }
  .setup-lightbox .setup-toggle--view,
  .setup-lightbox .setup-zoom { top: 1.25rem; }
  .setup-lightbox .setup-zoom { right: 1.25rem; width: 2rem; height: 2rem; }
  .setup-lightbox .setup-toggle button { font-size: 0.85rem; }
  .setup-lightbox .setup-toggle--view button { font-size: 0.78rem; }
}
.setup figcaption {
  display: grid;
  margin-top: 0.6rem;
  font-size: 0.75em;
  text-align: center;
  color: rgb(var(--color-neutral-500));
}
.dark .setup figcaption { color: rgb(var(--color-neutral-400)); }
.setup figcaption span {
  grid-area: 1 / 1;
  opacity: 0;
  transition: opacity 300ms ease;
}
.setup[data-year="2025"] figcaption [data-year="2025"],
.setup[data-year="2026"] figcaption [data-year="2026"] { opacity: 1; }
@media (prefers-reduced-motion: reduce) {
  .setup *, .setup-frame, .setup-frame *, .setup-lightbox { transition: none !important; }
  .setup-frame img { transform: none !important; }
  .setup-toggle--view { transform: translateX(-50%) !important; }
}

/* hover-to-reveal emoji + tooltip bubble */
.emoji-tip {
  position: relative;
  display: inline-block;
  cursor: help;
  outline: none;
}
/* resting state is full colour; the shared .pulse-egg driver in
   layouts/_partials/extend-footer.html flashes it to greyscale */
.emoji-tip-face {
  display: inline-block;
}
/* !important so a hover always beats an in-flight pulse */
.emoji-tip:hover .emoji-tip-face,
.emoji-tip:focus .emoji-tip-face,
.emoji-tip:focus-within .emoji-tip-face {
  filter: grayscale(0) !important;
  opacity: 1 !important;
  transform: scale(1.2);
}

.emoji-tip::after {
  content: attr(data-tip);
  position: absolute;
  bottom: calc(100% + 0.6em);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  width: max-content;
  max-width: min(20rem, 68vw);
  background: rgba(24, 24, 27, 0.95);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 400;
  line-height: 1.45;
  text-align: center;
  padding: 0.6em 0.85em;
  border-radius: 0.7em;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.18);
  opacity: 0;
  pointer-events: none;
  transition: opacity 160ms ease, transform 160ms ease;
  z-index: 30;
}
.emoji-tip::before {
  content: "";
  position: absolute;
  bottom: calc(100% + 0.2em);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  border: 5px solid transparent;
  border-top-color: rgba(24, 24, 27, 0.95);
  opacity: 0;
  pointer-events: none;
  transition: opacity 160ms ease, transform 160ms ease;
  z-index: 30;
}
.emoji-tip:hover::after,
.emoji-tip:focus::after,
.emoji-tip:focus-within::after,
.emoji-tip:hover::before,
.emoji-tip:focus::before,
.emoji-tip:focus-within::before {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
</style>

<figure class="setup" data-year="2026" data-view="front">
  <div class="setup-slot">
    <div class="setup-frame" data-year="2026" data-view="front">
      <img data-shot="2025" src="setup-2025.jpeg" srcset="setup-2025.jpeg 1200w, setup-2025-2x.jpeg 2400w" sizes="(max-width: 640px) 100vw, 520px" width="1200" height="900" decoding="async" aria-hidden="true" alt="Desk setup in 2025: white standing desk beside a window at night, ultrawide monitor with a light bar, Mac mini, and a wood-trim keyboard">
      <img data-shot="2026-front" src="setup-2026-front.jpeg" srcset="setup-2026-front.jpeg 1200w, setup-2026-front-2x.jpeg 2400w" sizes="(max-width: 640px) 100vw, 520px" width="1200" height="900" decoding="async" alt="Desk setup in 2026, from the front: curved ultrawide monitor with a light bar and webcam, warm bias lighting, soundbar, wood-trim keyboard on a felt mat, and a vertical laptop stand">
      <img data-shot="2026-side" src="setup-2026-side.jpeg" srcset="setup-2026-side.jpeg 1200w, setup-2026-side-2x.jpeg 2400w" sizes="(max-width: 640px) 100vw, 520px" width="1200" height="900" decoding="async" aria-hidden="true" alt="Desk setup in 2026, from the side: the same desk at an angle, showing the walnut standing desk top and black frame">
      <div class="setup-toggle setup-toggle--view" role="group" aria-label="2026 angle">
        <span class="setup-thumb" aria-hidden="true"></span>
        <button type="button" data-view="front" aria-pressed="true">front</button>
        <button type="button" data-view="side" aria-pressed="false">side</button>
      </div>
      <div class="setup-toggle setup-toggle--year" role="group" aria-label="Setup year">
        <span class="setup-thumb" aria-hidden="true"></span>
        <button type="button" data-year="2025" aria-pressed="false">2025</button>
        <button type="button" data-year="2026" aria-pressed="true">2026</button>
      </div>
      <button type="button" class="setup-zoom" aria-label="Enlarge photo" title="Enlarge">
        <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path class="setup-zoom-max" d="M9.75 2.5h3.75v3.75M13.5 2.5 9.25 6.75M6.25 13.5H2.5V9.75M2.5 13.5l4.25-4.25"/>
          <path class="setup-zoom-min" d="M13.25 6.5H9.5V2.75M9.5 6.5l4-4M2.75 9.5H6.5v3.75M6.5 9.5l-4 4"/>
        </svg>
      </button>
    </div>
  </div>
  <figcaption>
    <span data-year="2025">during grad school</span>
    <span data-year="2026">current setup</span>
  </figcaption>
</figure>

<script>
(function () {
  var fig = document.querySelector(".setup");
  if (!fig) return;
  var slot = fig.querySelector(".setup-slot");
  var frame = fig.querySelector(".setup-frame");
  var zoomBtn = frame.querySelector(".setup-zoom");
  var SHOTS = [["2025", null], ["2026", "front"], ["2026", "side"]];
  var box = null;          // the <dialog>, made the first time the photo is enlarged
  var zoomed = false;
  var closing = false;
  var returnFocus = false; // put focus back on the corner button after closing
  function show(year, view) {
    [fig, frame].forEach(function (el) {
      if (year) el.setAttribute("data-year", year);
      if (view) el.setAttribute("data-view", view);
    });
    year = frame.getAttribute("data-year");
    view = frame.getAttribute("data-view");
    var shot = year === "2026" ? "2026-" + view : year;
    frame.querySelectorAll("img[data-shot]").forEach(function (img) {
      var on = img.getAttribute("data-shot") === shot;
      if (on) img.removeAttribute("aria-hidden");
      else img.setAttribute("aria-hidden", "true");
      // enlarged, the shot on screen may need the 2400px file; the browser picks
      if (on && zoomed) img.sizes = "100vw";
    });
    frame.querySelectorAll(".setup-toggle button").forEach(function (b) {
      var on = b.hasAttribute("data-year") ? b.getAttribute("data-year") === year : b.getAttribute("data-view") === view;
      b.setAttribute("aria-pressed", on ? "true" : "false");
    });
    // 2025 hides front / side: don't leave keyboard focus on a hidden button
    var active = document.activeElement;
    if (year === "2025" && active && active.closest && active.closest(".setup-toggle--view")) {
      (zoomed ? box : frame.querySelector('button[data-year="2025"]')).focus({ preventScroll: true });
    }
  }
  function step(dir) {
    var i = frame.getAttribute("data-year") === "2025" ? 0 : frame.getAttribute("data-view") === "front" ? 1 : 2;
    var next = SHOTS[(i + dir + SHOTS.length) % SHOTS.length];
    show(next[0], next[1]);
  }
  // Slide the frame between two on-screen boxes. It is laid out at `to` when
  // growing and at `from` when shrinking; the transform covers the difference.
  function fly(from, to, growing, done) {
    var still = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    if (still || !frame.animate) return done && done();
    var at = growing ? to : from;
    var other = growing ? from : to;
    var t = "translate(" + (other.left - at.left) + "px," + (other.top - at.top) + "px) scale(" + (other.width / at.width) + "," + (other.height / at.height) + ")";
    var anim = frame.animate(growing ? [{ transform: t }, { transform: "none" }] : [{ transform: "none" }, { transform: t }], { duration: 340, easing: "cubic-bezier(.2, .8, .2, 1)", fill: growing ? "none" : "forwards" });
    if (done) anim.onfinish = done;
  }
  function lockScroll(on) {
    var root = document.documentElement;
    var gap = window.innerWidth - root.clientWidth;
    root.style.overflow = on ? "hidden" : "";
    root.style.paddingRight = on && gap > 0 ? gap + "px" : "";
  }
  function label() {
    zoomBtn.setAttribute("aria-label", zoomed ? "Close enlarged photo" : "Enlarge photo");
    zoomBtn.setAttribute("title", zoomed ? "Close (Esc)" : "Enlarge");
  }
  function makeBox() {
    var d = document.createElement("dialog");
    d.className = "setup-lightbox";
    d.setAttribute("aria-label", "Desk setup photo, enlarged");
    d.tabIndex = -1;
    // Escape arrives as "cancel": run the animated close instead of an abrupt one
    d.addEventListener("cancel", function (e) { e.preventDefault(); close(); });
    // if the browser closes the dialog on its own, still put everything back
    d.addEventListener("close", settle);
    d.addEventListener("click", function (e) { if (e.target === d) close(); });
    document.body.appendChild(d);
    return d;
  }
  // while enlarged, the arrow keys step through the three shots
  document.addEventListener("keydown", function (e) {
    if (!zoomed || e.altKey || e.ctrlKey || e.metaKey) return;
    if (e.key === "ArrowRight") step(1);
    else if (e.key === "ArrowLeft") step(-1);
  });
  function open() {
    if (zoomed) return;
    if (!box) box = makeBox();
    if (!box.showModal) return;
    var from = frame.getBoundingClientRect();
    lockScroll(true);
    box.showModal();
    box.appendChild(frame);
    zoomed = true;
    label();
    show();
    var to = frame.getBoundingClientRect();
    box.classList.add("is-open");
    fly(from, to, true);
    if (returnFocus) zoomBtn.focus({ preventScroll: true });
  }
  function close() {
    if (!zoomed || closing) return;
    closing = true;
    box.classList.remove("is-open");
    fly(frame.getBoundingClientRect(), slot.getBoundingClientRect(), false, settle);
  }
  function settle() {
    if (!zoomed) return;
    zoomed = false;
    closing = false;
    if (frame.getAnimations) frame.getAnimations().forEach(function (a) { a.cancel(); });
    slot.appendChild(frame);
    box.classList.remove("is-open");
    if (box.open) box.close();
    lockScroll(false);
    label();
    if (returnFocus) zoomBtn.focus({ preventScroll: true });
  }
  frame.addEventListener("click", function (e) {
    var btn = e.target.closest("button");
    if (btn && btn !== zoomBtn) {
      show(btn.getAttribute("data-year"), btn.getAttribute("data-view"));
    } else if (btn || !e.target.closest(".setup-toggle")) {
      // the corner button, or the photo itself: enlarge, or close if enlarged.
      // detail is 0 when a button is pressed from the keyboard
      returnFocus = !!btn && e.detail === 0;
      if (zoomed) close();
      else open();
    }
  });
})();
</script>

I like to think these are the best picks given price + value + competition

I've spent a lot of time (much better spent elsewhere) on my picks here

Pieced together from running myself + reddit + [this](https://docs.google.com/spreadsheets/d/1mPuOq3x0SMjmcrrjNpbMqb_ThRc9S51LPD-lnd9ArY4/edit?gid=849549547#gid=849549547)

Check out [this](#subs) to see what I pay for

## Workflow

- [Helium](https://helium.computer) (browser)
  - Optimized for <span role="img" aria-label="macOS" title="macOS">{{< icon "apple" >}}</span> + <img src="chrome.svg" alt="Chrome" title="Chrome" width="48" height="48" style="height:1em;width:1em;vertical-align:-0.1em;margin:0 0.1em;display:inline;"> extensions
  - tried [Orion](https://orionbrowser.com) (WebKit-based but buggy ext support)
  - and before that: [Zen](https://zen-browser.app) (Gecko-based but mem heavy)
- [Shortwave](https://shortwave.com) (smart email, just on iOS)
- [Fantastical](https://flexibits.com/fantastical) (calendar)
- [Todoist](https://todoist.com) (todo list, syncs with \^)
- [Obsidian](https://obsidian.md) (`.md` based editor)
  - look at my [.obsidian](https://github.com/hdadhich01/.obsidian) (similar to dotfiles)
- [Buffer](https://samirpatil2000.github.io/products/buffer/) (clipboard manager)
- [WARP](https://1.1.1.1) (privacy for public wifi)
- [Anarlog](https://github.com/fastrepl/anarlog) (meeting notes; [Granola](https://granola.ai) alt)
- [Scira](https://scira.ai) (deep web search agent)

## Dev

- [Orca](https://orca.dev) ([ADE](https://nimbalyst.com/blog/what-is-an-agentic-development-environment/))
  - used [cmux](https://cmux.com/) before (more of a terminal multiplexer GUI)
  - and good old terminal or VSCode extensions for CC/Codex
- [OrbStack](https://orbstack.dev) (quick VMs/docker)
- [Zed](https://zed.dev) (plain IDE; granular edits ig)
- [Tower](https://www.git-tower.com) (git history GUI; looks cool let me larp)
- [WakaTime](https://wakatime.com) (time tracking; [me](https://wakatime.com/hdadhich01))

## Lifestyle

- [Apple Music](https://music.apple.com) (<span class="emoji-tip" tabindex="0" role="button" aria-label="UI > spotify, algo ≈ spotify" data-tip="UI > spotify, algo ≈ spotify"><span class="emoji-tip-face pulse-egg" data-pulse="desaturate">🫩</span></span>)
- [Origin](https://useorigin.com) (finances dash)
- Health
  - [Hevy](https://www.hevyapp.com) (lifting tracker)
  - [Strava](https://www.strava.com) (cardio tracker)
  - [SuppCo](https://supp.co) (supplement recs)
  - [Yuka](https://yuka.io) (food/cosmetics ratings)
  - [Contura](https://apps.apple.com/us/app/contura-body-measurements/id6749202389) (measurements)
  - data from above → claude → insights
- Transport
  - [Transit](https://transit.app) (public transit ETAs)
  - [GasBuddy](https://www.gasbuddy.com) (gas prices)
  - [SpotAngels](https://www.spotangels.com) (street parking finder)
  - [SpotHero](https://spothero.com) (big city cheap parking)
  - [Empower](https://apps.apple.com/us/app/empower-your-ride-your-way/id1454849875) (cheap uber/lyft)
  - [seats.aero](https://seats.aero) (cheap flights; use MCP)

## Miscellaneous

unnecessary; \*super worth imo

- \*[Swish](https://highlyopinionated.co/swish) (window tiling)
- \*[Hand Mirror](https://handmirror.app) (webcam peek)
- \*[CleanShot X](https://cleanshot.com) (screenshot tool)
- \*[Emoogle](https://www.emoogle.org) (emoji picker)
- [Keka](https://www.keka.io) (archive/compression)
- [Numi](https://numi.app) (NLP calculator)
- [ColorSlurp](https://colorslurp.com) (color picker)
- [Phoenix Slides](https://blyt.net/phxslides/) (SD card viewer)
- [Amphetamine](https://apps.apple.com/us/app/amphetamine/id937984704) (`caffeinate` GUI)
- [CleanMyKeyboard](https://apps.apple.com/us/app/cleanmykeyboard/id6468120888) (disable keyboard)
- [Mos](https://mos.caldis.me) (mouse configurator)
- [Pearcleaner](https://pearcleaner.com) (filesys janitor)
- [Remote Mouse](https://www.remotemouse.net/) (control mouse from phone)

## Digital Subs {#subs}

I freemaxx except these:

Recurring:
- [Apple Music](https://music.apple.com) ($7/m; use .edu)
- [Amazon Prime](https://www.amazon.com/amazonprime) ($8/m; use .edu)
- [Origin](https://useorigin.com) ($1/y; use limited promo & insta-cancel)
- [Scira Pro](https://scira.ai) ($5/m; use `SCIRASTUD`)
- [Claude Pro/Max](https://claude.ai) ($20-100/m)
- [x.com](https://x.com) ($8/m)

Once:
- [Swish](https://highlyopinionated.co/swish) ($10/life; email for student promo)
- [CleanShot X](https://cleanshot.com) ($20/life; use edu email)

[Tower](https://www.git-tower.com) free through [GitHub Student](https://education.github.com/pack)
