// ==UserScript==
// @name         AO3 学术文献界面（知网风格）
// @namespace    local.ao3.academic.skin
// @version      0.14.0
// @description  ૮・ﻌ・ა  ฅ^•ﻌ•^ฅ
// @match        https://archiveofourown.org/*
// @match        https://www.archiveofourown.org/*
// @run-at       document-start
// @grant        none
// ==/UserScript==
(() => {
  'use strict';
  // v0.7: prevent a flash of native styling on ordinary result-page navigation.
  // The guard never navigates, fetches data, or alters a challenge page.
  const isSidebar = window.self !== window.top;
  let skinEnabled = true;
  try { skinEnabled = localStorage.getItem('ao3.academic.skin.off') !== '1'; } catch (_) {}
  const listRoute = /^\/works(?:\/search)?\/?$/.test(location.pathname) || /^\/tags\/[^/]+\/works\/?$/.test(location.pathname);
  let paintGuard = null, guardTimer = null, guardObserver = null;
  const challengePresent = () => !!document.querySelector('#challenge-form, #cf-challenge-running, #cf-challenge, #challenge-stage, #challenge-platform, .cf-challenge') || /shields are up|just a moment|attention required/i.test(document.title || '') || Array.from(document.querySelectorAll('h1,h2')).some(h => /^shields are up!?$/i.test(h.textContent.trim()));
  function releasePaintGuard() {
    if (guardTimer !== null) clearTimeout(guardTimer);
    guardObserver?.disconnect();
    paintGuard?.remove();
    paintGuard = null;
  }
  function installPaintGuard() {
    if (!skinEnabled || isSidebar || !listRoute || challengePresent()) return;
    const root = document.documentElement;
    if (!root || paintGuard) return;
    paintGuard = document.createElement('style');
    paintGuard.id = 'ac-first-paint-guard';
    // Only ordinary AO3 wrappers qualify; the guard leaves challenge markup alone.
    paintGuard.textContent = `html:has(#outer #header h1.heading):not(:has(#challenge-form, #cf-challenge-running, #cf-challenge, #challenge-stage, #challenge-platform, .cf-challenge)) #outer { visibility:hidden !important; }`;
    (document.head || root).append(paintGuard);
    // Fail open even if a page stalls or the skin cannot initialise.
    guardTimer = setTimeout(releasePaintGuard, 3500);
    guardObserver = new MutationObserver(() => { if (challengePresent()) releasePaintGuard(); });
    guardObserver.observe(root, {childList:true,subtree:true,characterData:true});
  }
  if (document.documentElement) installPaintGuard();
  else if (skinEnabled && !isSidebar && listRoute) {
    const rootObserver = new MutationObserver(() => {
      if (document.documentElement) { rootObserver.disconnect(); installPaintGuard(); }
    });
    rootObserver.observe(document,{childList:true});
    setTimeout(() => rootObserver.disconnect(),3500);
  }
  function applySkin() {
  const $ = (s, root = document) => root.querySelector(s);
  const $$ = (s, root = document) => Array.from(root.querySelectorAll(s));
  const txt = e => e ? e.textContent.trim().replace(/\s+/g, ' ') : '';
  function el(tag, cls, text) {
    const e = document.createElement(tag);
    if (cls) e.className = cls;
    if (text !== undefined) e.textContent = text;
    return e;
  }
  // Only duplicate ordinary hyperlinks; never duplicate forms or IDs.
  function link(a) {
    const n = el('a', '', txt(a));
    n.href = a.getAttribute('href');
    if (a.title) n.title = a.title;
    return n;
  }
  // The sidebar embeds AO3's own search form, without a second skin or toggle.
  if (window.self !== window.top && new URLSearchParams(location.search).has('ac_sidebar')) return;
  // Never restyle or interact with an access challenge.
  if ($('#challenge-form, #cf-challenge-running, #cf-challenge, #challenge-stage') || /^(shields are up!?|just a moment[.!…]*|attention required!?)$/i.test(document.title.trim()) || $$('h1,h2').some(h => /^shields are up!?$/i.test(txt(h)))) return;
  const main = $('#main'), header = $('#header');
  if (!main || !header || $('#academic-style')) return;
  const key = 'ao3.academic.skin.off';
  let off = false;
  try { off = localStorage.getItem(key) === '1'; } catch (_) {}
  const toggle = el('button', 'ac-toggle', off ? '学术外观：关' : '学术外观：开');
  toggle.type = 'button';
  toggle.addEventListener('click', () => {
    try { localStorage.setItem(key, off ? '0' : '1'); location.reload(); }
    catch (_) { alert('浏览器阻止了本地设置；请通过 Tampermonkey 开关脚本。'); }
  });
  // Keep the switch usable even if the theme is disabled.
  Object.assign(toggle.style, {position:'fixed',right:'12px',bottom:'12px',zIndex:'9999',font:'12px Arial,sans-serif',background:'#fff',color:'#1556a6',border:'1px solid #b7c8dd',borderRadius:'3px',padding:'6px 10px',cursor:'pointer'});
  document.body.append(toggle);
  if (off) return;
  const style = el('style'); style.id = 'academic-style';
  style.textContent = `
  html.academic {background:#f6f7f9!important; color-scheme:light;}
  html.academic body, html.academic #outer, html.academic #inner {background:#f6f7f9!important;color:#333!important;font-family:Arial,"Microsoft YaHei","PingFang SC",sans-serif;}
  html.academic #header {background:#fff!important;border-top:4px solid #0756df;box-shadow:0 1px 4px #0001;}
  html.academic #header h1.heading {margin:0!important;padding:15px 24px!important;float:none!important;font-size:23px!important;line-height:1.3;}
  html.academic #header h1.heading a {color:#164f9a!important;text-decoration:none!important;}
  html.academic #header h1.heading .logo {max-height:32px;width:auto;vertical-align:middle;}
  html.academic #header .primary {background:#1764dc!important;box-shadow:none!important;border:0!important;padding:4px max(12px,calc((100% - 1250px)/2))!important;}
  html.academic #header .primary > li > a,html.academic #header .primary > li > .menu > li > a {color:white;}
  html.academic #header .primary > li > a:hover,html.academic #header .primary > li > a:focus {background:#084ebc!important;color:white!important;}
  html.academic #header .menu {background:white!important;border:1px solid #cdd7e6;box-shadow:0 3px 12px #0002;}
  html.academic #header .menu a {color:#1756b4!important;}
  html.academic #header #search input[type=text],html.academic #header #search input[type=search] {background:white!important;color:#333!important;border:1px solid #c7d2e2!important;border-radius:2px;}
  html.academic #main {box-sizing:border-box;max-width:1340px;margin:14px auto!important;padding:16px 24px!important;background:#fff!important;min-height:70vh;}
  html.academic #main a {color:#245ca6;}
  html.academic #main h2.heading {color:#404854;font-size:20px;}
  html.academic #main .actions a,html.academic #main .actions input,html.academic #main .actions button {background:#fff;border:1px solid #cbd6e4;box-shadow:none;color:#245ca6;border-radius:2px;text-shadow:none;}
  html.academic #main .actions .current,html.academic #main .pagination .current {background:#2576ba;color:#fff;border-color:#2576ba;box-shadow:none;}
  html.academic #footer {background:#174e94!important;border:0!important;}
  html.academic #footer a,html.academic #footer h4 {color:white!important;}
  /* List: retain the original work blurb underneath each compact row. */
  html.academic #main.ac-list {font-size:14px;}
  html.academic #main.ac-left {position:relative;padding-left:264px!important;}
  html.academic #main.ac-left form.ac-filter {position:absolute!important;left:16px!important;right:auto!important;top:16px!important;width:228px!important;max-width:228px!important;box-sizing:border-box!important;margin:0!important;padding:0!important;float:none!important;background:#fff;}
  html.academic #main.ac-left .ac-filter fieldset {border:0;box-shadow:none;background:#fff;margin:0;padding:0;}
  html.academic #main.ac-left .ac-filter dl {margin:0;}
  html.academic #main.ac-left .ac-filter dt {background:#e3ebfa!important;color:#33445c!important;margin:8px 0 0!important;padding:9px 10px!important;font-weight:bold;border:0;box-shadow:none;}
  html.academic #main.ac-left .ac-filter dd {background:white!important;border:1px solid #e1e6ed;padding:8px!important;margin:0!important;box-shadow:none;}
  html.academic #main.ac-left .ac-filter input:not([type=checkbox]):not([type=radio]),html.academic #main.ac-left .ac-filter select {max-width:100%;box-sizing:border-box;}
  html.academic #main.ac-left > .index, html.academic #main.ac-left > .navigation,html.academic #main.ac-left > .heading {margin-right:0!important;}
  html.academic .ac-works {margin:12px 0!important;padding:0!important;float:none!important;width:auto!important;}
  html.academic .ac-grid {display:grid;grid-template-columns:minmax(0,3.2fr) minmax(0,1.25fr) minmax(0,1.4fr) minmax(90px,1.2fr) 70px 56px 64px 64px 52px;gap:10px;align-items:center;box-sizing:border-box;padding:12px 10px;line-height:1.45;}
  html.academic .ac-table-head {background:#efeff1;color:#66768b;font-size:13px;border-bottom:1px solid #e6e9ef;}
  html.academic .ac-table-head > * {text-align:center;}
  html.academic .ac-works > li.ac-work {display:block;list-style:none;margin:0!important;padding:0!important;border:0!important;box-shadow:none!important;border-radius:0!important;min-height:0!important;background:#fff!important;}
  html.academic .ac-works > li.ac-work.ac-even {background:#f3f6f8!important;}
  html.academic .ac-row {min-height:70px;font-size:13px;color:#657389;}
  html.academic .ac-row:hover {background:#eaf1fb;}
  html.academic .ac-cell {min-width:0;overflow-wrap:anywhere;}
  html.academic .ac-title a {font-size:15px;color:#171717!important;text-decoration:none!important;font-weight:500;}
  html.academic .ac-title a:hover {color:#0756df!important;text-decoration:underline!important;}
  html.academic .ac-title small {display:block;font-size:11px;color:#657389;margin-top:5px;}
  html.academic .ac-num {text-align:center;font-variant-numeric:tabular-nums;}
  html.academic .ac-more {padding:5px!important;border:0!important;background:transparent!important;box-shadow:none!important;color:#1a64c9!important;font-size:12px!important;cursor:pointer;}
  html.academic .ac-original {padding:12px 16px;background:#fff;border-top:1px solid #dde5ee;overflow-wrap:anywhere;}
  html.academic .ac-original[hidden] {display:none!important;}
  html.academic .ac-original .header {position:relative;}
  html.academic .ac-original .tags a {text-decoration:none;border-bottom:1px solid #d6e0ef;}
  html.academic .ac-original blockquote {margin:1em 0;}
  /* Work header / article: original forms and navigation remain intact. */
  html.academic #main.ac-reader {background:#fff!important;position:relative;padding:24px 32px!important;}
  html.academic #main.ac-reader.ac-toc-layout {padding-left:278px!important;}
  html.academic .ac-toc {position:absolute;top:24px;left:16px;width:226px;box-sizing:border-box;max-height:75vh;overflow:auto;background:#f2f4f8;border:1px solid #e1e6ed;padding:14px;}
  html.academic .ac-toc h3 {font-size:14px;color:#2464d6;border-bottom:1px solid #d5dfed;padding-bottom:10px;margin:0 0 8px;}
  html.academic .ac-toc a {display:block;padding:8px 0;font-size:13px;line-height:1.55;text-decoration:none;overflow-wrap:anywhere;}
  html.academic .ac-toc a:hover {text-decoration:underline;}
  html.academic #main.ac-reader .work.navigation {text-align:right;clear:both;}
  html.academic #main.ac-reader #workskin > .preface {margin:24px auto 12px!important;padding:8px 0!important;border:0!important;}
  html.academic #main.ac-reader #workskin > .preface > h2.title {font-family:Arial,"Microsoft YaHei",sans-serif;font-size:clamp(22px,2.1vw,30px)!important;color:#30343a!important;text-align:center!important;line-height:1.5;margin:30px 0 18px!important;font-weight:600;}
  html.academic #main.ac-reader #workskin > .preface > h3.byline {text-align:center!important;font-size:15px;color:#3668ba;margin:0 0 26px!important;}
  html.academic #main.ac-reader dl.work.meta {border:0!important;border-top:1px solid #e4e9ef!important;border-bottom:1px solid #e4e9ef!important;box-shadow:none!important;padding:16px 0!important;background:white!important;font-size:14px;line-height:1.7;}
  html.academic #main.ac-reader dl.work.meta dt {color:#333;font-weight:600;}
  html.academic #main.ac-reader dl.work.meta dd {color:#596579;}
  html.academic #main.ac-reader #workskin {max-width:960px;margin:0 auto!important;}
  html.academic #main.ac-reader #chapters {border-top:1px solid #e1e6ed;padding-top:24px;margin-top:24px;}
  html.academic #main.ac-reader #chapters > .userstuff,html.academic #main.ac-reader #chapters > .chapter > .userstuff {max-width:850px;margin:0 auto!important;font-size:16px;line-height:1.95;color:#333;overflow-wrap:break-word;}
  html.academic #main.ac-reader #chapters .chapter.preface h3.title {font-size:20px;text-align:center;color:#333;}
  html.academic #main.ac-reader #chapters img {max-width:100%;height:auto;}
  html.academic #main.ac-reader .summary.module {border:0;background:none;}
  html.academic #main.ac-reader .summary.module h3 {font-size:14px;font-weight:bold;color:#333;}
  html.academic #main.ac-reader .summary.module blockquote {margin:0 0 10px;color:#505a66;line-height:1.8;}
  @media(max-width:1000px){html.academic .ac-grid {grid-template-columns:minmax(0,2.8fr) minmax(0,1.2fr) 90px 58px 52px 48px;gap:6px;}html.academic .ac-fandom,html.academic .ac-words,html.academic .ac-chapters {display:none;}}
  @media(max-width:720px){html.academic #main,html.academic #main.ac-left,html.academic #main.ac-reader.ac-toc-layout {padding:10px!important;margin:0!important;}html.academic #main.ac-left form.ac-filter,html.academic .ac-toc {position:static!important;width:auto!important;max-width:none!important;margin:10px 0!important;}html.academic .ac-grid {grid-template-columns:minmax(0,2.5fr) minmax(0,1fr) 50px 46px;gap:5px;padding:9px 6px;}html.academic .ac-date,html.academic .ac-hits {display:none;}html.academic #main.ac-reader #chapters > .userstuff,html.academic #main.ac-reader #chapters > .chapter > .userstuff {font-size:15px;}}

  /* v0.2: compact navigation, actual search sidebar, responsive results. */
  html.academic #header {position:relative;min-height:0!important;}
  html.academic #header h1.heading {padding:10px 22px!important;font:600 20px/1.4 Arial,"Microsoft YaHei",sans-serif!important;min-height:0!important;width:auto!important;}
  html.academic #header h1.heading .logo {max-height:25px!important;}
  html.academic #header #greeting {position:absolute!important;top:12px;right:22px;margin:0!important;padding:0!important;}
  html.academic #header .primary {clear:both!important;margin:0!important;min-height:32px!important;}
  html.academic #main.ac-list {max-width:1480px;width:calc(100% - 32px)!important;margin:12px auto!important;}
  html.academic #main.ac-list.ac-left {display:grid;grid-template-columns:232px minmax(0,1fr);gap:12px;align-items:start;padding:12px!important;min-height:0!important;}
  html.academic .ac-list-main {min-width:0;overflow:visible;grid-column:2;}
  html.academic .ac-list-main > .index,html.academic .ac-list-main > .navigation,html.academic .ac-list-main > .heading {margin-right:0!important;width:auto!important;float:none!important;}
  html.academic #main.ac-list.ac-left .ac-list-main > * {max-width:100%;box-sizing:border-box;}
  html.academic #main.ac-list.ac-left form.ac-filter {position:static!important;width:100%!important;max-width:none!important;float:none!important;grid-column:1;}
  html.academic .ac-search-side {min-width:0;background:#fff;align-self:start;border:1px solid #e0e6ef;}
  html.academic .ac-search-side h3 {font:600 14px/1.4 Arial,"Microsoft YaHei",sans-serif;margin:0;padding:10px;background:#e1eafa;color:#34445b;}
  html.academic .ac-search-side .ac-search-original {display:block;padding:8px 10px;font-size:12px;color:#2264b7;}
  html.academic .ac-search-side iframe {display:block;width:100%;height:calc(100vh - 190px);min-height:440px;max-height:850px;border:0;background:#fff;}
  html.academic .ac-works {overflow-x:auto!important;max-width:100%!important;}
  html.academic .ac-grid {grid-template-columns:minmax(135px,3fr) minmax(75px,1.1fr) minmax(78px,1.15fr) minmax(86px,1.05fr) minmax(48px,.65fr) 48px 48px 52px 108px 42px!important;min-width:820px;gap:6px!important;padding:9px 9px!important;}
  html.academic .ac-grid .ac-fandom,html.academic .ac-grid .ac-words,html.academic .ac-grid .ac-chapters,html.academic .ac-grid .ac-date,html.academic .ac-grid .ac-hits {display:block!important;}
  html.academic .ac-row {min-height:52px!important;font-size:12px!important;}
  html.academic .ac-title a {font-size:14px!important;line-height:1.5;}
  html.academic .ac-symbols {display:flex;align-items:center;justify-content:center;min-width:0;}
  html.academic .ac-symbols ul.required-tags {position:static!important;display:flex!important;align-items:center;justify-content:center;flex-wrap:nowrap!important;width:100px!important;height:25px!important;max-width:100%!important;float:none!important;clear:none!important;margin:0!important;padding:0!important;border:0!important;list-style:none!important;gap:0!important;filter:grayscale(1) sepia(1) hue-rotate(170deg) saturate(3);}
  html.academic .ac-symbols ul.required-tags > li {position:static!important;display:block!important;float:none!important;clear:none!important;flex:0 0 25px!important;width:25px!important;height:25px!important;max-width:none!important;margin:0!important;padding:0!important;transform:scale(.78);}
  html.academic .ac-symbols ul.required-tags > li > a {position:static!important;display:block!important;width:25px!important;height:25px!important;margin:0!important;padding:0!important;border:0!important;}
  html.academic .ac-symbols ul.required-tags span {margin:0!important;}
  html.academic .ac-search-top {display:flex;gap:8px;align-items:center;padding:10px;background:#eff3f8;margin-bottom:12px;}
  html.academic .ac-search-top input[type=search] {flex:1;min-width:0;border:1px solid #cbd6e6;background:#fff;border-radius:2px;padding:8px;color:#333;}
  html.academic .ac-search-top button {background:#1764dc;color:#fff;border:0;border-radius:2px;padding:8px 14px;box-shadow:none;text-shadow:none;white-space:nowrap;}
  html.academic .ac-search-top a {white-space:nowrap;font-size:12px;}
  html.academic form.ac-advanced fieldset {background:#fff!important;border:1px solid #dce3ee!important;box-shadow:none!important;margin:12px 0!important;padding:14px!important;}
  html.academic form.ac-advanced legend {background:#e2eafa!important;color:#34506e!important;border:0!important;box-shadow:none!important;padding:7px 12px!important;}
  html.academic form.ac-advanced input:not([type=checkbox]):not([type=radio]):not([type=submit]),html.academic form.ac-advanced select {border:1px solid #c8d3e1!important;border-radius:2px!important;box-shadow:none!important;background:#fff!important;max-width:100%;box-sizing:border-box;}
  /* Reader: full-height navigation, document rather than a card. */
  html.academic.ac-reading body,html.academic.ac-reading #outer,html.academic.ac-reading #inner {background:#fff!important;}
  html.academic.ac-reading #header {position:sticky!important;top:0;z-index:50;}
  html.academic #main.ac-reader.ac-toc-layout {max-width:none!important;width:100%!important;margin:0!important;padding:0 72px 40px 284px!important;min-height:90vh;background:#fff!important;box-sizing:border-box;}
  html.academic .ac-toc {position:fixed!important;top:var(--ac-header-height,90px)!important;bottom:0!important;left:0!important;width:252px!important;max-height:none!important;overflow:auto;background:#f2f4f8!important;border:0!important;border-right:1px solid #e4e7ee!important;margin:0!important;padding:14px 20px!important;z-index:20;box-sizing:border-box;}
  html.academic .ac-toc h3 {color:#2369ef!important;font-size:15px!important;padding:0 0 12px!important;border-bottom:1px solid #dde2ec!important;}
  html.academic .ac-toc a {border:0!important;color:#687485!important;padding:9px 3px!important;font-size:14px!important;line-height:1.6;}
  html.academic .ac-toc a:hover,html.academic .ac-toc a:focus {color:#1764dc!important;background:#e7eefc;}
  html.academic #main.ac-reader > .work {max-width:1080px!important;margin:0 auto!important;float:none!important;width:auto!important;}
  html.academic #main.ac-reader #work-skin,html.academic #main.ac-reader #workskin {max-width:100%!important;width:auto!important;box-shadow:none!important;border:0!important;padding:0!important;margin:0 auto!important;}
  html.academic #main.ac-reader .work.navigation {margin:0!important;padding:8px 0!important;text-align:right!important;border-bottom:1px solid #edf0f5;}
  html.academic #main.ac-reader .work.navigation a,html.academic #main.ac-reader .work.navigation input,html.academic #main.ac-reader .work.navigation button {border:0!important;background:#f2f5fa!important;color:#3569b7!important;border-radius:2px!important;font:12px Arial,"Microsoft YaHei",sans-serif!important;box-shadow:none!important;text-shadow:none!important;}
  html.academic #main.ac-reader #workskin > .preface {margin:0!important;padding:24px 0 8px!important;}
  html.academic #main.ac-reader #workskin > .preface > h2.title {font-size:clamp(22px,2vw,30px)!important;font-weight:700!important;line-height:1.5!important;margin:28px 0 26px!important;}
  html.academic #main.ac-reader #workskin > .preface > h3.byline {margin:0 0 30px!important;color:#326cef!important;font-family:Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic #main.ac-reader .ac-inline-meta {display:grid!important;grid-template-columns:76px minmax(0,1fr);gap:8px;align-items:start;margin:12px 0!important;padding:0!important;border:0!important;box-shadow:none!important;background:none!important;}
  html.academic #main.ac-reader .ac-inline-meta > h3 {margin:0!important;padding:0!important;font:600 14px/1.9 Arial,"Microsoft YaHei",sans-serif!important;border:0!important;color:#30343a!important;}
  html.academic #main.ac-reader .ac-inline-meta > blockquote {margin:0!important;padding:0!important;font:14px/1.95 Arial,"Microsoft YaHei",sans-serif!important;color:#454c57!important;border:0!important;}
  html.academic #main.ac-reader .ac-inline-meta > blockquote p {margin:0 0 .65em!important;}
  html.academic #main.ac-reader .ac-meta-wrap {border:0!important;box-shadow:none!important;background:transparent!important;margin:12px 0 28px!important;padding:0!important;}
  html.academic #main.ac-reader dl.work.meta {display:grid!important;grid-template-columns:76px minmax(0,1fr);gap:6px 8px;align-items:start;border:0!important;box-shadow:none!important;background:none!important;margin:0!important;padding:0!important;font-size:14px!important;line-height:1.8!important;}
  html.academic #main.ac-reader dl.work.meta > dt,html.academic #main.ac-reader dl.work.meta > dd {float:none!important;clear:none!important;width:auto!important;max-width:none!important;min-width:0!important;margin:0!important;padding:0!important;border:0!important;line-height:1.8!important;overflow-wrap:anywhere;}
  html.academic #main.ac-reader dl.work.meta > dt {font-weight:600;color:#333!important;}
  html.academic #main.ac-reader dl.work.meta a {color:#3974d9!important;text-decoration:none!important;border-bottom:0!important;}
  html.academic #main.ac-reader dl.work.meta ul {margin:0!important;padding:0!important;}
  html.academic #main.ac-reader dl.work.meta dl.stats {display:flex!important;flex-wrap:wrap!important;gap:3px 8px;float:none!important;margin:0!important;}
  html.academic #main.ac-reader dl.work.meta dl.stats > * {float:none!important;clear:none!important;margin:0!important;padding:0!important;width:auto!important;}
  html.academic #main.ac-reader #chapters {border-top:1px solid #edf0f4!important;margin-top:30px!important;padding-top:24px!important;}
  html.academic #main.ac-reader #chapters .userstuff {font-size:16px!important;line-height:2!important;max-width:100%!important;color:#333!important;}
  html.academic #main.ac-reader [id] {scroll-margin-top:calc(var(--ac-header-height,90px) + 15px);}
  html.academic .ac-reader-tools {position:fixed;top:calc(var(--ac-header-height,90px) + 12px);right:0;width:56px;z-index:21;display:flex;flex-direction:column;gap:8px;background:#fff;padding:4px;box-sizing:border-box;border-left:1px solid #e3e7f0;}
  html.academic .ac-reader-tools button {display:block;width:100%;padding:10px 3px!important;white-space:normal!important;border:0!important;border-left:2px solid #4879e8!important;border-radius:0!important;background:#fff!important;color:#49658d!important;box-shadow:none!important;text-shadow:none!important;font:13px/1.45 Arial,"Microsoft YaHei",sans-serif!important;cursor:pointer;}
  html.academic .ac-reader-tools button:hover {background:#eef3fb!important;}
  @media(max-width:1050px){html.academic #main.ac-reader.ac-toc-layout {padding-left:218px!important;padding-right:62px!important;}html.academic .ac-toc {width:196px!important;padding:12px!important;}html.academic #main.ac-list.ac-left {grid-template-columns:200px minmax(0,1fr);}}
  @media(max-width:760px){html.academic #header #greeting {position:static!important;}html.academic #main.ac-list,html.academic #main.ac-list.ac-left {width:100%!important;margin:0!important;padding:8px!important;display:block!important;}html.academic .ac-search-side iframe {height:380px;min-height:300px;}html.academic .ac-search-top {flex-wrap:wrap;}html.academic #main.ac-reader.ac-toc-layout {padding:0 12px 32px!important;}html.academic .ac-toc {position:static!important;width:auto!important;max-height:180px!important;margin:8px 0!important;}html.academic .ac-reader-tools {position:static;width:auto;flex-direction:row;justify-content:flex-end;border:0;}html.academic .ac-reader-tools button {width:auto;padding:6px 12px!important;}html.academic #main.ac-reader #chapters .userstuff {font-size:15px!important;}html.academic #main.ac-reader dl.work.meta,html.academic #main.ac-reader .ac-inline-meta {grid-template-columns:66px minmax(0,1fr);}}
  `;
  style.textContent += '\n  /* v0.3: search masthead and fixed compact reader toolbar. */\n  html.academic.ac-search-ui body,html.academic.ac-search-ui #outer,html.academic.ac-search-ui #inner {background:#fff!important;}\n  html.academic.ac-search-ui #header {display:flex!important;align-items:center;flex-wrap:wrap;gap:0;min-height:0!important;border-top:4px solid #004dd9;box-shadow:none; background:#f6f6f6!important;}\n  html.academic.ac-search-ui #header h1.heading {flex:0 0 auto!important;float:none!important;order:0!important;display:flex!important;align-items:center;margin:0!important;padding:0 22px!important;height:62px!important;font-size:14px!important;line-height:1!important;}\n  html.academic.ac-search-ui #header h1.heading a {font:600 16px/1.2 Arial,sans-serif!important;display:flex;align-items:center;gap:6px;}\n  html.academic.ac-search-ui #header h1.heading .logo {width:30px!important;height:auto!important;max-height:30px!important;float:none!important;}\n  html.academic.ac-search-ui #header #greeting {position:static!important;order:2!important;float:none!important;margin-left:auto!important;padding:0 16px!important;flex:0 0 auto;font:12px Arial,sans-serif!important;}\n  html.academic.ac-search-ui #header .primary {order:1!important;display:flex!important;align-items:stretch!important;flex:0 1 auto;clear:none!important;width:auto!important;min-height:62px!important;background:transparent!important;padding:0!important;box-shadow:none!important;}\n  html.academic.ac-search-ui #header .primary > li {display:flex!important;align-items:stretch!important;float:none!important;position:relative;}\n  html.academic.ac-search-ui #header .primary > li > a {display:flex!important;align-items:center;padding:0 18px!important;color:#0055d9!important;font:15px/1.3 Arial,"Microsoft YaHei",sans-serif!important;}\n  html.academic.ac-search-ui #header .primary > li > a:hover,html.academic.ac-search-ui #header .primary > li > a:focus {background:#004ed7!important;color:#fff!important;}\n  html.academic.ac-search-ui #header .primary #search,html.academic.ac-search-ui #header .primary > li.search {display:none!important;}\n  html.academic .ac-mast {width:100%;box-sizing:border-box;background:linear-gradient(130deg,#edf2f8,#f5f6f8 60%,#e9eef5);font-family:Arial,"Microsoft YaHei",sans-serif;}\n  html.academic .ac-mast .ac-search-top {max-width:920px;margin:0 auto!important;padding:14px 18px!important;background:none!important;display:flex;align-items:stretch;gap:6px;}\n  html.academic .ac-search-top .ac-query-group {display:flex;align-items:stretch;flex:1;min-width:0;background:white;border:1px solid #d8dce3;box-shadow:0 2px 4px #0001;}\n  html.academic .ac-search-top .ac-query-label {display:flex;align-items:center;padding:0 18px;color:#333;font-size:14px;border-right:1px solid #e2e5e9;white-space:nowrap;}\n  html.academic .ac-search-top input[type=search] {border:0!important;box-shadow:none!important;font:14px Arial,"Microsoft YaHei",sans-serif!important;padding:11px 14px!important;min-height:42px;}\n  html.academic .ac-search-top button {border:0!important;border-radius:0!important;min-width:50px!important;background:#fff!important;color:#0059e8!important;box-shadow:none!important;font:600 15px Arial,"Microsoft YaHei",sans-serif!important;}\n  html.academic .ac-search-top > a {display:flex;align-items:center;padding:0 12px!important;background:#f3f4f6!important;border:1px solid #d8dce3;color:#444!important;box-shadow:0 2px 3px #0001;text-decoration:none!important;}\n  html.academic .ac-tabs {background:linear-gradient(130deg,#1762e2 0%,#1762e2 22%,#2479e5 22%,#1762e2 49%,#2979e5 49%,#1762e2 82%);display:flex;align-items:stretch;justify-content:center;gap:0;min-height:64px;padding:0 max(12px,calc((100% - 1330px)/2));box-sizing:border-box;}\n  html.academic .ac-tabs button {flex:1;max-width:190px;min-width:0;margin:9px 0 0!important;border:0!important;border-right:1px solid #084dbd!important;border-radius:0!important;box-shadow:none!important;text-shadow:none!important;background:transparent!important;color:#fff!important;font:15px/1.4 Arial,"Microsoft YaHei",sans-serif!important;white-space:normal;padding:12px 6px!important;cursor:pointer;}\n  html.academic .ac-tabs button[aria-pressed=true] {background:#ffffff30!important;outline:1px solid #ffffff70;outline-offset:-1px;font-weight:600!important;}\n  html.academic .ac-tabs button:hover {background:#ffffff26!important;}\n  html.academic #main.ac-list.ac-left {max-width:1330px!important;width:calc(100% - 32px)!important;margin:8px auto 0!important;padding:0!important;gap:12px;grid-template-columns:clamp(185px,18vw,238px) minmax(0,1fr);background:#fff!important;}\n  html.academic .ac-search-side {border:0!important;}\n  html.academic .ac-search-side h3 {background:#e1eafa!important;color:#303b4a!important;font-size:14px!important;}\n  html.academic .ac-search-side iframe {height:calc(100vh - 240px)!important;min-height:390px;max-height:none!important;}\n  html.academic .ac-search-side .ac-search-original {font-size:12px!important;background:#fff!important;}\n  html.academic .ac-result-line {display:flex;justify-content:space-between;align-items:center;gap:8px;padding:6px 0 8px;color:#68758a;font:12px/1.5 Arial,"Microsoft YaHei",sans-serif;}\n  html.academic .ac-result-line strong {color:#0659dc;font-weight:600;}\n  html.academic .ac-result-line a {color:#1660d5!important;text-decoration:none!important;}\n  html.academic .ac-result-line .ac-found {white-space:nowrap;}\n  html.academic .ac-sort-line {display:flex;align-items:center;justify-content:flex-end;gap:10px;background:#f2f5f7;border:1px solid #e7ebef;padding:7px 10px;margin:0 0 8px;font:12px Arial,"Microsoft YaHei",sans-serif;flex-wrap:wrap;}\n  html.academic .ac-sort-line select {background:white!important;border:1px solid #dce2e9!important;color:#1258c3!important;font:12px Arial,sans-serif!important;box-shadow:none!important;max-width:180px;}\n  html.academic .ac-sort-line button {background:white!important;border:1px solid #dce2e9!important;color:#145bc5!important;box-shadow:none!important;text-shadow:none!important;border-radius:0!important;padding:3px 8px!important;}\n  html.academic .ac-works {margin:0!important;}\n  html.academic .ac-grid {gap:6px!important;grid-template-columns:minmax(145px,3.1fr) minmax(72px,1.1fr) minmax(78px,1.2fr) minmax(78px,1.05fr) 50px 42px 42px 48px 86px 38px!important;min-width:800px!important;}\n  html.academic .ac-table-head {background:#efefef!important;padding:8px 9px!important;}\n  html.academic .ac-row {min-height:58px!important;padding:10px 9px!important;}\n  html.academic .ac-works > li.ac-work.ac-even {background:#f3f6f8!important;}\n  html.academic .ac-title a {color:#161616!important;text-decoration:none!important;border-bottom:0!important;font-weight:400!important;}\n  html.academic .ac-author a {color:#718198!important;text-decoration:none!important;border-bottom:0!important;}\n  html.academic .ac-symbols ul.required-tags {width:86px!important;}\n  html.academic .ac-symbols ul.required-tags > li {flex:0 0 21px!important;}\n  html.academic.ac-search-ui #main.ac-search-entry {max-width:1120px!important;margin:18px auto!important;padding:12px 20px!important;}\n  html.academic .ac-search-entry form.ac-advanced {display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;align-items:start;}\n  html.academic .ac-search-entry form.ac-advanced fieldset {min-width:0!important;margin:0!important;padding:12px!important;border:1px solid #e0e6f1!important;}\n  html.academic .ac-search-entry form.ac-advanced legend {width:100%;box-sizing:border-box;font-weight:bold;}\n  html.academic .ac-search-entry form.ac-advanced dt {font-size:13px;}\n  html.academic .ac-search-entry form.ac-advanced dd {font-size:13px;}\n  /* A fixed toolbar, not sticky within AO3\'s short header parent. */\n  html.academic.ac-reading {--ac-header-height:46px;--ac-toc-width:252px;scroll-padding-top:56px;}\n  html.academic.ac-reading #header {display:none!important;}\n  html.academic.ac-reading.ac-site-menu #header {display:block!important;position:fixed!important;top:46px!important;left:0!important;right:0!important;z-index:101!important;max-height:70vh;overflow:auto;box-shadow:0 4px 12px #0002;}\n  html.academic .ac-reader-bar {position:fixed;inset:0 0 auto 0;height:46px;display:flex;align-items:center;gap:12px;box-sizing:border-box;padding:0 14px;background:#fff;border-bottom:1px solid #e8ebf1;box-shadow:0 2px 6px #00000008;z-index:102;font:13px Arial,"Microsoft YaHei",sans-serif;}\n  html.academic .ac-reader-brand {display:flex;align-items:center;gap:5px;color:#15539e!important;font-weight:700;text-decoration:none!important;flex:none;}\n  html.academic .ac-reader-brand img {width:22px!important;height:auto!important;max-height:23px!important;}\n  html.academic .ac-reader-bar-title {font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0;flex:1;color:#333;}\n  html.academic .ac-reader-bar-author {color:#738097;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:22%;}\n  html.academic .ac-reader-bar button {white-space:nowrap;flex:none;margin:0!important;padding:5px 9px!important;border:0!important;border-radius:2px!important;background:#f2f5fb!important;color:#3f70ba!important;box-shadow:none!important;text-shadow:none!important;font:12px Arial,"Microsoft YaHei",sans-serif!important;cursor:pointer;}\n  html.academic #main.ac-reader.ac-toc-layout {padding:64px 66px 44px calc(var(--ac-toc-width) + 30px)!important;}\n  html.academic .ac-toc {top:46px!important;width:var(--ac-toc-width)!important;background:#f2f4f8!important;}\n  html.academic .ac-reader-tools {top:58px!important;}\n  html.academic.ac-toc-closed {--ac-toc-width:0px;}\n  html.academic.ac-toc-closed .ac-toc {display:none!important;}\n  html.academic #main.ac-reader #workskin {max-width:1040px!important;}\n  html.academic #main.ac-reader #chapters .userstuff {font-size:15.5px!important;line-height:1.95!important;}\n  @media(max-width:1000px){html.academic.ac-reading {--ac-toc-width:205px;}html.academic.ac-toc-closed {--ac-toc-width:0px;}html.academic.ac-search-ui #header .primary > li > a {padding:0 10px!important;}html.academic.ac-search-ui #header h1.heading {padding:0 12px!important;}html.academic.ac-search-ui #header #greeting {padding:0 8px!important;}}\n  @media(max-width:760px){html.academic.ac-search-ui #header .primary {order:3!important;flex-basis:100%;min-height:36px!important;}html.academic.ac-search-ui #header h1.heading {height:40px!important;}html.academic .ac-tabs {min-height:46px;padding:0 4px!important;}html.academic .ac-tabs button {font-size:12px!important;padding:8px 3px!important;}html.academic #main.ac-list.ac-left {display:block!important;width:calc(100% - 16px)!important;}html.academic .ac-search-entry form.ac-advanced {display:block;}html.academic .ac-search-entry form.ac-advanced fieldset {margin-bottom:10px!important;}html.academic #main.ac-reader.ac-toc-layout {padding:54px 12px 30px!important;}html.academic .ac-toc {position:static!important;width:auto!important;max-height:180px!important;}html.academic .ac-reader-bar-author {display:none;}}\n';
  document.head.append(style);
  document.documentElement.classList.add('academic');

  style.textContent += `
  /* v0.4: matching tag index layout; leave native menus usable. */
  html.academic:not(.ac-reading):not(.ac-search-ui) #header {display:flex!important;flex-wrap:wrap;align-items:center;background:#f6f6f6!important;min-height:0!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header h1.heading {flex:0 0 auto!important;display:flex!important;align-items:center;padding:0 14px!important;height:46px!important;font:600 16px/1.2 Arial,sans-serif!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header h1.heading a {font:600 16px/1.2 Arial,sans-serif!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header #greeting {position:static!important;margin-left:auto!important;padding:0 12px!important;font:12px Arial,sans-serif!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header .primary {flex-basis:100%;min-height:32px!important;}
  html.academic #header h1.heading .logo {max-width:28px!important;max-height:28px!important;}
  html.academic #header .primary .menu {z-index:110!important;background:#fff!important;border:1px solid #dce3ef!important;box-shadow:0 4px 10px #0002!important;min-width:145px!important;width:max-content!important;max-width:90vw!important;font:13px/1.5 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic #header .primary .menu a {color:#1755a8!important;background:#fff!important;text-decoration:none!important;padding:7px 14px!important;border-bottom:1px solid #e8edf3!important;}
  html.academic #header .primary .menu a:hover,html.academic #header .primary .menu a:focus {background:#eaf1fc!important;}
  html.academic.ac-search-ui #header .primary > li > .menu {top:100%!important;}
  html.academic.ac-tag-ui #main.ac-list.ac-left form.ac-filter {display:block!important;box-sizing:border-box!important;min-width:0!important;overflow:visible!important;background:white!important;border:0!important;}
  html.academic.ac-tag-ui form.ac-filter fieldset {padding:0!important;margin:0!important;box-shadow:none!important;border:0!important;background:#fff!important;min-width:0!important;}
  html.academic.ac-tag-ui form.ac-filter legend {font:600 14px/1.5 Arial,"Microsoft YaHei",sans-serif!important;color:#333!important;background:#e2eafa!important;width:100%!important;box-sizing:border-box;padding:8px 10px!important;}
  html.academic.ac-tag-ui form.ac-filter dl {padding:0!important;margin:0!important;min-width:0!important;max-width:100%!important;}
  html.academic.ac-tag-ui form.ac-filter dt,html.academic.ac-tag-ui form.ac-filter dd {float:none!important;clear:both!important;box-sizing:border-box!important;width:auto!important;max-width:100%!important;min-width:0!important;margin:0!important;overflow-wrap:anywhere;}
  html.academic.ac-tag-ui form.ac-filter dt {font:600 13px/1.5 Arial,"Microsoft YaHei",sans-serif!important;background:#e2eafa!important;color:#39475a!important;padding:8px 10px!important;margin-top:7px!important;}
  html.academic.ac-tag-ui form.ac-filter dt.landmark {position:absolute!important;background:none!important;padding:0!important;}
  html.academic.ac-tag-ui form.ac-filter dt h4 {font:inherit!important;margin:0!important;}
  html.academic.ac-tag-ui form.ac-filter dd {font:12px/1.55 Arial,"Microsoft YaHei",sans-serif!important;padding:6px 8px!important;}
  html.academic.ac-tag-ui form.ac-filter dd.group {padding:0!important;}
  html.academic.ac-tag-ui form.ac-filter dd li {overflow-wrap:anywhere;white-space:normal!important;}
  html.academic.ac-tag-ui form.ac-filter input:not([type=checkbox]):not([type=radio]):not([type=submit]),html.academic.ac-tag-ui form.ac-filter select {box-sizing:border-box!important;max-width:100%!important;width:100%!important;min-width:0!important;border:1px solid #d2dbe7!important;border-radius:0!important;box-shadow:none!important;background:#fff!important;}
  html.academic.ac-tag-ui form.ac-filter .submit input {font:12px Arial,sans-serif!important;background:#1762e2!important;color:#fff!important;border:0!important;border-radius:0!important;box-shadow:none!important;text-shadow:none!important;max-width:100%!important;}
  html.academic .ac-tag-actions {display:flex!important;flex-wrap:wrap;justify-content:flex-start!important;gap:5px;margin:0 auto 0 0!important;padding:0!important;float:none!important;width:auto!important;}
  html.academic .ac-tag-actions li {margin:0!important;}
  html.academic .ac-tag-tab-label {color:white;align-self:center;padding:12px;}
  html.academic.ac-tag-ui .ac-list-main > ol.pagination {margin:8px 0!important;font-size:12px!important;}
  @media(max-width:760px){html.academic.ac-tag-ui #main.ac-list.ac-left form.ac-filter {margin-bottom:12px!important;}html.academic .ac-result-line {flex-wrap:wrap;}html.academic .ac-result-line .ac-found {white-space:normal;}}
`;
  // V0.6: use AO3's server-side search, keeping the current path and all applied filters.
  function headerSortState(current, column) {
    const target = new URL(current.href);
    const p=target.searchParams;
    const normalSearch=target.pathname.replace(/\/$/,'')==='/works/search';
    const previous=p.get('work_search[sort_column]')||(normalSearch?'_score':'revised_at');
    const defaultDirection=c=>c==='title_to_sort_on'||c==='authors_to_sort_on'?'asc':'desc';
    const direction=p.get('work_search[sort_direction]')==='asc'?'asc':p.get('work_search[sort_direction]')==='desc'?'desc':defaultDirection(previous);
    const active=previous===column;
    const next=active?(direction==='asc'?'desc':'asc'):defaultDirection(column);
    p.set('work_search[sort_column]',column);
    p.set('work_search[sort_direction]',next);
    p.delete('page');p.delete('edit_search');
    target.hash='';
    return {active,direction,next,href:target.href};
  }
  style.textContent += `
  html.academic .ac-table-head a.ac-sort-heading {color:#64758a!important;text-decoration:none!important;border:0!important;white-space:nowrap;display:inline-block;font:inherit;cursor:pointer;}
  html.academic .ac-table-head a.ac-sort-heading.ac-sort-active,html.academic .ac-table-head a.ac-sort-heading:hover {color:#0758d8!important;font-weight:600!important;}
  html.academic .ac-table-head a.ac-sort-heading:focus-visible {outline:2px solid #1762e2;outline-offset:2px;}
  html.academic.ac-reading .ac-reader-bar .ac-reader-brand {display:none!important;}
  `;

  style.textContent += `
  /* v0.9: home / author / warning / donation refinements */
  html.academic .announcement,html.academic .announcement.group,html.academic .news,html.academic .boost,html.academic #dashboard .announcement,html.academic #main .announcement,html.academic #main .flash:not(.error) {background:#eef4fd!important;border:1px solid #c9d7ee!important;color:#42536c!important;box-shadow:none!important;text-shadow:none!important;}
  html.academic .announcement a,html.academic .news a,html.academic .boost a,html.academic #main .flash:not(.error) a {color:#1d5fc5!important;}
  html.academic.ac-home-ui #header,html.academic.ac-author-ui #header {display:flex!important;align-items:center;flex-wrap:wrap;gap:0;min-height:0!important;border-top:4px solid #004dd9;box-shadow:none;background:#f6f6f6!important;}
  html.academic.ac-home-ui #header h1.heading,html.academic.ac-author-ui #header h1.heading {flex:0 0 auto!important;display:flex!important;align-items:center;height:46px!important;padding:0 14px!important;margin:0!important;font:600 16px/1.2 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic.ac-home-ui #header h1.heading a,html.academic.ac-author-ui #header h1.heading a {display:flex!important;align-items:center;gap:6px;font:600 16px/1.2 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic.ac-home-ui #header #greeting,html.academic.ac-author-ui #header #greeting {position:static!important;float:none!important;order:2!important;margin-left:auto!important;padding:0 12px!important;font:12px Arial,sans-serif!important;}
  html.academic.ac-home-ui #header .primary,html.academic.ac-author-ui #header .primary {order:1!important;display:flex!important;align-items:stretch!important;flex:0 1 auto!important;clear:none!important;width:auto!important;min-height:46px!important;background:#1764dc!important;padding:0 10px!important;box-shadow:none!important;}
  html.academic.ac-home-ui #header .primary > li,html.academic.ac-author-ui #header .primary > li {display:flex!important;align-items:stretch!important;float:none!important;position:relative!important;}
  html.academic.ac-home-ui #header .primary > li > a,html.academic.ac-author-ui #header .primary > li > a {display:flex!important;align-items:center!important;padding:0 18px!important;color:#fff!important;font:15px/1.3 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic.ac-home-ui #header .primary > li > a:hover,html.academic.ac-home-ui #header .primary > li > a:focus,html.academic.ac-author-ui #header .primary > li > a:hover,html.academic.ac-author-ui #header .primary > li > a:focus {background:#084ebc!important;color:#fff!important;}
  html.academic.ac-home-ui #header #search,html.academic.ac-author-ui #header #search {margin-left:auto!important;padding:7px 10px!important;background:transparent!important;}
  html.academic.ac-home-ui #header #search input,html.academic.ac-author-ui #header #search input {height:30px!important;}
  html.academic.ac-home-ui #main.ac-home-page {max-width:1340px!important;background:#fff!important;padding-top:14px!important;}
  html.academic.ac-home-ui #main.ac-home-page > h2.heading {font-size:18px!important;margin-bottom:6px!important;}
  html.academic.ac-home-ui #main.ac-home-page > .notice,html.academic.ac-home-ui #main.ac-home-page > p {color:#66768b!important;font-size:13px!important;}
  html.academic.ac-author-ui #main.ac-author-page {max-width:1330px!important;background:#f6f7f9!important;padding:16px 20px 26px!important;}
  html.academic .ac-author-card {background:#fff;border:1px solid #e3e8ef;padding:26px 26px 18px;margin:4px 0 18px;box-shadow:0 1px 4px #00000008;}
  html.academic .ac-author-top {display:grid;grid-template-columns:minmax(0,1.1fr) 360px;gap:28px;align-items:start;}
  html.academic .ac-author-name {font:600 38px/1.2 Arial,"Microsoft YaHei",sans-serif;color:#2f2f2f;margin:4px 0 10px;}
  html.academic .ac-author-subtitle {font:13px/1.7 Arial,"Microsoft YaHei",sans-serif;color:#6c7788;margin-bottom:14px;}
  html.academic .ac-author-tags {display:flex;flex-wrap:wrap;gap:10px 18px;padding:10px 0 0;}
  html.academic .ac-author-tags a {color:#6579a0!important;text-decoration:none!important;}
  html.academic .ac-author-side {background:#f6f8fb;border:1px solid #e6ebf3;padding:14px 18px;}
  html.academic .ac-author-side h4 {margin:0 0 10px;font:600 16px/1.3 Arial,"Microsoft YaHei",sans-serif;color:#2f3b4d;}
  html.academic .ac-author-side dl {display:grid;grid-template-columns:auto 1fr;gap:8px 12px;margin:0;font:13px/1.65 Arial,"Microsoft YaHei",sans-serif;color:#57677d;}
  html.academic .ac-author-side dt {font-weight:600;color:#3f4c61;}
  html.academic .ac-author-actions {display:flex;gap:8px;flex-wrap:wrap;margin-top:14px;}
  html.academic .ac-author-actions a,html.academic .ac-author-actions button {background:#fff!important;border:1px solid #cbd6e4!important;color:#245ca6!important;box-shadow:none!important;border-radius:2px!important;padding:6px 12px!important;text-shadow:none!important;text-decoration:none!important;}
  html.academic .ac-author-tabs {display:flex;gap:0;flex-wrap:wrap;border-bottom:1px solid #d7dfeb;margin-top:16px;}
  html.academic .ac-author-tabs span {padding:9px 18px;color:#4d5d75;border-bottom:2px solid transparent;font:14px Arial,"Microsoft YaHei",sans-serif;}
  html.academic .ac-author-tabs .is-active {background:#2576ba;color:#fff;border-radius:2px 2px 0 0;}
  html.academic.ac-author-ui #main.ac-author-page > h2.heading,html.academic.ac-author-ui #main.ac-author-page > h3.heading:first-of-type {display:none!important;}
  html.academic.ac-author-ui #main.ac-author-page .dashboard,html.academic.ac-author-ui #main.ac-author-page .icon {display:none!important;}
  html.academic.ac-author-ui #main.ac-author-page > .wrapper,html.academic.ac-author-ui #main.ac-author-page > .own,html.academic.ac-author-ui #main.ac-author-page > .actions {background:#fff;border:1px solid #e3e8ef;box-shadow:none;}
  html.academic.ac-warning-ui #main.ac-warning-page {max-width:1330px!important;background:#f6f7f9!important;padding:18px 20px 24px!important;}
  html.academic .ac-warning-layout {display:grid;grid-template-columns:minmax(0,1fr) 320px;gap:18px;align-items:start;}
  html.academic .ac-warning-main {background:#fff;border:1px solid #e3e8ef;padding:26px 30px 22px;min-height:420px;}
  html.academic .ac-warning-main h2 {margin:0 0 14px;font:500 20px/1.4 Arial,"Microsoft YaHei",sans-serif;color:#202020;text-align:center;}
  html.academic .ac-warning-author {text-align:center;color:#5878b1;font:15px/1.6 Arial,"Microsoft YaHei",sans-serif;margin-bottom:18px;}
  html.academic .ac-warning-body {font:15px/1.95 Arial,"Microsoft YaHei",sans-serif;color:#333;}
  html.academic .ac-warning-side {background:#fff;border:1px solid #e3e8ef;padding:16px 14px;position:sticky;top:18px;}
  html.academic .ac-warning-side h4 {margin:0 0 12px;font:600 16px/1.3 Arial,"Microsoft YaHei",sans-serif;color:#334159;}
  html.academic .ac-warning-side a,html.academic .ac-warning-side button {display:block;width:100%;box-sizing:border-box;text-align:center;margin:0 0 10px!important;padding:10px 12px!important;background:#f7f9fd!important;border:1px solid #cfd9ea!important;border-radius:8px!important;color:#4f5dcf!important;box-shadow:none!important;text-shadow:none!important;text-decoration:none!important;}
  html.academic .ac-warning-meta {margin-top:18px;font:13px/1.8 Arial,"Microsoft YaHei",sans-serif;color:#596b84;}
  html.academic .ac-warning-meta dt {font-weight:600;color:#36455d;float:left;clear:left;margin-right:8px;}
  html.academic .ac-warning-meta dd {margin:0 0 2px;}

  @media(max-width:960px){html.academic .ac-author-top,html.academic .ac-warning-layout {grid-template-columns:1fr;}html.academic .ac-warning-side {position:static;}}
  `;

  style.textContent += `
  /* v0.10: reset native dashboard breakpoint rules and keep real navigation. */
  html.academic #dashboard,html.academic #dashboard ul.navigation,html.academic #dashboard .navigation,html.academic #dashboard .current {border-color:#dce5f1!important;box-shadow:none!important;text-shadow:none!important;}
  html.academic #dashboard {background:#f5f7fb!important;}
  html.academic #dashboard a {color:#245ca6!important;}
  html.academic #dashboard .current {background:#e6efff!important;color:#1a55b5!important;}
  html.academic #dashboard::before,html.academic #dashboard::after {border-color:#dce5f1!important;}
  html.academic:not(.ac-reading) #header {display:flex!important;align-items:center!important;flex-wrap:wrap!important;gap:0!important;box-sizing:border-box!important;width:100%!important;min-width:0!important;background:#f7f7f8!important;border-top:4px solid #0756df!important;}
  html.academic:not(.ac-reading) #header h1.heading {order:0!important;flex:0 0 auto!important;float:none!important;margin:0!important;padding:0 14px!important;height:48px!important;display:flex!important;align-items:center!important;font:600 15px/1.2 Arial,sans-serif!important;}
  html.academic:not(.ac-reading) #header h1.heading a {display:flex!important;align-items:center!important;gap:5px!important;font:inherit!important;white-space:nowrap!important;}
  html.academic:not(.ac-reading) #header h1.heading .logo {order:-1!important;float:none!important;width:25px!important;height:auto!important;max-height:25px!important;}
  html.academic:not(.ac-reading) #header > nav {order:1!important;flex:1 1 390px!important;min-width:0!important;float:none!important;clear:none!important;display:block!important;width:auto!important;}
  html.academic:not(.ac-reading) #header #greeting,html.academic:not(.ac-reading) #header #login {order:2!important;flex:0 0 auto!important;position:relative!important;float:none!important;margin:0 0 0 auto!important;padding:0 12px!important;font:12px/1.4 Arial,sans-serif!important;}
  html.academic:not(.ac-reading) #header > .clear {display:none!important;}
  html.academic:not(.ac-reading) #header .primary {display:flex!important;flex-wrap:wrap!important;align-items:center!important;gap:0!important;width:auto!important;min-width:0!important;min-height:44px!important;height:auto!important;float:none!important;clear:none!important;margin:0!important;padding:0 6px!important;background:transparent!important;box-shadow:none!important;border:0!important;}
  html.academic:not(.ac-reading) #header .primary > li {display:flex!important;align-items:center!important;float:none!important;position:relative!important;min-width:0!important;margin:0!important;padding:0!important;}
  html.academic:not(.ac-reading) #header .primary > li > a {display:flex!important;align-items:center!important;min-height:42px!important;padding:0 10px!important;color:#0756cf!important;font:14px/1.2 Arial,sans-serif!important;white-space:nowrap!important;}
  html.academic:not(.ac-reading) #header .primary > li > a:hover,html.academic:not(.ac-reading) #header .primary > li > a:focus {background:#e6eefc!important;color:#004ac4!important;}
  html.academic:not(.ac-reading) #header .primary > li > .menu {top:100%!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header .primary > li.search {flex:0 1 230px!important;margin-left:auto!important;width:auto!important;min-width:0!important;}
  html.academic:not(.ac-reading):not(.ac-search-ui) #header #search {width:100%!important;min-width:0!important;max-width:230px!important;float:none!important;margin:0!important;padding:4px 0!important;background:transparent!important;}
  html.academic:not(.ac-reading) #header #search fieldset,html.academic:not(.ac-reading) #header #search p {display:flex!important;align-items:center!important;gap:5px!important;width:100%!important;min-width:0!important;margin:0!important;padding:0!important;border:0!important;box-shadow:none!important;background:transparent!important;}
  html.academic:not(.ac-reading) #header #search #site_search {flex:1 1 100px!important;box-sizing:border-box!important;min-width:0!important;width:100px!important;max-width:170px!important;height:28px!important;margin:0!important;padding:3px 6px!important;font:13px Arial,sans-serif!important;}
  html.academic:not(.ac-reading) #header #search .submit {flex:0 0 auto!important;float:none!important;margin:0!important;padding:0!important;}
  html.academic:not(.ac-reading) #header #search input[type=submit] {box-sizing:border-box!important;width:auto!important;min-width:0!important;height:28px!important;padding:3px 9px!important;margin:0!important;border:1px solid #cbd7e7!important;border-radius:2px!important;background:#fff!important;color:#155ac5!important;font:12px Arial,sans-serif!important;box-shadow:none!important;text-shadow:none!important;}
  html.academic:not(.ac-reading) #header .primary > li.search:has(#search) {position:relative!important;}
  html.academic.ac-author-ui #main.ac-author-page {float:none!important;clear:both!important;width:calc(100% - 24px)!important;max-width:1330px!important;margin:14px auto!important;padding:0!important;background:#f6f7f9!important;}
  html.academic.ac-author-ui #main .ac-author-native {display:block!important;float:none!important;clear:both!important;width:100%!important;box-sizing:border-box!important;max-width:none!important;margin:0!important;padding:clamp(16px,3vw,38px)!important;background:#fff!important;border:1px solid #e3e8ef!important;box-shadow:none!important;}
  html.academic.ac-author-ui #main .ac-author-native-head {display:grid!important;grid-template-columns:minmax(0,1fr) minmax(0,300px)!important;align-items:start!important;gap:16px!important;float:none!important;clear:both!important;width:100%!important;min-height:0!important;margin:0 0 24px!important;padding:0!important;border:0!important;background:transparent!important;box-shadow:none!important;}
  html.academic.ac-author-ui #main .ac-author-native-head h2.heading {display:block!important;text-align:left!important;float:none!important;position:static!important;width:auto!important;min-width:0!important;margin:8px 0!important;padding:0!important;border:0!important;box-shadow:none!important;font:400 26px/1.4 Arial,"Microsoft YaHei",sans-serif!important;color:#333!important;overflow-wrap:anywhere!important;}
  html.academic.ac-author-ui #main .ac-author-native-info {display:flex!important;flex-wrap:wrap!important;align-items:center!important;gap:10px!important;padding:12px!important;min-width:0!important;background:#f6f8fb!important;border:1px solid #e6ebf3!important;}
  html.academic.ac-author-ui #main .ac-author-native-info .icon {display:block!important;float:none!important;position:static!important;width:40px!important;height:40px!important;margin:0!important;padding:0!important;}
  html.academic.ac-author-ui #main .ac-author-native-info .icon img {width:40px!important;height:40px!important;object-fit:contain;}
  html.academic.ac-author-ui #main .ac-author-native-info ul.actions {display:flex!important;flex-wrap:wrap!important;align-items:center!important;gap:6px!important;float:none!important;width:auto!important;min-width:0!important;margin:0!important;padding:0!important;}
  html.academic.ac-author-ui #main .ac-author-native-info ul.actions > li {display:inline-flex!important;float:none!important;margin:0!important;padding:0!important;}
  html.academic.ac-author-ui #main .ac-author-native-info form {margin:0!important;padding:0!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav {display:block!important;float:none!important;clear:both!important;position:static!important;width:100%!important;max-width:none!important;min-width:0!important;box-sizing:border-box!important;border:0!important;border-bottom:1px solid #dce5f1!important;background:transparent!important;margin:0 0 24px!important;padding:0!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav ul {display:flex!important;flex-wrap:wrap!important;gap:4px 12px!important;float:none!important;width:auto!important;margin:0!important;padding:0 0 6px!important;border:0!important;background:transparent!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav li {float:none!important;margin:0!important;padding:0!important;border:0!important;}
  html.academic.ac-author-ui #main .ac-author-section {display:block!important;float:none!important;clear:both!important;width:100%!important;box-sizing:border-box!important;min-width:0!important;margin:0 0 28px!important;padding:0!important;background:#fff!important;border:0!important;box-shadow:none!important;}
  html.academic.ac-author-ui #main .ac-author-section > h3.heading {display:block!important;margin:0 0 10px!important;padding:0 0 6px!important;background:none!important;border:0!important;border-bottom:1px solid #dce1e8!important;color:#333!important;text-align:left!important;font:400 19px/1.4 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic.ac-author-ui #main .ac-author-section > .index {float:none!important;box-sizing:border-box!important;width:100%!important;margin:0!important;padding:0!important;border:0!important;box-shadow:none!important;background:white!important;}
  html.academic.ac-author-ui #main .ac-author-fandoms > .index {display:flex!important;flex-wrap:wrap!important;gap:8px 24px!important;list-style:none!important;}
  html.academic.ac-author-ui #main .ac-author-fandoms > .index > li {float:none!important;width:auto!important;margin:0!important;padding:4px 0!important;font:14px/1.5 Arial,sans-serif!important;color:#718198!important;}
  html.academic.ac-author-ui #main .ac-author-fandoms > .index > li.hidden {display:none!important;}
  html.academic.ac-author-ui #main .ac-author-fandoms a {color:#5473a4!important;text-decoration:none!important;}
  html.academic.ac-author-ui #main #user-works > .ac-works {overflow-x:auto!important;}
  @media(max-width:1050px){html.academic:not(.ac-reading) #header > nav {order:3!important;flex:1 1 100%!important;}html.academic:not(.ac-reading) #header #greeting,html.academic:not(.ac-reading) #header #login {order:1!important;}html.academic:not(.ac-reading) #header .primary {min-height:36px!important;border-top:1px solid #e5e9ef!important;}html.academic:not(.ac-reading) #header .primary > li > a {min-height:36px!important;}}
  @media(max-width:650px){html.academic.ac-author-ui #main .ac-author-native-head {grid-template-columns:minmax(0,1fr)!important;}html.academic:not(.ac-reading):not(.ac-search-ui) #header .primary > li.search {flex:0 1 190px!important;}html.academic:not(.ac-reading) #header h1.heading {padding:0 8px!important;font-size:13px!important;}html.academic:not(.ac-reading) #header .primary > li > a {padding:0 7px!important;font-size:12px!important;}}
  `;
  function stat(row, name) { const d = $('dl.stats dd.' + name, row); return txt(d) || (name === 'kudos' ? '0' : '—'); }
  function cell(cls, value) {const c = el('div', 'ac-cell ' + cls); if (value instanceof Node) c.append(value); else c.textContent = value; return c;}
  const authorHomeRoute = /^\/users\/[^/]+(?:\/pseuds\/[^/]+)?\/?$/.test(location.pathname);
  const authorWorksRoute = /^\/users\/[^/]+(?:\/pseuds\/[^/]+)?\/works\/?$/.test(location.pathname);
  const findWorkLists = root => $$('ol.work.index, ul.work.index, ol.index.group, ul.index.group', root).filter(list => Array.from(list.children).some(x => x.matches('li.work.blurb')));
  function renderWorkList(list, url, sortContext, authorPreview = false) {
    if (list.classList.contains('ac-works')) return false;
    let n = 0;
    for (const row of Array.from(list.children)) {
      if (!row.matches('li.work.blurb') || row.classList.contains('ac-work') || row.classList.contains('mystery')) continue;
      const head = $('.header h4.heading', row);
      const title = head && $$('a[href]',head).find(a => /\/works\/\d+(?:[/?#]|$)/.test(a.getAttribute('href')));
      if (!title || !$('dl.stats',row)) continue;
      const orig = el('div','ac-original'); orig.hidden = true;
      const grid = el('div','ac-grid ac-row');
      const titleBox = cell('ac-title', link(title));
      const labels = [...$$('.required-tags span[title], .required-tags a[title]',row).map(e=>e.title),...$$('li.warnings a, li.rating a',row).map(txt)].filter(Boolean);
      const symbols = cell('ac-symbols','');
      const originalSymbols = $('.required-tags',row);
      if (originalSymbols) {const copy=originalSymbols.cloneNode(true);$$('[id]',copy).forEach(e=>e.removeAttribute('id'));copy.removeAttribute('id');symbols.append(copy);}
      else if(labels.length) symbols.textContent=Array.from(new Set(labels)).join(' · ');
      if(labels.length) symbols.title=Array.from(new Set(labels)).join(' · ');
      const authors = $$('a[rel="author"]',head);
      const author = cell('ac-author','');
      if (authors.length) authors.forEach((a,i) => {if(i) author.append(', ');author.append(link(a));});
      else author.textContent = row.classList.contains('anonymous') || /anonymous/i.test(txt(head)) ? 'Anonymous' : '—';
      const fandom = cell('ac-fandom', txt($('.header h5.fandoms',row)).replace(/^Fandoms\s*:\s*/i,''));
      const details = el('button','ac-more','展开'); details.type='button'; details.setAttribute('aria-expanded','false');
      details.addEventListener('click', () => {orig.hidden=!orig.hidden;details.textContent=orig.hidden?'展开':'收起';details.setAttribute('aria-expanded',String(!orig.hidden));});
      grid.append(titleBox,author,fandom,cell('ac-date',txt($('.header .datetime',row))||'—'),cell('ac-words ac-num',stat(row,'words')),cell('ac-chapters ac-num',stat(row,'chapters')),cell('ac-kudos ac-num',stat(row,'kudos')),cell('ac-hits ac-num',stat(row,'hits')),symbols,cell('ac-action ac-num',details));
      // Preserve actual DOM nodes and their existing event handlers.
      // Keep owner management links immediately accessible on all work lists.
      // Move original nodes, never clone or resubmit forms.
      const ownerActions = row.classList.contains('own')
        ? $$(':scope > ul.actions, :scope > ul.navigation.actions', row) : [];
      orig.append(...Array.from(row.childNodes).filter(node => !ownerActions.includes(node)));
      row.append(grid);
      if (ownerActions.length) {
        const management = el('div','ac-owner-management');
        management.append(...ownerActions); row.append(management);
      }
      row.append(orig); row.classList.add('ac-work'); if(n++%2===0) row.classList.add('ac-even');
    }
    if (!n) return false;
    list.classList.add('ac-works');if (!authorPreview) main.classList.add('ac-list');
    const h=el('li','ac-grid ac-table-head');h.setAttribute('role','presentation');
    const sortFields = {'ac-title':'title_to_sort_on','ac-date':'revised_at','ac-words':'word_count','ac-kudos':'kudos_count','ac-hits':'hits'};
    [['ac-title','题名'],['ac-author','作者'],['ac-fandom','来源'],['ac-date','更新时间'],['ac-words','字数'],['ac-chapters','章节'],['ac-kudos','推荐'],['ac-hits','点击'],['ac-symbols','分类'],['ac-action','详情']].forEach(([c,t])=>{
      const column = sortFields[c];
      if(!sortContext || !column){h.append(cell(c,t));return;}
      const state = headerSortState(new URL(url), column);
      const a = el('a','ac-sort-heading', t + (state.active ? (state.direction==='asc'?' ↑':' ↓') : ' ↕'));
      a.href=state.href;
      a.title='按'+t+(state.next==='asc'?'升序':'降序')+'排列全部检索结果';
      a.setAttribute('aria-label',a.title);
      if(state.active)a.classList.add('ac-sort-active');
      h.append(cell(c,a));
    });
    list.prepend(h);
    return true;
  }
  const canSort = location.pathname.replace(/\/$/, '') === '/works/search' || !!$('form.filters, form#work-filters, form#filters',main);
  if (!authorHomeRoute) for (const list of findWorkLists(main)) renderWorkList(list, location.href, canSort);
  // Use AO3's genuine edit-search page, preserving native autocomplete and search parameters.
  const searchForm = $('form.verbose.search',main);
  if(searchForm) searchForm.classList.add('ac-advanced');
  const edit = $$('a[href]',main).find(a=>{try {const u=new URL(a.href,location.href);return u.origin===location.origin && u.pathname==='/works/search' && u.searchParams.get('edit_search')==='true';}catch(_){return false;}});
  const filters = $('form.filters, form#work-filters, form#filters',main);
  if(main.classList.contains('ac-list') || edit) {
    let side=filters;
    if(filters) filters.classList.add('ac-filter');
    else if(edit) {
      side=el('aside','ac-search-side'); side.append(el('h3','','高级检索'));
      const fallback=link(edit);fallback.textContent='在原搜索页编辑条件 ↗';fallback.className='ac-search-original';side.append(fallback);
      const u=new URL(edit.href,location.href);u.searchParams.set('ac_sidebar','1');
      const frame=el('iframe');frame.title='AO3 原生高级检索';frame.src=u.href;frame.style.visibility='hidden';
      const revealFrame=()=>{frame.style.visibility='visible';};
      const frameTimeout=setTimeout(revealFrame,6000);
      frame.addEventListener('load',()=>{try{
        const doc=frame.contentDocument;if(!doc)return;const form=doc.querySelector('form.verbose.search');if(!form)return;
        form.target='_top';
        const embedded=doc.createElement('style');embedded.textContent=`
          html,body,#outer,#inner,#main{margin:0!important;padding:0!important;width:100%!important;min-width:0!important;max-width:none!important;background:#fff!important;color:#344154!important;font:12px/1.5 Arial,"Microsoft YaHei",sans-serif!important;box-sizing:border-box!important;}
          #header,#footer,#main>h2.heading,#main>ul.navigation,#main>ul.landmark{display:none!important;}
          form.verbose.search,form.verbose.search fieldset,form.verbose.search dl{width:auto!important;min-width:0!important;max-width:none!important;margin:0!important;padding:0!important;border:0!important;background:#fff!important;box-shadow:none!important;}
          form.verbose.search fieldset{margin-bottom:10px!important;}
          form.verbose.search legend{display:block!important;width:100%!important;box-sizing:border-box;background:#e3ebfa!important;color:#36475e!important;padding:8px!important;margin:0!important;border:0!important;box-shadow:none!important;font-weight:bold;}
          form.verbose.search dt,form.verbose.search dd{float:none!important;clear:both!important;display:block!important;width:auto!important;min-width:0!important;max-width:none!important;margin:0!important;padding:5px 8px!important;border:0!important;}
          form.verbose.search dt{padding-bottom:1px!important;color:#475a70!important;font-weight:600;}
          form.verbose.search dd{padding-top:2px!important;}
          form.verbose.search dd ul{margin:0!important;padding:0!important;}
          form.verbose.search dd li{display:block!important;float:none!important;margin:4px 0!important;white-space:normal!important;}
          form.verbose.search input:not([type=checkbox]):not([type=radio]):not([type=submit]),form.verbose.search select{box-sizing:border-box!important;width:100%!important;max-width:100%!important;min-width:0!important;border:1px solid #cbd6e5!important;border-radius:2px!important;box-shadow:none!important;background:#fff!important;font-size:12px!important;}
          form.verbose.search .submit{padding:6px 8px!important;text-align:right!important;margin:0!important;}
          form.verbose.search input[type=submit]{background:#1764dc!important;color:#fff!important;border:0!important;border-radius:2px!important;box-shadow:none!important;text-shadow:none!important;padding:6px 12px!important;}
          .autocomplete{max-width:100%!important;box-sizing:border-box!important;}
        `;doc.head.append(embedded);
        const names={'Work Info':'作品信息','Work Tags':'标签检索','Work Stats':'互动数据','Search':'检索设置'};
        $$('fieldset > legend',form).forEach(e=>{const t=Array.from(e.childNodes).find(n=>n.nodeType===3&&n.textContent.trim());if(t&&names[t.textContent.trim()])t.textContent=names[t.textContent.trim()]+' ';});
      }catch(_){/* original search link is always available */}finally{clearTimeout(frameTimeout);revealFrame();}});
      side.append(frame);
    }
    if(side) {
      const content=el('div','ac-list-main');
      side.remove();
      for(const n of Array.from(main.childNodes)) {if(n!==side)content.append(n);}
      main.append(side,content);main.classList.add('ac-list','ac-left');
      if(filters && filters.elements.namedItem('work_search[query]')) setupTagResults(content, filters);
      else if(edit) setupSearch(content, side, edit, null);

    }
  }

  if(searchForm && location.pathname==='/works/search') {
    main.classList.add('ac-search-entry');
    setupSearch(main, null, null, searchForm);
  }
  style.textContent += `
  html.academic .ac-search-top select.ac-query-scope {flex:0 0 auto!important;width:auto!important;min-width:108px!important;max-width:42%!important;margin:0!important;padding:0 12px!important;background:#fff!important;color:#333!important;border:0!important;border-right:1px solid #e2e5e9!important;border-radius:0!important;box-shadow:none!important;font:14px Arial,"Microsoft YaHei",sans-serif!important;cursor:pointer;}
  html.academic .ac-search-top select.ac-query-scope:focus-visible {outline:2px solid #1762e2;outline-offset:-2px;}
  @media(max-width:600px){html.academic .ac-search-top select.ac-query-scope {min-width:88px!important;padding:0 4px!important;font-size:12px!important;}}
  `;
  // Native tag/fandom/relationship/character indexes share the same filter form.
  function setupTagResults(content, form) {
    document.documentElement.classList.add('ac-search-ui','ac-tag-ui');
    const field = name => form.elements.namedItem('work_search['+name+']');
    const q = field('query');
    const heading = $(':scope > h2.heading, :scope > h2',content);
    const raw = txt(heading);
    const titleLink = heading && $('a[href]',heading);
    const scope = titleLink ? txt(titleLink) : raw.replace(/^.*?\bWorks?\s+in\s+/i,'') || '当前标签';
    const mast = el('section','ac-mast');
    const f = el('form','ac-search-top');f.method='get';f.action='/works/search';
    const group = el('div','ac-query-group');
    const searchScope=el('select','ac-query-scope');searchScope.setAttribute('aria-label','检索范围');
    for(const [value,label] of [['global','全站检索'],['tag','结果中检索']]){const option=el('option','',label);option.value=value;searchScope.append(option);}
    searchScope.value='global';group.append(searchScope);
    const query = el('input');query.type='search';query.name='work_search[query]';query.placeholder='输入检索词';query.setAttribute('aria-label','检索词');
    const search = el('button','','检索');search.type='submit';group.append(query,search);f.append(group);
    const settings=el('a','','检索设置');settings.href='#'+(form.id || (form.id='ac-native-filter'));settings.addEventListener('click',()=>{form.classList.add('ac-filter-open');});f.append(settings);mast.append(f);
    const tabs=el('nav','ac-tabs');tabs.setAttribute('aria-label','作品分类');mast.append(tabs);header.after(mast);
    function submit(){if(searchScope.value==='tag')q.value=query.value;if(typeof form.requestSubmit==='function')form.requestSubmit();else HTMLFormElement.prototype.submit.call(form);}
    searchScope.addEventListener('change',()=>{
      const within=searchScope.value==='tag';query.placeholder=within?'在当前标签中检索':'输入检索词';
      if(within && !query.value)query.value=q.value || '';
    });
    q.addEventListener('input',()=>{if(searchScope.value==='tag')query.value=q.value;});
    // Global searches use AO3's regular search endpoint, without tag or sidebar constraints.
    // Tag search, category and sort operations use the existing native filter form.
    f.addEventListener('submit',e=>{if(searchScope.value==='tag'){e.preventDefault();submit();}});
    const completion=field('complete');
    if(completion){
      const types=[['全部作品',''],['完结作品','T'],['连载作品','F']];
      const buttons=types.map(([label,value])=>{const b=el('button','',label);b.type='button';b.addEventListener('click',()=>{completion.value=value;submit();});tabs.append(b);return [b,value];});
      const refresh=()=>buttons.forEach(([b,v])=>b.setAttribute('aria-pressed',String(completion.value===v)));
      form.addEventListener('change',refresh);refresh();
    }else{tabs.append(el('span','ac-tag-tab-label','当前标签作品'));}
    const line=el('div','ac-result-line');const range=el('span','','检索范围：');
    range.append(titleLink ? link(titleLink) : el('strong','',scope));
    if(q.value)range.append('　检索词：',el('strong','',q.value));line.append(range);
    if(heading){const m=raw.match(/([\d,]+)\s*[-–]\s*([\d,]+)\s+of\s+([\d,]+)/i);const count=el('span','ac-found');if(m){count.append('共找到 ',el('strong','',m[3]),' 条结果　',m[1]+'–'+m[2]);}else count.textContent=raw;line.append(count);heading.hidden=true;heading.style.display='none';}
    const sort=el('div','ac-sort-line');const nav=$(':scope > ul.navigation.actions, :scope > ul.actions.navigation',content);
    if(nav){nav.classList.add('ac-tag-actions');sort.append(nav);}
    const ns=field('sort_column');if(ns && ns.options){sort.append(el('span','','排序：'));const select=el('select');select.setAttribute('aria-label','排序');for(const o of ns.options){const n=el('option','',o.textContent);n.value=o.value;select.append(n);}select.value=ns.value;select.addEventListener('change',()=>{ns.value=select.value;submit();});ns.addEventListener('change',()=>{select.value=ns.value;});sort.append(select);}
    content.prepend(line,sort);
  }

  function setupSearch(content, side, edit, directForm) {
    document.documentElement.classList.add('ac-search-ui');
    const params=new URLSearchParams(location.search);
    const frame=side && $('iframe',side);
    const mast=el('section','ac-mast');
    const f=el('form','ac-search-top'); f.method='get'; f.action='/works/search';
    const group=el('div','ac-query-group'); group.append(el('span','ac-query-label','主题'));
    const query=el('input');query.type='search';query.name='work_search[query]';query.placeholder='输入检索词';query.value=params.get(query.name)||'';query.setAttribute('aria-label','检索词');
    const b=el('button','','检索');b.type='submit'; group.append(query,b); f.append(group);
    if(edit){const a=link(edit);a.textContent='检索设置';f.append(a);}
    else {const a=el('a','','高级检索');a.href='#ac-native-search';directForm.id=directForm.id||'ac-native-search';a.href='#'+directForm.id;f.append(a);}
    mast.append(f);
    const tabs=el('nav','ac-tabs');tabs.setAttribute('aria-label','作品分类');mast.append(tabs);header.after(mast);
    function native(){try{return directForm || (frame && frame.contentDocument && $('form.verbose.search',frame.contentDocument));}catch(_){return null;}}
    function field(form,name){return form && form.elements.namedItem('work_search['+name+']');}
    function single(form){return form && $('input[type=checkbox][name="work_search[single_chapter]"]',form);}
    const types=[['总库','','0'],['单篇作品','','1'],['完结作品','T','0'],['连载作品','F','0']];
    const buttons=[];
    function refreshTabs(){const nf=native();const c=nf?field(nf,'complete')?.value:params.get('work_search[complete]');const one=nf?single(nf)?.checked:params.get('work_search[single_chapter]')==='1';buttons.forEach((x,i)=>x.setAttribute('aria-pressed',String(i===(one?1:c==='T'?2:c==='F'?3:0))));}
    function submitNative(form){if(typeof form.requestSubmit==='function')form.requestSubmit();else HTMLFormElement.prototype.submit.call(form);}
    function submit(changes={}) {
      const nf=native();
      if(nf && field(nf,'query')){
        field(nf,'query').value=query.value;
        if('complete' in changes && field(nf,'complete'))field(nf,'complete').value=changes.complete;
        if('single_chapter' in changes && single(nf))single(nf).checked=changes.single_chapter==='1';
        for(const key of ['sort_column','sort_direction'])if(key in changes && field(nf,key))field(nf,key).value=changes[key];
        if(frame)nf.target='_top';submitNative(nf);return;
      }
      const u=new URL('/works/search',location.origin);
      for(const [name,value] of new URLSearchParams(location.search))if(name.startsWith('work_search['))u.searchParams.append(name,value);
      u.searchParams.set('work_search[query]',query.value);
      for(const [name,value] of Object.entries(changes))u.searchParams.set('work_search['+name+']',value);
      location.assign(u.href);
    }
    f.addEventListener('submit',e=>{e.preventDefault();submit();});
    for(const [label,complete,one] of types){const t=el('button','',label);t.type='button';t.addEventListener('click',()=>submit({complete,single_chapter:one}));buttons.push(t);tabs.append(t);}
    let sortLine=null, sortSelect=null, sortDirection=null;
    function bindNative(){const nf=native();if(!nf)return;const currentParams=new URLSearchParams(location.search);for(const k of ['sort_column','sort_direction']){const v=currentParams.get('work_search['+k+']');const control=field(nf,k);if(v && control)control.value=v;}const nq=field(nf,'query');if(nq){nq.addEventListener('input',()=>{query.value=nq.value;});query.addEventListener('input',()=>{nq.value=query.value;});}nf.addEventListener('change',refreshTabs);refreshTabs();
      if(sortLine){const ns=field(nf,'sort_column'),nd=field(nf,'sort_direction');if(ns && nd){sortSelect.replaceChildren(...Array.from(ns.options,o=>{const option=el('option','',o.textContent);option.value=o.value;return option;}));sortSelect.value=ns.value;sortDirection.value=nd.value;sortLine.hidden=false;sortLine.style.display='';ns.addEventListener('change',()=>{sortSelect.value=ns.value;});nd.addEventListener('change',()=>{sortDirection.value=nd.value;});}}
    }
    if(edit){
      const summary=$(':scope > h4.heading',content), heading=$(':scope > h2.heading',content), count=$(':scope > h3.heading:not(.landmark)',content);
      const line=el('div','ac-result-line');const scope=el('span','','检索范围：总库　主题：');const term=el('strong','',query.value||'全部');scope.append(term);line.append(scope);
      if(count){const found=el('span','ac-found','共找到 ');const n=txt(count).match(/[\d,]+/)?.[0];found.append(el('strong','',n||txt(count)));if(n)found.append(' 条结果');const help=$('a',count);if(help){found.append(' ',link(help));}line.append(found);count.hidden=true;count.style.display='none';}
      if(heading && /search results/i.test(txt(heading))){heading.hidden=true;heading.style.display='none';}if(summary && /you searched for/i.test(txt(summary))){summary.hidden=true;summary.style.display='none';}
      const editNav=edit.closest('ul.navigation');if(editNav && $$('a',editNav).length===1){editNav.hidden=true;editNav.style.display='none';}
      sortLine=el('div','ac-sort-line');sortLine.hidden=true;sortLine.style.display='none';sortLine.append(el('span','','排序：'));
      sortSelect=el('select');sortSelect.setAttribute('aria-label','排序字段');sortDirection=el('select');sortDirection.setAttribute('aria-label','排序方向');for(const [v,l] of [['desc','降序'],['asc','升序']]){const o=el('option','',l);o.value=v;sortDirection.append(o);}
      const apply=el('button','','排序');apply.type='button';apply.addEventListener('click',()=>submit({sort_column:sortSelect.value,sort_direction:sortDirection.value}));sortLine.append(sortSelect,sortDirection,apply);content.prepend(line,sortLine);
    }
    if(frame){frame.addEventListener('load',bindNative);if(native())bindNative();}else bindNative();refreshTabs();
  }

  // v0.8: one user-initiated same-origin request; retain the already styled page.
  // No crawling, prefetching, automatic retries or challenge manipulation.
  if (canSort && main.classList.contains('ac-list')) {
    style.textContent += `
      html.academic .ac-sort-status {font:12px/1.5 Arial,"Microsoft YaHei",sans-serif;color:#526b89;padding:5px 10px;background:#f1f5fb;border:1px solid #dce5f1;margin:4px 0;}
      html.academic .ac-sort-status[hidden] {display:none!important;}
      html.academic .ac-sort-status a {margin-left:8px;color:#1762e2!important;}
      html.academic .ac-works[aria-busy=true] .ac-sort-heading {cursor:progress;}
    `;
    let busy=false, changedHistory=false;
    const status=el('div','ac-sort-status');status.hidden=true;status.setAttribute('role','status');
    const listArea=$('.ac-list-main',main)||main;
    const initialList=$('.ac-works',listArea);
    if(initialList) initialList.before(status);
    function syncSortControls(url) {
      const p=new URL(url).searchParams;
      const sortColumn=p.get('work_search[sort_column]'), sortDirection=p.get('work_search[sort_direction]');
      const forms= $$('form.filters, form#work-filters, form#filters',main);
      const frame=$('.ac-search-side iframe',main);
      try {const form=frame?.contentDocument?.querySelector('form.verbose.search');if(form)forms.push(form);}catch(_){}
      for(const form of forms) for(const [k,v] of [['sort_column',sortColumn],['sort_direction',sortDirection]]) {
        const control=form.elements.namedItem('work_search['+k+']');
        if(control && v!==null && 'value' in control){control.value=v;control.dispatchEvent(new Event('change',{bubbles:true}));}
      }
      const selects=$$('.ac-sort-line select',main);
      if(selects[0] && sortColumn!==null)selects[0].value=sortColumn;
      if(selects[1] && sortDirection!==null)selects[1].value=sortDirection;
      for(const a of $$('a[href]',main).concat($$('.ac-mast a[href]'))){
        const u=new URL(a.href,location.href);
        if(u.origin!==location.origin || u.pathname!=='/works/search' || u.searchParams.get('edit_search')!=='true')continue;
        if(sortColumn!==null)u.searchParams.set('work_search[sort_column]',sortColumn);
        if(sortDirection!==null)u.searchParams.set('work_search[sort_direction]',sortDirection);
        a.href=u.href;
      }
    }
    function failure(url, message) {
      status.hidden=false;status.replaceChildren(document.createTextNode(message));
      const a=el('a','','正常打开排序结果');a.href=url;status.append(a);
    }
    async function sortInPlace(url) {
      if(busy)return;
      const currentLists=$$('.ac-works',listArea);
      if(currentLists.length!==1){failure(url,'此页面无法无刷新排序。');return;}
      const oldList=currentLists[0];busy=true;status.hidden=false;status.textContent='正在排序…';oldList.setAttribute('aria-busy','true');
      const controller=new AbortController();const timer=setTimeout(()=>controller.abort(),20000);
      try {
        const res=await fetch(url,{method:'GET',credentials:'same-origin',signal:controller.signal,headers:{'Accept':'text/html'}});
        if(!res.ok)throw Error('HTTP '+res.status);
        const finalURL=new URL(res.url||url,location.href);
        if(finalURL.origin!==location.origin || finalURL.pathname!==location.pathname || finalURL.searchParams.get('work_search[sort_column]')!==new URL(url).searchParams.get('work_search[sort_column]'))throw Error('Unexpected response');
        const parsed=new DOMParser().parseFromString(await res.text(),'text/html');
        if(parsed.querySelector('#challenge-form,#cf-challenge-running,#cf-challenge,#challenge-stage,#challenge-platform,.cf-challenge') || /shields are up|just a moment|attention required/i.test(parsed.title) || Array.from(parsed.querySelectorAll('h1,h2')).some(h=>/^shields are up!?$/i.test(txt(h))))throw Error('Challenge');
        const remoteMain=parsed.querySelector('#main');
        if(!remoteMain)throw Error('Missing results');
        const remoteLists=findWorkLists(remoteMain);
        if(remoteLists.length!==1)throw Error('Unexpected results');
        const newList=document.importNode(remoteLists[0],true);
        newList.querySelectorAll('script,iframe,object,embed').forEach(n=>n.remove());
        if(!renderWorkList(newList,finalURL.href,true))throw Error('Could not style results');
        const oldPages=$$('ol.pagination,ul.pagination',listArea), newPages=$$('ol.pagination,ul.pagination',remoteMain);
        if(oldPages.length!==newPages.length)throw Error('Pagination changed');
        const importedPages=newPages.map(n=>document.importNode(n,true));
        // All validation and styling before any visible replacement.
        history.pushState({acSort:true},'',finalURL.href);changedHistory=true;
        oldList.replaceWith(newList);oldPages.forEach((n,i)=>n.replaceWith(importedPages[i]));
        const found=$('.ac-result-line .ac-found',listArea);
        if(found){
          const heading=remoteMain.querySelector(':scope > h2.heading, :scope > h2');
          const range=txt(heading).match(/([\d,]+)\s*[-–]\s*([\d,]+)\s+of\s+([\d,]+)/i);
          const count=txt(remoteMain.querySelector(':scope > h3.heading:not(.landmark)')).match(/[\d,]+/);
          if(range)found.replaceChildren('共找到 ',el('strong','',range[3]),' 条结果　',range[1]+'–'+range[2]);
          else if(count)found.replaceChildren('共找到 ',el('strong','',count[0]),' 条结果');
        }
        if(parsed.title)document.title=parsed.title;
        syncSortControls(finalURL.href);
        status.hidden=true;
      } catch(error) {
        console.warn('AO3 Academic Skin: sorting request not applied',error);
        failure(url,'未能无刷新载入排序结果（可能需要网站验证）。原列表已保留。');
      } finally {clearTimeout(timer);oldList.removeAttribute('aria-busy');busy=false;}
    }
    main.addEventListener('click',e=>{
      const a=e.target.closest?.('a.ac-sort-heading');
      if(!a || e.defaultPrevented || e.button!==0 || e.ctrlKey || e.metaKey || e.shiftKey || e.altKey)return;
      e.preventDefault();sortInPlace(a.href);
    });
    window.addEventListener('popstate',()=>{if(changedHistory)location.reload();});
  }


  function buildHomePage() {
    if (location.pathname.replace(/\/$/, '') !== '/works' || !$('.ac-works', main)) return;
    document.documentElement.classList.add('ac-home-ui');
    main.classList.add('ac-home-page');
  }

  function buildAuthorPage() {
    if (!authorHomeRoute) return;
    const home=$('.user.home',main);
    const authorHeader=home && $(':scope > .primary.header.module',home);
    const heading=authorHeader && $('h2.heading',authorHeader);
    if (!home || !authorHeader || !heading) return; // keep unknown layouts usable
    document.documentElement.classList.add('ac-author-ui');
    main.classList.add('ac-author-page');
    home.classList.add('ac-author-card','ac-author-native');
    authorHeader.classList.add('ac-author-native-head');
    const info=el('div','ac-author-native-info');
    const avatar=$(':scope > .icon',authorHeader);
    const actions=$(':scope > ul.navigation.actions',authorHeader);
    if(avatar)info.append(avatar);
    if(actions)info.append(actions); // retain native forms, links and event handlers
    if(info.childElementCount)authorHeader.append(info);
    const fandoms=$('#user-fandoms',home), works=$('#user-works',home);
    for(const [section,label] of [[fandoms,'作者关注领域'],[works,'作者文献'],[$('#user-series',home),'系列'],[$('#user-bookmarks',home),'收藏']]) {
      if(!section)continue;
      section.classList.add('ac-author-section');
      const h=$(':scope > h3.heading',section);if(h)h.textContent=label;
    }
    if(fandoms)fandoms.classList.add('ac-author-fandoms');
    // Move the existing dashboard navigation into the same card when it is a separate navigation element.
    const dashboard=$('#dashboard');
    if(dashboard && !dashboard.contains(main) && !dashboard.querySelector('form,input,textarea')) {
      dashboard.classList.add('ac-author-nav');
      if (!authorHeader.contains(dashboard)) authorHeader.after(dashboard);
    }
    // Profile previews may use plain ol/ul.index rather than ol.work.index.
    // Limit discovery to the author's native works section, not fandom or series lists.
    if (works) {
      for (const list of $$('ol,ul',works).filter(list => Array.from(list.children).some(row => row.matches('li.work.blurb')))) {
        renderWorkList(list, location.href, false, true);
      }
    }
    // No duplicate title, fake statistics, invented tabs or additional requests.
  }

  // v0.13: compact author identity, native dashboard and owned works preview.
  style.textContent += `
  html.academic.ac-author-ui #main .ac-author-native {padding:clamp(14px,2vw,26px)!important;min-height:0!important;}
  html.academic.ac-author-ui #main .ac-author-native-head {display:flex!important;flex-wrap:wrap!important;align-items:center!important;justify-content:space-between!important;gap:10px 20px!important;height:auto!important;min-height:0!important;margin:0 0 14px!important;}
  html.academic.ac-author-ui #main .ac-author-native-head h2.heading {flex:1 1 200px!important;margin:0!important;font-size:25px!important;}
  html.academic.ac-author-ui #main .ac-author-native-info {flex:0 1 auto!important;max-width:100%!important;box-sizing:border-box!important;padding:6px 8px!important;gap:8px!important;}
  html.academic.ac-author-ui #main .ac-author-native-info .icon {flex:0 0 34px!important;width:34px!important;height:34px!important;}
  html.academic.ac-author-ui #main .ac-author-native-info .icon img {width:34px!important;height:34px!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav {display:flex!important;flex-wrap:wrap!important;align-items:center!important;gap:5px 14px!important;margin:0 0 18px!important;padding:8px 0!important;height:auto!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav ul {display:flex!important;flex-wrap:wrap!important;align-items:center!important;gap:4px!important;max-width:100%!important;padding:0!important;margin:0!important;}
  html.academic.ac-author-ui #main #dashboard.ac-author-nav li a,html.academic.ac-author-ui #main #dashboard.ac-author-nav li .current {display:inline-block!important;padding:5px 8px!important;font-size:12px!important;line-height:1.3!important;white-space:normal!important;}
  html.academic.ac-author-ui #main .ac-author-section {margin-bottom:20px!important;}
  html.academic.ac-author-ui #main .ac-author-section > h3.heading {font-size:16px!important;font-weight:600!important;background:#edf2f8!important;padding:8px 10px!important;border-bottom:1px solid #dce5f1!important;margin:0 0 8px!important;}
  html.academic.ac-author-ui #main #user-works .ac-works {display:block!important;width:100%!important;overflow-x:auto!important;padding:0!important;list-style:none!important;}
  html.academic.ac-author-ui #main #user-works .ac-table-head {margin:0!important;border:0!important;list-style:none!important;box-shadow:none!important;}
  html.academic .ac-works > li.ac-work .ac-owner-management {display:flex!important;justify-content:flex-end!important;padding:0 10px 6px!important;box-sizing:border-box!important;min-width:0!important;}
  html.academic .ac-works > li.ac-work .ac-owner-management ul.actions {display:flex!important;flex-wrap:wrap!important;gap:5px!important;float:none!important;margin:0!important;padding:0!important;}
  html.academic .ac-works > li.ac-work .ac-owner-management ul.actions > li {float:none!important;margin:0!important;padding:0!important;}
  @media(max-width:650px){html.academic.ac-author-ui #main .ac-author-native-head {flex-direction:column!important;align-items:stretch!important;}html.academic.ac-author-ui #main .ac-author-native-head h2.heading {flex:0 0 auto!important;}html.academic.ac-author-ui #main .ac-author-native-info {width:100%!important;}}
  `;

  // Only restyle the server-rendered confirmation page. Never create a consent
  // link, change its destination, set preferences, or submit it automatically.
  function buildWarningPage() {
    if (!/^\/works\/\d+(?:\/chapters\/\d+)?\/?$/.test(location.pathname) || $('#chapters',main)) return;
    const proceed = $$('a[href]',main).find(a => {
      try {const u=new URL(a.href,location.href);return u.origin===location.origin && u.searchParams.get('view_adult')==='true';} catch (_) {return false;}
    });
    if (!proceed) return;
    document.documentElement.classList.add('ac-warning-ui');
    main.classList.add('ac-warning-page');
  }

  style.textContent += `
  /* v0.11: style the actual AO3 admin announcement and native dismiss control. */
  html.academic #outer #admin-banner {box-sizing:border-box!important;position:relative!important;inset:auto!important;float:none!important;clear:both!important;width:auto!important;max-width:100%!important;min-height:0!important;overflow:visible!important;margin:8px 16px 12px!important;padding:12px 48px 12px 16px!important;background:#edf3fc!important;color:#40536d!important;border:1px solid #c9d8ed!important;border-radius:2px!important;box-shadow:none!important;text-shadow:none!important;font:13px/1.6 Arial,"Microsoft YaHei",sans-serif!important;}
  html.academic #outer #admin-banner .userstuff {background:transparent!important;color:inherit!important;float:none!important;width:auto!important;max-width:100%!important;margin:0!important;padding:0!important;overflow-wrap:anywhere;}
  html.academic #outer #admin-banner .userstuff p {margin:0.25em 0!important;color:inherit!important;background:transparent!important;}
  html.academic #outer #admin-banner a {color:#245ca6!important;}
  html.academic #outer #admin-banner > form {position:static!important;float:none!important;width:auto!important;margin:0!important;padding:0!important;border:0!important;box-shadow:none!important;background:transparent!important;}
  html.academic #outer #admin-banner > p.submit,html.academic #outer #admin-banner > form > p.submit {position:absolute!important;top:7px!important;right:8px!important;left:auto!important;bottom:auto!important;width:auto!important;margin:0!important;padding:0!important;float:none!important;z-index:2;}
  html.academic #outer #admin-banner .submit .action {display:inline-flex!important;align-items:center;justify-content:center;box-sizing:border-box!important;width:28px!important;height:28px!important;min-width:28px!important;padding:0!important;margin:0!important;line-height:1!important;font:20px Arial,sans-serif!important;background:#fff!important;color:#365d98!important;border:1px solid #c4d3e7!important;border-radius:3px!important;box-shadow:none!important;text-shadow:none!important;cursor:pointer;}
  html.academic #outer #admin-banner .submit .action:focus-visible {outline:2px solid #1762e2!important;outline-offset:2px;}
  html.academic.ac-reading #main.ac-reader > #admin-banner {margin:0 0 14px!important;}
  html.academic.ac-warning-ui #main.ac-warning-page {background:#fff!important;max-width:1180px!important;margin:18px auto!important;padding:28px clamp(16px,5vw,72px)!important;}
  html.academic.ac-warning-ui #main.ac-warning-page .caution,html.academic.ac-warning-ui #main.ac-warning-page .notice {background:#edf3fc!important;color:#33445c!important;border:1px solid #b9cde7!important;box-shadow:none!important;padding:16px!important;line-height:1.7;}
  html.academic.ac-warning-ui #main.ac-warning-page .actions {margin:12px 0!important;}
  html.academic.ac-warning-ui #main.ac-warning-page .actions a {border:1px solid #a6bddd!important;background:#fff!important;color:#245ca6!important;box-shadow:none!important;text-shadow:none!important;}
  `;

  // v0.12: bookmarks use a different blurb structure from works.
  // Compact the existing records without requesting or altering any bookmark.
  style.textContent += `
  html.academic #main .ac-bookmark-list {margin:8px 0!important;padding:0!important;max-width:100%!important;overflow-x:auto!important;list-style:none!important;}
  html.academic #main .ac-bookmark-list > li.ac-bookmark-row {display:block!important;float:none!important;clear:both!important;width:auto!important;min-height:0!important;margin:0!important;padding:0!important;border:0!important;box-shadow:none!important;border-radius:0!important;background:#fff!important;list-style:none!important;}
  html.academic #main .ac-bookmark-list > li.ac-bookmark-row.ac-even {background:#f3f6f8!important;}
  html.academic #main .ac-bookmark-list > .ac-table-head {list-style:none!important;margin:0!important;border:0!important;}
  html.academic #main .ac-bookmark-row .ac-bookmark-note {font:11px/1.5 Arial,"Microsoft YaHei",sans-serif;color:#738198;margin-top:4px;overflow-wrap:anywhere;}
  html.academic #main .ac-bookmark-row .ac-original {box-sizing:border-box;clear:both;overflow:auto;max-width:100%;}
  html.academic #main .ac-bookmark-row .ac-original[hidden] {display:none!important;}
  html.academic #main .ac-bookmark-row .ac-original .user {background:#f5f7fa!important;border-color:#dce4ef!important;box-shadow:none!important;}
  html.academic #main .ac-bookmark-list > li.bookmark.blurb:not(.ac-bookmark-row) {background:#f5f7fa!important;border-color:#dce4ef!important;box-shadow:none!important;}
  `;
  function buildBookmarkLists() {
    // Covers author home, author bookmark index and other normal bookmark lists.
    const lists=new Set($$('li.bookmark.blurb',main).map(row=>row.parentElement).filter(n=>n && n.matches('ol,ul')));
    for(const list of lists) {
      if(list.classList.contains('ac-bookmark-list'))continue;
      let n=0;
      for(const row of Array.from(list.children)) {
        if(!row.matches('li.bookmark.blurb') || row.querySelector('.ac-bookmark-grid') || row.classList.contains('short'))continue;
        const head=$('.header h4.heading',row);
        const title=head && $$('a[href]',head).find(a=>{try{const u=new URL(a.href,location.href);return u.origin===location.origin && /^\/works\/\d+(?:\/chapters\/\d+)?\/?$/.test(u.pathname);}catch(_){return false;}});
        // Series, external and inaccessible entries retain their original layout.
        const stats=$('dl.stats',row);
        if(!title || !stats)continue;
        const original=el('div','ac-original');original.hidden=true;
        const grid=el('div','ac-grid ac-row ac-bookmark-grid');
        const titleBox=cell('ac-title',link(title));
        const user=$(':scope > .user, :scope > .bookmark.user, .user.module',row);
        if(user){
          const heading=$('h5.heading,h4.heading,.heading',user);
          const owner=heading && $$('a[href]',heading).find(a=>/\/users\//.test(a.getAttribute('href')||''));
          const date=$('.datetime',user);
          const note=el('div','ac-bookmark-note');
          if(owner){note.append('收藏者：',link(owner));}
          if(date){if(note.childNodes.length)note.append(' · ');note.append('收藏日期：'+txt(date));}
          if(note.childNodes.length)titleBox.append(note);
        }
        const author=cell('ac-author','');
        const authors=$$('a[rel="author"]',head);
        if(authors.length)authors.forEach((a,i)=>{if(i)author.append(', ');author.append(link(a));});
        else author.textContent=/anonymous/i.test(txt(head))?'Anonymous':'—';
        const fandom=cell('ac-fandom',txt($('.header h5.fandoms',row)).replace(/^Fandoms\s*:\s*/i,''));
        const symbols=cell('ac-symbols','');
        const source=$('.header .required-tags',row)||$('.required-tags',row);
        if(source){const copy=source.cloneNode(true);copy.removeAttribute('id');$$('[id]',copy).forEach(e=>e.removeAttribute('id'));symbols.append(copy);const labels=$$('[title]',source).map(e=>e.title).filter(Boolean);if(labels.length)symbols.title=labels.join(' · ');}
        const details=el('button','ac-more','展开');details.type='button';details.setAttribute('aria-expanded','false');
        details.addEventListener('click',()=>{original.hidden=!original.hidden;details.textContent=original.hidden?'展开':'收起';details.setAttribute('aria-expanded',String(!original.hidden));});
        grid.append(titleBox,author,fandom,cell('ac-date',txt($('.header .datetime',row))||'—'),cell('ac-words ac-num',stat(row,'words')),cell('ac-chapters ac-num',stat(row,'chapters')),cell('ac-kudos ac-num',stat(row,'kudos')),cell('ac-hits ac-num',stat(row,'hits')),symbols,cell('ac-action ac-num',details));
        // Keep all original bookmark data, warnings, notes, forms and actions.
        original.append(...Array.from(row.childNodes));row.append(grid,original);row.classList.add('ac-bookmark-row');if(n++%2===0)row.classList.add('ac-even');
      }
      if(!n)continue;
      list.classList.add('ac-bookmark-list');
      const h=el('li','ac-grid ac-table-head');h.setAttribute('role','presentation');
      [['ac-title','题名'],['ac-author','作者'],['ac-fandom','来源'],['ac-date','更新时间'],['ac-words','字数'],['ac-chapters','章节'],['ac-kudos','推荐'],['ac-hits','点击'],['ac-symbols','分类'],['ac-action','详情']].forEach(([c,t])=>h.append(cell(c,t)));
      list.prepend(h);
    }
  }

  buildHomePage();
  buildAuthorPage();
  buildWarningPage();
  buildBookmarkLists();

  if (/\/works\/\d+(?:\/chapters\/\d+)?\/?$/.test(location.pathname) && $('#workskin #chapters',main)) {
    main.classList.add('ac-reader');document.documentElement.classList.add('ac-reading');
    const bar=el('div','ac-reader-bar');bar.setAttribute('role','navigation');bar.setAttribute('aria-label','阅读器导航');
    const brand=el('a','ac-reader-brand');brand.href='/';const logo=$('#header .logo');if(logo && logo.tagName==='IMG'){const im=logo.cloneNode(true);im.removeAttribute('id');brand.append(im);}brand.append('AO3');bar.append(brand);
    const workTitle=txt($('#workskin > .preface > h2.title',main))||document.title;const title=el('span','ac-reader-bar-title',workTitle);title.title=workTitle;bar.append(title);
    const author=txt($('#workskin > .preface > h3.byline',main));if(author)bar.append(el('span','ac-reader-bar-author',author));
    function barButton(text,handler){const b=el('button','',text);b.type='button';b.addEventListener('click',handler);bar.append(b);return b;}
    const tocBtn=barButton('目录',()=>{const closed=document.documentElement.classList.toggle('ac-toc-closed');tocBtn.setAttribute('aria-expanded',String(!closed));});tocBtn.setAttribute('aria-expanded','true');
    barButton('顶部',()=>window.scrollTo({top:0,behavior:'smooth'}));
    const menu=barButton('网站菜单',()=>{const open=document.documentElement.classList.toggle('ac-site-menu');menu.setAttribute('aria-expanded',String(open));});menu.setAttribute('aria-expanded','false');document.body.append(bar);
    const workskin=$('#workskin',main), meta=$('dl.work.meta',main), preface=$('#workskin > .preface',main);
    // Place metadata below title and summary, only when the expected wrapper is safe to move.
    if(meta && preface && meta.parentElement.classList.contains('wrapper') && meta.parentElement.children.length===1) {
      const wrap=meta.parentElement;wrap.classList.add('ac-meta-wrap');preface.after(wrap);
      const labels={rating:'分级',warning:'内容警告',category:'类别',fandom:'来源',relationship:'人物关系',character:'人物',freeform:'关键词',language:'语言',series:'系列',collections:'合集',stats:'作品统计'};
      for(const dt of $$(':scope > dt',meta)){const k=Object.keys(labels).find(k=>dt.classList.contains(k));if(k && dt.children.length===0)dt.textContent=labels[k]+'：';}
      for(const mod of $$('.summary.module, .notes.module',preface)) {const h=$('h3.heading',mod),q=$('blockquote',mod);if(h&&q&&mod.children.length===2){mod.classList.add('ac-inline-meta');h.textContent=mod.classList.contains('summary')?'摘要：':'作者附注：';}}
    }
    const toc=el('nav','ac-toc');toc.setAttribute('aria-label','章节目录');toc.append(el('h3','','目录'));
    const chapters=$$('#chapters > .chapter[id]',workskin);
    const options=$$('#chapter_index select option',main);
    const workId=location.pathname.match(/\/works\/(\d+)/)?.[1];
    function tocLink(label,href){const a=el('a','',label);a.href=href;toc.append(a);}
    if(chapters.length>1) chapters.forEach((ch,i)=>tocLink(txt($('h3.title',ch))||`第 ${i+1} 章`,'#'+ch.id));
    else if(options.length>1 && workId) options.forEach((o,i)=>{if(/^\d+$/.test(o.value))tocLink(txt(o)||`第 ${i+1} 章`,`/works/${workId}/chapters/${o.value}#workskin`);});
    else if(chapters.length===1) tocLink(txt($('h3.title',chapters[0]))||'正文','#'+chapters[0].id);
    else tocLink('正文','#chapters');
    if(meta) {if(!meta.id)meta.id='ac-work-meta';const a=el('a','','作品信息');a.href='#'+meta.id;toc.insertBefore(a,toc.children[1]||null);}
    const tools=el('aside','ac-reader-tools');tools.setAttribute('aria-label','阅读工具');
    function tool(label,action){const b=el('button','',label);b.type='button';b.addEventListener('click',action);tools.append(b);}
    tool('正文',()=>$('#chapters',main)?.scrollIntoView({block:'start'}));
    if(meta)tool('作品信息',()=>meta.scrollIntoView({block:'start'}));
    const bookmark=$('.work.navigation .bookmark a.bookmark_form_placement_open',main);
    if(bookmark)tool('收藏',()=>bookmark.click());
    const kudos=$('#kudos, #kudos_form, form.kudos',main);
    if(kudos)tool('推荐',()=>kudos.scrollIntoView({block:'center'}));
    const comments=$('#show_comments_link_top a',main);
    if(comments)tool('评论',()=>{comments.click();const target=$('#comments',main);if(target)target.scrollIntoView({block:'start'});});
    main.prepend(toc,tools);main.classList.add('ac-toc-layout');
    // Keep original announcement and its actual AO3 dismissal form together.
    // Place it in the padded reader column, below the fixed toolbar.
    const adminBanner = $('#admin-banner');
    if (adminBanner && !main.contains(adminBanner)) main.prepend(adminBanner);
  }
  }
  function initialise() {
    try { applySkin(); }
    catch (error) { console.warn('AO3 Academic Skin: initialisation failed', error); }
    finally { releasePaintGuard(); }
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initialise, {once:true});
  else initialise();
})();
