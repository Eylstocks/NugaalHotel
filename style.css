:root{--slate:#27303b;--slate2:#1d242d;--amber:#d9a01e;--amber-ink:#7a5409;--edge:#a87614;--bg:#f6f1e7;--card:#fffaf0;--sand:#efe7d8;--ink:#1f2630;--mute:#5b6470;--line:#ddd3bf;--wa:#d9a01e;--wa-ink:#1d242d;--serif:"Playfair Display",Georgia,"Times New Roman",serif;color-scheme:light}
*,*::before,*::after{box-sizing:border-box}
html{scroll-padding-top:calc(72px + env(safe-area-inset-top,0px));scroll-behavior:smooth;background:var(--bg)}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
h1,h2,h3{font-family:var(--serif);font-weight:700;line-height:1.2;margin:0}
a{color:inherit}
.wrap{max-width:960px;margin:0 auto;padding:0 20px}

/* Top bar (PC only) */
.topbar{display:none;background:var(--sand);color:var(--ink);font-size:14px}
.topbar .wrap{display:flex;justify-content:space-between;align-items:center;gap:16px;min-height:36px}
.topbar b{color:var(--amber-ink);margin-left:14px}

/* Header */
header{position:sticky;top:0;z-index:20;background:#fffdf8;color:var(--ink);border-bottom:1px solid var(--line);padding-top:env(safe-area-inset-top,0px)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:64px}
.brand{display:inline-flex;align-items:center;gap:8px;min-width:0;font:700 17px var(--serif);color:var(--amber-ink);text-decoration:none;letter-spacing:.02em}
.brand img{height:34px;width:auto;display:block;flex:none}
.bn{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.actions{display:flex;align-items:center;gap:8px;flex:none}
.dnav{display:none}

/* Buttons */
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:48px;padding:0 22px;border-radius:8px;font-weight:700;font-size:16px;text-decoration:none;border:2px solid transparent;cursor:pointer}
.btn:focus-visible,a:focus-visible,summary:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
.wa{background:var(--wa);color:var(--wa-ink)}
.wa:hover{background:#e6ad2a}
.wa:focus-visible{outline:3px solid #fff;outline-offset:2px;box-shadow:0 0 0 6px #1d242d}
.call{border-color:var(--amber);color:var(--amber)}
main .call{color:var(--amber-ink);border-color:var(--edge)}
main .wa,#bk-form .wa{border-color:var(--edge)}
.bar .btn{min-height:44px;padding:0 12px;font-size:15px}
.bar .long{display:none;margin-right:.3em}

/* Language switch */
.lang{display:inline-flex;align-items:center;justify-content:center;min-width:44px;height:44px;padding:0 10px;border:2px solid var(--edge);border-radius:8px;color:var(--ink);text-decoration:none;font-weight:700;font-size:14px}
.lang:hover{background:var(--sand)}
.lg-l{display:none}

/* Phone menu */
.mnav summary{list-style:none;display:grid;place-items:center;width:44px;height:44px;border:2px solid var(--edge);border-radius:8px;cursor:pointer}
.mnav summary::-webkit-details-marker{display:none}
.mnav summary span,.mnav summary span::before,.mnav summary span::after{display:block;width:20px;height:2px;background:var(--ink);border-radius:2px;content:""}
.mnav summary span{position:relative}
.mnav summary span::before{position:absolute;top:-6px}
.mnav summary span::after{position:absolute;top:6px}
.panel{position:absolute;left:0;right:0;top:100%;background:#fffdf8;border-top:1px solid var(--line);padding:6px 20px 14px;box-shadow:0 12px 24px rgba(60,45,15,.16)}
.panel a{display:flex;align-items:center;min-height:52px;color:var(--ink);text-decoration:none;font-size:18px;border-bottom:1px solid var(--line)}
.panel a:last-child{border-bottom:0;color:var(--amber-ink);font-weight:700}

/* Hero: clear photo with the text on a white card */
.hero{--hh:min(100vw,54vh);position:relative;background:var(--bg);padding-bottom:8px}
@supports (height:1svh){.hero{--hh:min(100vw,54svh)}}
.slides{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;outline:0}
.slides::-webkit-scrollbar{display:none}
.slides picture{display:contents}
.slides img{display:block;flex:0 0 100%;width:100%;height:var(--hh);object-fit:cover;object-position:50% 20%;scroll-snap-align:start;background:var(--sand)}
.slides:focus-visible{outline:3px solid var(--amber);outline-offset:-3px}
.hs{display:none;position:absolute;bottom:28px;z-index:2;place-items:center;width:48px;height:48px;border:0;border-radius:50%;background:rgba(255,253,248,.94);color:var(--ink);font-size:30px;line-height:1;cursor:pointer;box-shadow:0 2px 10px rgba(0,0,0,.2)}
.hs:hover{background:var(--amber)}
.hs:focus-visible,.dots button:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
.hs-p{left:24px}.hs-n{left:84px}
.dots{position:absolute;left:50%;top:calc(var(--hh) - 74px);transform:translateX(-50%);z-index:2;display:flex;padding:0 6px;border-radius:14px;background:rgba(255,253,248,.9)}
.dots button{display:grid;place-items:center;width:28px;height:28px;padding:0;border:0;background:none;cursor:pointer}
.dots button::before{content:"";display:block;width:8px;height:8px;border-radius:4px;background:#8f8167;transition:width .25s,background .25s}
.dots button[aria-current="true"]::before{width:22px;background:var(--edge)}
.intro{position:relative;z-index:1;margin-top:-32px}
.card{padding:24px 22px;background:#fffdf8;border:1px solid var(--line);border-radius:14px;box-shadow:0 10px 30px rgba(60,45,15,.14)}
.intro h1{font-size:clamp(25px,7.2vw,38px)}
.intro .hl{margin:14px 0 12px;padding-left:14px;border-left:3px solid var(--amber);color:var(--mute);font-size:16px}
.intro .hl strong{display:block;font:700 clamp(28px,8vw,36px)/1.15 var(--serif);color:var(--amber-ink)}
.intro .lead{margin:0 0 20px;color:var(--mute);font-size:16px}
.cta{display:flex;flex-wrap:wrap;gap:12px}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.intro h1,.intro .hl,.intro .lead,.intro .cta{opacity:0;animation:rise .9s ease-out forwards}
.intro h1{animation-delay:.05s}.intro .hl{animation-delay:.3s}.intro .lead{animation-delay:.55s}.intro .cta{animation-delay:.8s}

/* Sections: label, title with gold line, spacing */
section{padding:56px 0}
.eyebrow{margin:0 0 8px;font-size:13px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:var(--amber-ink)}
h2{font-size:clamp(26px,5vw,34px);margin-bottom:14px}
main h2::after,.pagehead h1::after,.about h1::after{content:"";display:block;width:48px;height:3px;margin-top:14px;background:var(--amber);border-radius:2px}
.sub{color:var(--mute);margin:0 0 30px}
.alt{background:var(--sand);border-block:1px solid var(--line)}

/* White band */
.bright{background:#fffefb;border-block:1px solid var(--line)}
.bright+.alt{border-top:0}

/* Rooms */
.room{display:grid;gap:14px;padding:22px 0;border-top:1px solid var(--line)}
.room:last-of-type{border-bottom:1px solid var(--line)}
.room h3{font-size:22px}
.bed{margin:2px 0 0;color:var(--mute);font-size:16px}
.price{font:700 22px var(--serif);color:var(--amber-ink);margin-top:6px}
.price small{font:400 15px system-ui,sans-serif;color:var(--mute)}
.spec{list-style:none;margin:10px 0 12px;padding:0;display:grid;gap:4px}
.spec li{display:flex;align-items:center;gap:10px}
.spec li::before{content:"";width:6px;height:6px;border-radius:50%;background:var(--amber);flex:none}
.room p.upsell{margin:0 0 14px;color:var(--mute);font-size:16px}
.upsell a{color:var(--amber-ink);font-weight:700}
.room img,.team img,.about img{display:block;width:100%;height:auto;aspect-ratio:3/2;object-fit:cover;border-radius:6px}

/* Room photos: swipe on phones, arrows on larger screens */
.rs{position:relative;min-width:0;border-radius:6px;overflow:hidden}
.rs-t{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;outline:0}
.rs-t::-webkit-scrollbar{display:none}
.rs .rs-t img{flex:0 0 100%;scroll-snap-align:start;scroll-snap-stop:always;border-radius:0}
.rs-t:focus-visible{outline:3px solid var(--amber);outline-offset:-3px}
.rs-b{display:none;position:absolute;top:50%;margin-top:-22px;place-items:center;width:44px;height:44px;padding:0;border:0;border-radius:50%;background:rgba(18,23,29,.55);color:#fff;font-size:28px;line-height:1;cursor:pointer}
.rs-b:hover{background:rgba(18,23,29,.8)}
.rs-b:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
.rs-p{left:12px}.rs-n{right:12px}
.rs-d{position:absolute;left:50%;bottom:10px;transform:translateX(-50%);display:flex;gap:7px;padding:7px 10px;border-radius:12px;background:rgba(18,23,29,.55);pointer-events:none}
.rs-d i{width:8px;height:8px;border-radius:4px;background:rgba(255,255,255,.65);transition:width .25s,background .25s}
.rs-d i.on{width:20px;background:var(--amber)}

/* In every room */
.inc{margin-top:32px;padding:24px 22px;background:#fffdf8;border:1px solid var(--line);border-radius:10px}
.inc h3{font-size:22px;margin-bottom:16px}
.inc h4{margin:0;font-size:16px}
.inc-g{display:grid;gap:18px}
.inc .spec{margin-bottom:0;gap:6px 18px}
.inc-g>div:first-child .spec{grid-template-columns:1fr 1fr}

/* Facility cards */
.fac{list-style:none;margin:0;padding:0;display:grid;gap:14px}
.fac li{padding:20px;border:1px solid var(--line);border-radius:10px;background:var(--bg)}
.fac svg{display:block;width:30px;height:30px;color:var(--edge);margin-bottom:12px}
.fac h3{font-size:19px;margin-bottom:4px}
.fac p{margin:0;color:var(--mute);font-size:16px}

/* Gallery */
.g{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin:0;padding:0}
.g figure{margin:0;cursor:zoom-in;border-radius:6px}
.g figure:focus-visible{outline:3px solid var(--amber);outline-offset:3px}
.g img{display:block;width:100%;height:auto;aspect-ratio:4/3;object-fit:cover;border-radius:6px}
.g figcaption{font-size:15px;color:var(--mute);margin-top:6px}

/* Photo viewer */
#lb{width:100%;height:100%;max-width:none;max-height:none;margin:0;padding:64px 12px 24px;background:transparent;color:#fff;border-radius:0;overflow:hidden}
#lb[open]{display:flex;flex-direction:column;align-items:center;justify-content:center}
#lb::backdrop{background:rgba(10,14,19,.94)}
#lb img{display:block;max-width:100%;max-height:calc(100% - 48px);object-fit:contain;border-radius:6px}
#lb p{margin:12px 0 0;color:#e6eaef;font-size:16px;text-align:center}
.lb-btn{position:absolute;display:grid;place-items:center;width:48px;height:48px;border:0;border-radius:50%;background:rgba(255,255,255,.16);color:#fff;font-size:28px;line-height:1;cursor:pointer}
.lb-btn:hover{background:rgba(255,255,255,.28)}
.lb-btn:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
.lb-x{top:calc(12px + env(safe-area-inset-top,0px));right:12px}
.lb-p,.lb-n{top:50%;transform:translateY(-50%)}
.lb-p{left:12px}
.lb-n{right:12px}

/* Team, about, contact */
.team,.about{display:grid;gap:20px;align-items:center}
.team p,.about p{color:var(--mute);max-width:46ch;margin:8px 0 0}
.about p{color:var(--ink);margin:0 0 14px}
.about h1{font-size:clamp(28px,6vw,40px);margin-bottom:18px}
.pagehead{padding:48px 0 8px}
.pagehead h1{font-size:clamp(28px,6vw,40px);margin-bottom:14px}
.pagehead p{color:var(--mute);margin:0 0 20px;max-width:46ch}
.fb{text-align:center}
.fb h2::after{margin-left:auto;margin-right:auto}
.fb p{color:var(--mute);margin:0 auto 22px;max-width:46ch}
.vis{margin:0 0 28px}
.vis .rs-t img{display:block;width:100%;height:auto;aspect-ratio:4/3;object-fit:cover;object-position:45% 50%}
.vis p{margin:8px 0 0;color:var(--mute);font-size:15px}
.facts{display:grid;gap:14px;margin:0 0 24px;padding:0;list-style:none}
.facts b{display:block}
.map{display:block;width:100%;height:340px;border:0;border-radius:8px;margin-top:24px;background:var(--line)}

/* Footer and floating button */
footer{background:var(--sand);color:var(--mute);border-top:1px solid var(--line);padding:32px 0 40px;text-align:center;font-size:15px}
footer img{width:150px;height:auto;margin:0 auto 16px;display:block}
footer nav{display:flex;flex-wrap:wrap;justify-content:center;gap:4px 18px;margin-bottom:14px}
footer nav a{display:inline-flex;align-items:center;min-height:44px;color:var(--ink);text-decoration:none;font-weight:700}
.float{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:30;box-shadow:0 4px 16px rgba(60,45,15,.28);min-height:54px}
.js .float{transition:opacity .2s,transform .2s}
.js .float:not(.show){opacity:0;pointer-events:none;transform:translateY(12px)}

/* Booking panel */
dialog{border:0;padding:0;border-radius:12px;background:var(--card);color:var(--ink);width:min(92vw,420px);max-height:92vh;overflow:auto}
dialog::backdrop{background:rgba(10,14,19,.7)}
#bk-form{padding:22px}
#bk-form h2{font-size:24px;margin:0 0 6px}
.bk-note{color:var(--mute);margin:0 0 16px}
#bk-form label{display:block;font-weight:700;font-size:15px;margin:14px 0 6px}
#bk-form input,#bk-form select{width:100%;min-height:48px;padding:0 12px;font:inherit;font-size:16px;color:var(--ink);background:var(--bg);border:1px solid #8f8167;border-radius:8px}
.bk-sum{margin:16px 0;color:var(--mute);min-height:1.6em}
.bk-sum.err{color:#c2410c;font-weight:700}
#bk-form .btn{width:100%}
.bk-cancel{display:block;width:100%;min-height:44px;margin-top:8px;background:none;border:0;color:var(--mute);font:inherit;cursor:pointer;text-decoration:underline}

/* Scroll animation (switched on by site.js) */
.rv-on main section .wrap>*{opacity:0;transform:translateY(18px);transition:opacity .7s ease-out,transform .7s ease-out}
.rv-on main section .wrap>.in{opacity:1;transform:none}

/* Links inside facility cards */
.fac p a{color:var(--amber-ink);font-weight:700}

/* What's nearby */
.near{list-style:none;margin:0;padding:0;display:grid;gap:14px}
.near li{padding:20px;background:var(--card);border:1px solid var(--line);border-radius:10px}
.near svg{display:block;width:28px;height:28px;color:var(--edge);margin-bottom:10px}
.near h3{font-size:19px;margin-bottom:4px}
.near p{margin:0;color:var(--mute);font-size:16px}

/* Menu page */
.mtabs{position:sticky;top:calc(64px + env(safe-area-inset-top,0px));z-index:10;background:var(--bg);border-bottom:1px solid var(--line)}
.mtabs .wrap{display:grid;grid-template-columns:repeat(6,1fr);gap:8px;padding-top:10px;padding-bottom:10px}
.mtab{grid-column:span 2;display:inline-flex;align-items:center;justify-content:center;min-height:42px;padding:0 8px;border:2px solid var(--edge);border-radius:999px;color:var(--amber-ink);font-weight:700;font-size:14px;text-decoration:none;white-space:nowrap}
.mtab:nth-child(n+4){grid-column:span 3}
.mtab[aria-selected="true"]{background:var(--amber);border-color:var(--amber);color:var(--wa-ink)}
.mbody{padding-top:24px}
.mphoto{display:block;width:100%;height:auto;aspect-ratio:16/9;object-fit:cover;border-radius:8px;margin:0 0 8px}
main h2.msec{font:700 13px system-ui,sans-serif;letter-spacing:.14em;text-transform:uppercase;color:var(--amber-ink);margin:28px 0 6px}
main h2.msec::after{display:none}
.mlist{list-style:none;margin:0;padding:0}
.mlist li{display:flex;align-items:baseline;gap:8px;padding:9px 0;font-size:17px}
.mlist .md{flex:1;min-width:16px;border-bottom:2px dotted var(--line)}
.mlist .mp{font-weight:700;white-space:nowrap}
.mnote{margin:4px 0 0;color:var(--mute);font-size:15px;font-style:italic}
.mmsg{color:var(--mute)}
.mfine{margin:28px 0 0;color:var(--mute);font-size:15px}
.mask{margin-top:28px;padding:22px;background:var(--card);border:1px solid var(--line);border-radius:10px}
main .mask h2{font-size:22px;margin:0 0 16px}
main .mask h2::after{display:none}

@media (min-width:760px){
.mtabs .wrap{display:flex;justify-content:center}
.mtab{padding:0 18px;font-size:15px;min-height:44px}
.mpanel:not([hidden]){display:grid;grid-template-columns:1fr 1fr;column-gap:48px;align-items:start}
.mpanel .mphoto{grid-column:1/-1;aspect-ratio:21/9}
.mask{display:flex;align-items:center;justify-content:space-between;gap:20px}
main .mask h2{margin:0}
}

/* Larger screens */
@media (max-width:399px){.bar{gap:8px}.actions{gap:6px}.brand{gap:6px;font-size:16px}.lang{min-width:40px;padding:0 6px;font-size:13px}.bar .btn{padding:0 10px;font-size:14px}}
@media (max-width:374px){.brand{font-size:15px;letter-spacing:0}.brand img{height:30px}.bar .btn{padding:0 8px}.lang{min-width:36px;padding:0 4px}}
@media (min-width:400px){.brand{font-size:20px}.brand img{height:40px}.bar .btn{padding:0 16px}}
@media (min-width:420px){.bar .long{display:inline}}
@media (min-width:560px){.fac,.near{grid-template-columns:repeat(2,1fr)}}
@media (min-width:760px){
.topbar{display:block}
.topbar .wrap,header .wrap,.intro .wrap{max-width:1240px}
.hero{--hh:clamp(420px,calc(100vh - 228px),720px);padding-bottom:0}
.slides img{object-position:50% 50%}
.slides .hero-front{object-position:40% 30%}
.slides .hero-night{object-position:25% 55%}
.vis .rs-t img{aspect-ratio:16/9}
.hs{bottom:auto;top:calc(var(--hh) - 76px)}
.dots{top:calc(var(--hh) - 66px);left:148px;transform:none}
/* Text strip below the photo */
.intro{margin:0;background:#fffdf8;border-bottom:1px solid var(--line)}
.card{display:grid;grid-template-columns:1fr auto auto;gap:4px 36px;align-items:center;padding:24px 0;background:none;border:0;border-radius:0;box-shadow:none}
.card h1{grid-column:1;grid-row:1}
.card h1 br{display:none}
.card .lead{grid-column:1;grid-row:2;margin:0}
.card .hl{grid-column:2;grid-row:1/3;margin:0}
.card .cta{grid-column:3;grid-row:1/3}
.intro h1{font-size:clamp(26px,2.6vw,35px)}
.dnav{display:flex;gap:6px;margin-left:auto;margin-right:14px}
.dnav a{display:inline-flex;align-items:center;min-height:44px;padding:0 12px;color:var(--ink);text-decoration:none;font-weight:600}
.dnav a:hover{color:var(--amber-ink);text-decoration:underline;text-underline-offset:6px;text-decoration-thickness:2px}
.lg-l{display:inline}.lg-s{display:none}
.bar{justify-content:flex-start}
.mnav{display:none}
section{padding:80px 0}
.pagehead{padding:64px 0 8px}
a.call[href^="tel:"]{display:none}
.facts a[href^="tel:"]{pointer-events:none;text-decoration:none}
.room{grid-template-columns:minmax(0,480px) 1fr;gap:32px;align-items:center}
.room img,.team img,.about img{aspect-ratio:16/10}
.fac,.near{grid-template-columns:repeat(3,1fr);gap:18px}
.g{grid-template-columns:repeat(3,1fr);gap:18px}
.inc{padding:28px 32px}
.inc-g{grid-template-columns:2fr 1fr;gap:40px}
.team,.about{grid-template-columns:1fr 1fr;gap:36px}
.facts{grid-template-columns:repeat(2,1fr)}
.lb-p{left:24px}.lb-n{right:24px}
.hs,.rs-b{display:grid}
}
@media (prefers-reduced-motion:reduce){
html{scroll-behavior:auto}
.intro h1,.intro .hl,.intro .lead,.intro .cta{animation:none;opacity:1}
}
