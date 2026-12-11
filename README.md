# Kucing-Begal
Apa itu Kucing begal?
:root {
  --ink: #20243a;
  --ink-soft: #555a70;
  --night: #20243a;
  --orange: #ff8d35;
  --gold: #ffd166;
  --cream: #fff9ee;
  --paper: #ffffff;
  --pink: #ffe5df;
  --purple: #e9e5ff;
  --mint: #dff6ed;
  --line: #eee4d6;
  --shadow: 0 14px 35px rgba(32, 36, 58, .09);
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  color: var(--ink);
  background:
    radial-gradient(circle at 5% 8%, rgba(255, 209, 102, .2), transparent 24rem),
    var(--cream);
  font-family: "Trebuchet MS", Arial, sans-serif;
  font-size: 1.02rem;
  line-height: 1.7;
}
a { color: #a84918; font-weight: 800; text-underline-offset: 3px; }
a:hover { color: #7030a2; }
.site-header {
  overflow: hidden;
  position: relative;
  padding: 42px 18px 38px;
  text-align: center;
  color: #fff;
  background: var(--night);
  border-bottom: 6px solid var(--orange);
}
.site-header::before,
.site-header::after {
  content: "✦";
  position: absolute;
  color: var(--gold);
  font-size: 3rem;
  opacity: .8;
}
.site-header::before { left: max(7%, calc(50% - 390px)); top: 28px; transform: rotate(-13deg); }
.site-header::after { right: max(7%, calc(50% - 390px)); bottom: 12px; transform: rotate(15deg); }
.eyebrow {
  margin: 0 0 8px;
  color: #c16a27;
  font-size: .76rem;
  font-weight: 900;
  letter-spacing: .16em;
  text-transform: uppercase;
}
.site-header .eyebrow { color: var(--gold); }
h1, h2, h3, p { overflow-wrap: anywhere; }
.site-header h1 {
  margin: 0;
  font-size: clamp(2.25rem, 7vw, 4.4rem);
  line-height: 1.08;
  letter-spacing: -.04em;
}
.site-header h1 span { color: var(--gold); }
.header-subtitle { margin: 13px 0 0; color: #e2e4f1; font-size: 1.05rem; }
.compact-header { padding: 32px 16px 29px; }
.compact-header h1 { font-size: clamp(2rem, 5vw, 3.2rem); }
nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 9px;
  padding: 14px 12px;
  background: rgba(255,255,255,.83);
  border-bottom: 1px solid var(--line);
}
nav a {
  display: inline-block;
  padding: 8px 13px;
  border: 1px solid transparent;
  border-radius: 999px;
  background: #f6f0e8;
  color: var(--ink);
  font-size: .9rem;
  text-decoration: none;
  transition: transform .16s ease, background .16s ease;
}
nav a:hover { transform: translateY(-2px); background: #ffe8d0; color: var(--ink); }
nav a[aria-current="page"] { background: var(--gold); border-color: #f4b941; }
main { width: min(1060px, calc(100% - 32px)); margin: 28px auto 52px; }
section { margin-bottom: 20px; }
.hero {
  display: grid;
  grid-template-columns: 1.18fr .82fr;
  align-items: center;
  gap: 24px;
  min-height: 340px;
  padding: clamp(22px, 5vw, 48px);
  border: 1px solid #f5d4ad;
  border-radius: 28px;
  background: linear-gradient(135deg, #fff 0%, #fff0dc 100%);
  box-shadow: var(--shadow);
}
.hero h2 { max-width: 620px; margin: 10px 0 12px; font-size: clamp(1.8rem, 4vw, 3.2rem); line-height: 1.12; letter-spacing: -.035em; }
.hero p { color: var(--ink-soft); }
.pill, .case-tag, .case-number {
  display: inline-block;
  border-radius: 999px;
  font-size: .72rem;
  font-weight: 900;
  letter-spacing: .1em;
}
.pill { padding: 5px 10px; background: var(--gold); color: var(--ink); }
.button-link {
  display: inline-block;
  margin-top: 8px;
  padding: 11px 17px;
  border-radius: 13px;
  background: var(--ink);
  color: #fff;
  text-decoration: none;
  box-shadow: 0 5px 0 #111426;
  transition: transform .15s ease, box-shadow .15s ease;
}
.button-link:hover { color: var(--ink); background: var(--gold); transform: translateY(2px); box-shadow: 0 3px 0 #d59d2e; }
.hero-cat {
  position: relative;
  display: grid;
  place-items: center;
  min-height: 245px;
  border-radius: 24px;
  background: radial-gradient(circle at 50% 35%, #ffe0ac, #ffb05f 67%, #f58a38 100%);
  overflow: hidden;
}
.cat-face { font-size: clamp(8rem, 17vw, 12rem); filter: drop-shadow(0 10px 0 rgba(92, 45, 20, .08)); }
.spark { position: absolute; color: #fff8e5; font-size: 2rem; }
.spark-one { top: 22px; left: 25px; }
.spark-two { bottom: 22px; right: 29px; }
.hero-stamp { position: absolute; right: 17px; top: 15px; padding: 8px 10px; border: 2px dashed var(--ink); border-radius: 50%; background: var(--gold); font-size: .63rem; font-weight: 1000; line-height: 1.2; text-align: center; transform: rotate(9deg); }
.notice { padding: 16px 19px; border-left: 5px solid var(--orange); border-radius: 12px; background: #fff0dc; color: #5b3d2b; }
.warning-notice { background: #fff0ed; border-left-color: #ed5a50; }
.section-heading { margin: 35px 0 17px; text-align: center; }
.section-heading h2 { margin: 0; font-size: clamp(1.55rem, 3.5vw, 2.2rem); line-height: 1.2; }
.section-heading p { margin-top: 5px; color: var(--ink-soft); }
.align-left { text-align: left; margin: 0 0 16px; }
.card-grid, .cat-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 17px; }
.info-card, .cat-card, main > section:not(.hero):not(.quote-panel):not(.story-hero):not(.peace-panel), .check-section {
  padding: 22px;
  border: 1px solid var(--line);
  border-radius: 20px;
  background: var(--paper);
  box-shadow: 0 8px 25px rgba(32, 36, 58, .045);
}
.info-card { min-height: 245px; }
.card-icon { display: grid; place-items: center; width: 52px; height: 52px; margin-bottom: 12px; border-radius: 16px; background: var(--mint); font-size: 1.75rem; }
.info-card:nth-child(2) .card-icon { background: #ffe3cf; }
.info-card:nth-child(3) .card-icon { background: var(--pink); }
.info-card h3 { margin: 0 0 6px; }
.info-card p { margin: 0 0 12px; color: var(--ink-soft); }
.quote-panel { padding: 24px; border-radius: 22px; background: var(--purple); text-align: center; }
.quote-mark { margin: 0 0 4px; font-size: clamp(1.8rem, 4vw, 2.8rem); font-weight: 900; line-height: 1.2; }
.quote-panel > p:not(.quote-mark) { margin: 6px 0; }
.quote-panel span { color: #5c587c; font-size: .9rem; }
.page-intro { margin: 0 0 22px; padding: 0 3px; color: var(--ink-soft); }
.cat-card { padding: 20px; }
.cat-art { display: grid; place-items: center; height: 135px; margin: -2px 0 15px; border-radius: 16px; background: #ffe7c6; font-size: 5rem; }
.cat-card:nth-child(3n + 2) .cat-art { background: #e9e5ff; }
.cat-card:nth-child(3n) .cat-art { background: #dff6ed; }
.case-number { margin-bottom: 5px; color: #a84918; font-size: .66rem; }
.cat-card h2 { margin: 2px 0 9px; font-size: 1.22rem; line-height: 1.25; }
.cat-card p { color: var(--ink-soft); font-size: .94rem; }
.action-button { width: 100%; padding: 10px 12px; border: 0; border-radius: 11px; background: var(--ink); color: white; font: inherit; font-size: .9rem; font-weight: 800; cursor: pointer; }
.action-button:hover { background: #4f5273; }
.action-button:focus-visible, a:focus-visible, summary:focus-visible, input:focus-visible { outline: 3px solid var(--orange); outline-offset: 3px; }
.cat-statement { margin-bottom: 0; color: #8b3f16 !important; font-weight: 800; }
.intro-band { padding: 24px; border-radius: 22px; background: var(--mint); }
.intro-band h2 { margin: 0 0 6px; font-size: 1.65rem; }
.intro-band p { margin: 0; color: #3c5b52; }
.modu-list { display: grid; gap: 14px; margin: 19px 0; }
.modus-item { display: grid; grid-template-columns: 76px 1fr; gap: 17px; padding: 20px; border: 1px solid var(--line); border-radius: 18px; background: #fff; box-shadow: 0 7px 20px rgba(32,36,58,.04); }
.modus-icon { display: grid; place-items: center; width: 76px; height: 76px; border-radius: 20px; background: #ffe7c6; font-size: 2.3rem; }
.modus-item:nth-child(even) .modus-icon { background: var(--purple); }
.modus-item h2 { margin: 1px 0 5px; font-size: 1.25rem; }
.modus-item p { margin: 5px 0; color: var(--ink-soft); }
.case-tag { color: #a84918; }
.modus-item .evidence { font-size: .9rem; }
.center-action { text-align: center; margin: 24px 0; }
.check-section { padding: 24px; }
.check-row { display: flex; gap: 12px; align-items: flex-start; padding: 12px 6px; border-top: 1px solid #f1eadf; cursor: pointer; }
.check-row input { width: 19px; height: 19px; margin-top: 5px; accent-color: #d86e23; flex: 0 0 auto; }
.check-row:has(input:checked) { color: #637467; }
.check-note { color: #77798a; font-size: .82rem; }
details { padding: 13px 0; border-bottom: 1px solid var(--line); }
details:last-child { border-bottom: 0; }
summary { color: var(--ink); font-weight: 800; cursor: pointer; }
details p { margin-bottom: 2px; color: var(--ink-soft); }
.peace-panel { display: flex; align-items: center; gap: 18px; padding: 23px; border: 1px solid #d2e9dc; border-radius: 20px; background: #e8f8ee; }
.peace-icon { font-size: 2.8rem; white-space: nowrap; }
.peace-panel h2 { margin: 0 0 5px; }
.peace-panel p { margin: 0; color: #3d6551; }
.story-hero { display: grid; grid-template-columns: .7fr 1.3fr; gap: 24px; align-items: center; padding: 27px; border: 1px solid #e0dafa; border-radius: 24px; background: linear-gradient(135deg, #f2eeff, #fff); }
.story-art { display: grid; place-items: center; min-height: 220px; border-radius: 18px; background: var(--gold); font-size: clamp(5rem, 12vw, 8rem); }
.story-hero h2 { margin: 11px 0; font-size: 1.8rem; line-height: 1.2; }
.story-hero p { color: var(--ink-soft); }
.rules-list { padding-left: 25px; }
.rules-list li { padding: 8px 0 8px 5px; border-bottom: 1px dashed var(--line); }
.rules-list li:last-child { border-bottom: 0; }
.story-quote { margin: 20px 0; background: #ffe7c6; }
.story-quote .quote-mark { font-size: clamp(1.5rem, 4vw, 2.25rem); }
footer { padding: 23px 16px; text-align: center; background: var(--night); color: #e2e4f1; font-size: .86rem; }
footer p { margin: 0; }

@media (max-width: 780px) {
  .hero { grid-template-columns: 1fr; }
  .hero-cat { min-height: 210px; }
  .card-grid, .cat-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .story-hero { grid-template-columns: 1fr; }
  .story-art { min-height: 170px; }
}
@media (max-width: 520px) {
  body { font-size: .98rem; }
  .site-header { padding: 34px 15px 29px; }
  nav { gap: 7px; }
  nav a { padding: 7px 10px; font-size: .82rem; }
  main { width: min(100% - 22px, 1060px); margin-top: 18px; }
  .hero { padding: 22px; border-radius: 20px; }
  .hero-cat { min-height: 190px; }
  .card-grid, .cat-grid { grid-template-columns: 1fr; }
  .info-card { min-height: auto; }
  .modus-item { grid-template-columns: 54px 1fr; gap: 12px; padding: 15px; }
  .modus-icon { width: 54px; height: 54px; border-radius: 15px; font-size: 1.8rem; }
  .peace-panel { align-items: flex-start; gap: 12px; }
  .peace-icon { font-size: 2.2rem; }
  .info-card, .cat-card, main > section:not(.hero):not(.quote-panel):not(.story-hero):not(.peace-panel), .check-section { padding: 18px; }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after { transition: none !important; }
}
