<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#03060a">
<meta name="description" content="Fahim Islam - links, profile and personal details.">
<meta property="og:title" content="FAHIM ISLAM">
<meta property="og:description" content="Facebook, TikTok and CapCut templates.">
<meta property="og:image" content="https://i.ibb.co.com/W4H1Q7MG/IMG-20261202-202920-548.jpg">
<title>Fahim Islam</title>
<style>
/* =========================================================
   1. DESIGN TOKENS  (edit colors here)
   Every border on the page uses ONE solid color.
   ========================================================= */
:root{
  --bg:#02050a;
  --card:#060c13;
  --box:#09121b;
  --text:#e9f2ef;
  --muted:#86a095;

  --emerald:#19ff9c;      /* name + profile glow */
  --edge:#136b52;         /* default deep border */
  --edge-bold:#17906b;    /* bold border */

  --red:#c42a3a;  --blue:#2457d6;  --gold:#c79a14;  --green:#17906b;

  --r-lg:26px; --r-md:16px; --r-sm:12px;
  --font:"Segoe UI","Trebuchet MS",system-ui,-apple-system,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{-webkit-text-size-adjust:100%}
body{
  min-height:100vh;display:flex;justify-content:center;
  padding:max(18px,env(safe-area-inset-top)) 14px 44px;
  font-family:var(--font);color:var(--text);background:var(--bg);
  overflow-x:hidden;
}
a{color:inherit;text-decoration:none}
:focus-visible{outline:3px solid #fff;outline-offset:3px}

/* =========================================================
   2. AMBIENT LIGHTING  (soft red / blue / yellow / green)
   ========================================================= */
.glow{position:fixed;inset:0;z-index:-1;pointer-events:none;overflow:hidden}
.glow i{position:absolute;width:420px;height:420px;border-radius:50%;filter:blur(90px);opacity:.28;animation:drift 18s ease-in-out infinite alternate}
.glow i:nth-child(1){background:#ff2a45;top:-120px;left:-120px}
.glow i:nth-child(2){background:#2a6bff;top:12%;right:-160px;animation-delay:-4s}
.glow i:nth-child(3){background:#ffc928;bottom:6%;left:-170px;animation-delay:-8s;opacity:.18}
.glow i:nth-child(4){background:#19ff9c;bottom:-140px;right:-120px;animation-delay:-12s}
@keyframes drift{to{transform:translate(40px,30px) scale(1.12)}}

/* =========================================================
   3. CARD
   ========================================================= */
.card{
  width:100%;max-width:470px;position:relative;overflow:hidden;
  background:var(--card);
  border:3px solid var(--edge-bold);
  border-radius:var(--r-lg);
  box-shadow:0 0 0 1px #000,0 26px 70px rgba(0,0,0,.75);
  animation:enter .7s cubic-bezier(.2,.8,.2,1) both;
}
@keyframes enter{from{opacity:0;transform:translateY(18px)}}

/* ---------- Cover + profile photo ----------
   LOCAL FILES: put cover.jpg and profile.jpg beside index.html,
   then change the two src="..." values in the HTML below. */
.cover{height:176px;border-bottom:3px solid var(--edge-bold);background:#050d16;position:relative}
.cover img{width:100%;height:100%;object-fit:cover;display:block}
.cover::after{content:"";position:absolute;inset:auto 0 0 0;height:60px;background:linear-gradient(transparent,rgba(6,12,19,.85))}
.avatar{
  width:134px;height:134px;margin:-67px auto 0;position:relative;z-index:2;
  border-radius:50%;border:4px solid var(--emerald);background:var(--card);overflow:hidden;
  box-shadow:0 0 18px rgba(25,255,156,.6),0 0 52px rgba(25,255,156,.28);
}
.avatar img{width:100%;height:100%;object-fit:cover;display:block;border-radius:50%}

.inner{padding:18px 18px 26px}

/* ---------- Name (bright, NOT darkened) ---------- */
.name-box{
  text-align:center;padding:14px 10px;
  border:3px solid var(--emerald);border-radius:18px;
  background:rgba(25,255,156,.05);
  box-shadow:0 0 30px rgba(25,255,156,.2),inset 0 0 28px rgba(25,255,156,.09);
}
.name{font-size:clamp(28px,9vw,40px);font-weight:900;letter-spacing:.06em;line-height:1}
.name .first{color:#fff;text-shadow:0 0 14px rgba(255,255,255,.35)}
.name .last{color:var(--emerald);text-shadow:0 0 12px rgba(25,255,156,.9),0 0 32px rgba(25,255,156,.5)}

.status{display:flex;justify-content:center;align-items:center;gap:8px;margin-top:12px;font-size:13px;color:var(--muted)}
.status b{width:9px;height:9px;border-radius:50%;background:var(--emerald);box-shadow:0 0 10px var(--emerald);animation:pulse 2s infinite}
@keyframes pulse{50%{opacity:.35}}

.tags{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin:14px 0 2px}
.tag{--e:#fff;padding:6px 14px;font-size:13px;font-weight:700;background:#050a10;border-radius:999px;border:2px solid var(--e)}
.tag.r{--e:var(--red);color:#ff8d99}
.tag.b{--e:var(--blue);color:#8fb3ff}
.tag.y{--e:var(--gold);color:#ffd75a}
.tag.g{--e:var(--green);color:#7dffc8}

/* =========================================================
   4. APP BUTTONS  (signature hover / tap lighting kept)
   ========================================================= */
.apps{display:grid;gap:12px;margin-top:20px}
.app{
  --c:#fff;display:flex;align-items:center;gap:14px;padding:14px 16px;
  background:#09111a;border:2px solid #243242;border-radius:var(--r-md);
  font-weight:800;font-size:17px;
  transition:border-color .2s,box-shadow .2s,background .2s,transform .15s;
  -webkit-tap-highlight-color:transparent;
}
.app svg{width:30px;height:30px;flex:none;fill:var(--c)}
.app .go{margin-left:auto;font-size:22px;color:var(--c);transition:transform .2s}
.app:hover,.app:focus-visible,.app:active{
  border-color:var(--c);
  background:color-mix(in srgb,var(--c) 14%,#09111a);
  box-shadow:0 0 22px color-mix(in srgb,var(--c) 70%,transparent),inset 0 0 18px color-mix(in srgb,var(--c) 18%,transparent);
  transform:translateY(-2px);
}
.app:hover .go,.app:focus-visible .go{transform:translateX(4px)}
.fb{--c:#2f7bff}
.tt{--c:#25f4ee}
.tt:hover,.tt:focus-visible,.tt:active{box-shadow:0 0 22px rgba(37,244,238,.7),6px 0 20px rgba(254,44,85,.55),inset 0 0 18px rgba(37,244,238,.15)}
.cc{--c:#18e0d0}

/* =========================================================
   4b. TOUCH-TO-LIGHT  (same idea as the app buttons)
   Every block lights up in its own border color on hover,
   keyboard focus, or touch. Single-color border stays single.
   ========================================================= */
.info,.tag,.about,.name-box,.share{
  cursor:pointer;-webkit-tap-highlight-color:transparent;
  transition:border-color .2s,box-shadow .2s,background .2s,transform .15s;
}
.info:hover,.info.lit,.info:focus-visible,
.tag:hover,.tag.lit,.tag:focus-visible,
.about:hover,.about.lit,.about:focus-visible,
.share:hover,.share.lit,.share:focus-visible{
  border-color:color-mix(in srgb,var(--e) 55%,#fff);
  background:color-mix(in srgb,var(--e) 16%,var(--box));
  box-shadow:0 0 24px color-mix(in srgb,var(--e) 85%,transparent),inset 0 0 20px color-mix(in srgb,var(--e) 24%,transparent);
  transform:translateY(-2px);
}
.name-box:hover,.name-box.lit,.name-box:focus-visible{
  box-shadow:0 0 46px rgba(25,255,156,.55),inset 0 0 36px rgba(25,255,156,.2);
  transform:translateY(-2px);
}
.app.lit{
  border-color:var(--c);
  background:color-mix(in srgb,var(--c) 14%,#09111a);
  box-shadow:0 0 22px color-mix(in srgb,var(--c) 70%,transparent),inset 0 0 18px color-mix(in srgb,var(--c) 18%,transparent);
  transform:translateY(-2px);
}

/* =========================================================
   5. SECTIONS + INFO BOXES
   ========================================================= */
.sec{margin:30px 0 12px;font-size:19px;font-weight:800;padding-left:12px;border-left:5px solid var(--emerald)}

.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.info{
  --e:var(--edge);display:flex;align-items:center;gap:12px;
  background:var(--box);border:3px solid var(--e);border-radius:var(--r-sm);
  padding:12px 14px;box-shadow:inset 0 0 22px rgba(0,0,0,.6);
}
.info.wide{grid-column:1/-1}
.info svg{width:22px;height:22px;flex:none;fill:none;stroke:var(--e);stroke-width:2;stroke-linecap:round;stroke-linejoin:round;filter:brightness(1.6)}
.info small{display:block;font-size:12px;color:var(--muted);margin-bottom:2px}
.info b{font-size:16px;color:#fff;font-weight:700;line-height:1.3}
.c-green{--e:var(--green)} .c-blue{--e:var(--blue)} .c-red{--e:var(--red)} .c-gold{--e:var(--gold)} .c-deep{--e:var(--edge)}

.about{
  --e:var(--edge-bold);background:var(--box);border:3px solid var(--edge-bold);border-radius:18px;
  padding:20px 18px;line-height:1.75;font-size:16px;color:#cfe0da;
  box-shadow:inset 0 0 30px rgba(0,0,0,.65);
}
.about .grid{margin-top:16px}

.share{
  --e:var(--edge-bold);display:flex;justify-content:center;align-items:center;gap:8px;width:100%;margin-top:24px;
  padding:13px;font:700 15px var(--font);color:var(--text);cursor:pointer;
  background:#09111a;border:2px solid var(--edge-bold);border-radius:var(--r-md);transition:.2s;
}
.share:hover,.share:focus-visible{background:#0d1a26;box-shadow:0 0 18px rgba(23,144,107,.5)}
footer{text-align:center;margin-top:22px;font-size:13px;color:var(--muted)}

.toast{
  position:fixed;left:50%;bottom:28px;transform:translate(-50%,30px);opacity:0;
  background:#060c13;border:2px solid var(--emerald);color:#fff;padding:10px 18px;border-radius:999px;
  font-size:14px;font-weight:700;transition:.3s;pointer-events:none;
}
.toast.show{opacity:1;transform:translate(-50%,0)}

@media (max-width:380px){.grid{grid-template-columns:1fr}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<div class="glow" aria-hidden="true"><i></i><i></i><i></i><i></i></div>

<main class="card">

  <!-- COVER PHOTO  (local option: src="cover.jpg") -->
  <div class="cover">
    <img src="https://i.ibb.co.com/62BWD27/IMG-20261202-202927-494.jpg" alt="Cover photo" fetchpriority="high">
  </div>

  <!-- PROFILE PHOTO  (local option: src="profile.jpg") -->
  <div class="avatar">
    <img src="https://i.ibb.co.com/W4H1Q7MG/IMG-20261202-202920-548.jpg" alt="Fahim Islam">
  </div>

  <div class="inner">

    <div class="name-box">
      <h1 class="name"><span class="first">FAHIM</span> <span class="last">ISLAM</span></h1>
    </div>

    <!-- STATUS: edit the text or delete this line -->
    <p class="status"><b></b>Open for collaborations</p>

    <!-- TAGS: edit / add / remove -->
    <div class="tags">
      <span class="tag r">Content Creator</span>
      <span class="tag b">Student</span>
      <span class="tag y">Video Editor</span>
      <span class="tag g">CapCut Templates</span>
    </div>

    <!-- APP LINKS -->
    <nav class="apps" aria-label="Social links">
      <a class="app fb" href="https://www.facebook.com/share/1C7ETVMNNR/" target="_blank" rel="noopener noreferrer">
        <svg viewBox="0 0 24 24"><path d="M13.5 22v-8.2h2.8l.5-3.3h-3.3V8.4c0-.9.4-1.7 1.8-1.7h1.6V3.9S15.6 3.7 14.4 3.7c-2.6 0-4.2 1.5-4.2 4.3v2.5H7.4v3.3h2.8V22z"/></svg>
        Facebook <span class="go">→</span>
      </a>
      <a class="app tt" href="https://www.tiktok.com/@.fahimbrand?_r=1&_t=ZS-9BtTtG28VI9" target="_blank" rel="noopener noreferrer">
        <svg viewBox="0 0 24 24"><path d="M16.6 3c.3 2.3 1.6 3.7 3.9 3.9v3c-1.4.1-2.7-.3-3.9-1.1v5.6c0 3.6-2.6 5.8-5.6 5.8-3.1 0-5.5-2.4-5.5-5.4 0-3.3 2.8-5.7 6.2-5.3v3.1c-1.6-.4-3.1.5-3.1 2.2 0 1.3 1 2.3 2.3 2.3 1.4 0 2.4-1 2.4-2.7V3z"/></svg>
        TikTok <span class="go">→</span>
      </a>
      <a class="app cc" href="https://mobile.capcutshare.com/sv2/ZSsCcg2YR/" target="_blank" rel="noopener noreferrer">
        <svg viewBox="0 0 24 24"><path d="M3 8.5 12 3l9 5.5v7L12 21l-9-5.5zm4.5 1.2v4.6L12 17l4.5-2.7V9.7L12 7zM12 9.4l2.3 1.4v2.4L12 14.6l-2.3-1.4v-2.4z"/></svg>
        CapCut Templates <span class="go">→</span>
      </a>
    </nav>

    <!-- PERSONAL DETAILS: one box each, one border color each -->
    <h2 class="sec">Personal Details</h2>
    <div class="grid">
      <div class="info wide c-green">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21c1-4 4-6 8-6s7 2 8 6"/></svg>
        <div><small>Name</small><b>FAHIM ISLAM PORAN</b></div>
      </div>
      <div class="info c-blue">
        <svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M8 3v4M16 3v4"/></svg>
        <div><small>Birthday</small><b>29 April 2011</b></div>
      </div>
      <div class="info c-red">
        <svg viewBox="0 0 24 24"><path d="M12 3s6 6.5 6 11a6 6 0 0 1-12 0c0-4.500 6-11 6-11z"/></svg>
        <div><small>Blood</small><b>A+</b></div>
      </div>
      <div class="info wide c-gold">
        <svg viewBox="0 0 24 24"><path d="M2 9l10-5 10 5-10 5z"/><path d="M6 11.500V16c0 1.500 3 3 6 3s6-1.500 6-3v-4.500"/></svg>
        <div><small>School</small><b>Char Abababil SC High School</b></div>
      </div>
      <div class="info wide c-deep">
        <svg viewBox="0 0 24 24"><path d="M4 5h10a3 3 0 0 1 3 3v12H7a3 3 0 0 1-3-3z"/><path d="M17 8h3v12h-3"/></svg>
        <div><small>Class</small><b>Ten</b></div>
      </div>
    </div>

    <!-- ABOUT ME / ADDITIONAL INFO -->
    <h2 class="sec">About Me</h2>
    <section class="about">
      <!-- EDIT HERE: write your bio. Add more <p> lines any time. -->
      <p>Hi, I'm Fahim. I make videos and share CapCut templates. Follow me on TikTok and Facebook for new work.</p>

      <!-- EDIT HERE: copy one .info box per extra detail.
           Colors: c-green  c-blue  c-red  c-gold  c-deep
           Add class "wide" to make a box full width. -->
      <div class="grid">
        <div class="info wide c-blue"><div><small>Hobby</small><b>Video editing</b></div></div>
        <div class="info wide c-gold"><div><small>Contact</small><b>Add your email or number here</b></div></div>
      </div>
    </section>

    <button class="share" id="share" type="button">Copy profile link</button>
    <footer>© <span id="yr">2026</span> Fahim Islam</footer>
  </div>
</main>

<div class="toast" id="toast" role="status">Link copied</div>

<script>
/* Touch-to-light: makes phones light up blocks the moment they are touched */
document.querySelectorAll('.app,.info,.tag,.about,.name-box,.share').forEach(el => {
  if (!el.matches('a,button')) el.tabIndex = 0;          // keyboard focus too
  const on  = e => { e.stopPropagation(); el.classList.add('lit'); }; // inner box lights alone
  const off = () => setTimeout(() => el.classList.remove('lit'), 380); // visible flash on quick taps
  el.addEventListener('pointerdown', on);
  ['pointerup','pointercancel','pointerleave','blur'].forEach(ev => el.addEventListener(ev, off));
});

/* Footer year + copy-link button */
document.getElementById('yr').textContent = new Date().getFullYear();
const toast = document.getElementById('toast');
document.getElementById('share').addEventListener('click', async () => {
  const url = location.href;
  try {
    if (navigator.share) { await navigator.share({ title: 'Fahim Islam', url }); return; }
    await navigator.clipboard.writeText(url);
    toast.textContent = 'Link copied';
  } catch (e) { toast.textContent = 'Copy the link from the address bar'; }
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 1800);
});
</script>
</body>
</html>

