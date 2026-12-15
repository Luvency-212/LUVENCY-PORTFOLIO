<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="史羽梵 · 作品集：内容、视觉与影像">
<title>史羽梵 · 作品集</title>

<!-- 字体：MiSans 优先，无衬线；在线兜底 Noto Sans SC（失败时回退系统字体） -->
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;600;700&display=swap">

<style>
  /* ============================================================
     【怎么改这个网站 · 速览】
     1. 改文字：往下拉到 <script> 里的 PROFILE（简介/自荐/联系）、
        WORKS（作品）、INTERNSHIPS（实习）三个数据区，只改引号里的文字。
     2. 换图片：把图片放进 assets/ 文件夹，再把路径填到对应 cover / gallery。
     3. 改配色：只改下面 :root 里的变量即可，全站联动。
     4. 加一件作品：复制 WORKS 里任意一段，改 id、标题、路径即可。
     ============================================================ */
  :root{
    /* 配色（深色体系，想换主色改 --accent 即可） */
    --bg:#0b0b0b;
    --bg-elevated:#101010;
    --border:#1c1c1c;
    --border-hover:#333;
    --text:#e8e8e8;
    --text-dim:#6f6f6f;
    --text-faint:#3a3a3a;
    --accent:#7692FF;
    --accent-soft:rgba(118,146,255,.12);

    --max:1280px;
    --sans:"MiSans","Source Han Sans SC","Source Han Sans CN","Noto Sans SC","Noto Sans CJK SC","PingFang SC","Hiragino Sans GB","Microsoft YaHei",-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
    --ease:cubic-bezier(.25,.46,.45,.94);
    --ease-out:cubic-bezier(.16,1,.3,1);
  }

  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{background:var(--bg);color:var(--text);font-family:var(--sans);font-size:15px;line-height:1.7;-webkit-font-smoothing:antialiased;text-rendering:optimizeLegibility}
  a{color:inherit;text-decoration:none}
  img{display:block;max-width:100%}
  .wrap{max-width:var(--max);margin:0 auto;padding:0 32px}

  /* ── 按钮 ───────────────────────── */
  .btn{display:inline-flex;align-items:center;gap:8px;padding:9px 18px;border:1px solid var(--border-hover);border-radius:999px;font-size:11px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;background:transparent;color:var(--text-dim);cursor:pointer;transition:color .3s var(--ease),border-color .3s var(--ease)}
  .btn:hover{border-color:var(--accent);color:var(--text)}
  .btn-primary{background:var(--accent);border-color:var(--accent);color:#fff}
  .btn-primary:hover{background:var(--accent);border-color:var(--accent);color:#fff}

  /* ── 顶部导航 ───────────────────────── */
  .nav{position:fixed;top:0;left:0;right:0;z-index:100;background:rgba(11,11,11,.85);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-bottom:1px solid var(--border)}
  .nav-inner{max-width:var(--max);margin:0 auto;padding:0 32px;height:60px;display:flex;align-items:center;justify-content:space-between;gap:20px}
  .logo{font-size:16px;font-weight:600;letter-spacing:.01em;white-space:nowrap}
  .logo em{font-style:normal;color:var(--accent);font-weight:400}
  .nav-menu{display:flex;align-items:center;gap:32px;list-style:none}
  .nav-menu a{font-size:12px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--text-dim);transition:color .3s var(--ease)}
  .nav-menu a:hover{color:var(--text)}
  .nav-toggle{display:none;background:none;border:1px solid var(--border-hover);border-radius:8px;padding:6px 12px;font-size:12px;font-family:var(--sans);color:var(--text-dim)}

  /* ── 简介 Hero ───────────────────────── */
  .intro{padding:160px 32px 120px}
  .hero-kicker{font-size:11px;font-weight:500;letter-spacing:.22em;text-transform:uppercase;color:var(--text-faint);margin-bottom:40px}
  .hero-title{font-size:clamp(36px,6vw,64px);font-weight:600;line-height:1.2;letter-spacing:-.025em;max-width:760px;margin-bottom:36px}
  .hero-desc{max-width:480px;color:var(--text-dim);font-size:15px;line-height:1.9;letter-spacing:.01em;margin-bottom:26px}
  .intro-skills{display:flex;gap:8px;flex-wrap:wrap;margin:0 0 36px}
  .hero-actions{display:flex;gap:12px;flex-wrap:wrap}

  /* ── 栏目标题 ───────────────────────── */
  .section-head{display:flex;align-items:baseline;justify-content:space-between;gap:16px;padding-bottom:24px;border-bottom:1px solid var(--border)}
  .section-head h2{font-size:20px;font-weight:600;letter-spacing:.02em}
  .section-head span{font-size:12px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--text-faint)}

  /* ── 筛选 chips ───────────────────────── */
  .filters{display:flex;flex-direction:column;gap:14px;padding:32px 0}
  .filter-group{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
  .filter-label{font-size:11px;font-weight:500;letter-spacing:.16em;text-transform:uppercase;color:var(--text-faint);width:64px;flex:none}
  .chip{padding:7px 15px;border:1px solid var(--border);border-radius:999px;font-size:12px;letter-spacing:.06em;color:var(--text-dim);background:transparent;cursor:pointer;transition:all .3s var(--ease)}
  .chip:hover{border-color:var(--border-hover);color:var(--text)}
  .chip.active{background:var(--accent);color:#fff;border-color:var(--accent)}

  /* ── 标签 ───────────────────────── */
  .role-tag{font-size:11px;padding:3px 10px;border:1px solid var(--border);border-radius:6px;color:var(--text-dim);letter-spacing:.03em}

  /* ── 作品网格 ───────────────────────── */
  .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:48px 32px;padding:6px 0 120px}
  .grid .card:nth-child(3n+2){margin-top:40px}
  /* 视觉设计板块分组 */
  .design-group{margin-bottom:56px}
  .design-group:last-child{margin-bottom:0}
  .design-group .grid{padding:0}
  .group-title{font-size:16px;font-weight:600;letter-spacing:.02em;margin-bottom:28px;display:flex;align-items:baseline;gap:14px}
  .group-title::after{content:"";flex:1;height:1px;background:var(--border)}
  .card{display:flex;flex-direction:column;position:relative}
  .card-cover{position:relative;aspect-ratio:4/3;background:var(--bg-elevated);border:1px solid var(--border);overflow:hidden;margin-bottom:20px;transition:border-color .4s var(--ease)}
  .card-cover::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,transparent 60%,rgba(11,11,11,.4) 100%);opacity:0;transition:opacity .4s var(--ease);pointer-events:none}
  .card-cover img{width:100%;height:100%;object-fit:cover;opacity:.75;transition:transform .8s var(--ease),opacity .6s var(--ease)}
  .card:hover .card-cover{border-color:var(--border-hover)}
  .card:hover .card-cover img{transform:scale(1.04);opacity:.95}
  .card:hover .card-cover::after{opacity:1}
  .card-ph{display:grid;place-items:center;height:100%;color:var(--text-faint);font-size:11px;font-weight:500;letter-spacing:.2em;text-transform:uppercase;background:repeating-linear-gradient(-45deg,#0f0f0f 0 8px,#0c0c0c 8px 16px)}
  .card-body{display:flex;flex-direction:column;gap:8px}
  .card-meta{display:flex;align-items:center;gap:12px;font-size:11px;font-weight:500;letter-spacing:.12em;text-transform:uppercase;color:var(--text-faint)}
  .card-meta .dot{width:3px;height:3px;border-radius:50%;background:var(--text-faint)}
  .card-title{font-size:18px;font-weight:600;letter-spacing:-.01em;transition:color .3s var(--ease)}
  .card:hover .card-title{color:var(--accent)}
  .card-desc{font-size:13px;color:var(--text-dim);line-height:1.75;max-width:92%}
  .card-roles{display:flex;gap:6px;flex-wrap:wrap;margin-top:4px}

  /* ── 实习专栏卡片 ───────────────────────── */
  .internships{padding:32px 0 8px}
  .intern-list{display:flex;flex-direction:column;gap:26px;padding:30px 0 8px}
  .intern-card{display:grid;grid-template-columns:1.1fr 1fr;gap:36px;border:1px solid var(--border);border-radius:14px;padding:36px;background:transparent;transition:border-color .4s var(--ease)}
  .intern-card:hover{border-color:var(--border-hover)}
  .intern-org{display:flex;flex-direction:column;gap:13px;min-width:0}
  .intern-org .org-period{font-size:11px;font-weight:500;letter-spacing:.18em;text-transform:uppercase;color:var(--text-faint)}
  .intern-org .org-name{font-size:22px;font-weight:600;line-height:1.35;letter-spacing:-.01em}
  .intern-org .org-name .sep{font-weight:400;color:var(--text-faint)}
  .intern-org .org-slogan{font-size:13px;color:var(--text-dim);line-height:1.8}
  .intern-skills{display:flex;gap:6px;flex-wrap:wrap}
  .intern-highlights{display:flex;flex-direction:column;gap:15px;margin-top:6px}
  .intern-highlights .hl-item{font-size:13px;color:var(--text-dim);line-height:1.8}
  .intern-highlights .hl-title{font-weight:600;color:var(--text)}
  .intern-media{display:flex;flex-direction:column;gap:12px;min-width:0}
  .intern-rail-hint{font-size:11px;font-weight:500;letter-spacing:.18em;text-transform:uppercase;color:var(--text-faint)}
  .intern-rail{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;padding-bottom:8px}
  .intern-slide{flex:0 0 230px;scroll-snap-align:start;display:flex;flex-direction:column;gap:9px}
  .intern-slide .is-cover{aspect-ratio:4/3;background:var(--bg-elevated);border:1px solid var(--border);overflow:hidden;position:relative}
  .intern-slide .is-cover img{width:100%;height:100%;object-fit:cover;opacity:.8;transition:opacity .4s var(--ease)}
  .intern-slide:hover .is-cover img{opacity:1}
  .intern-slide .is-cover.ph{display:grid;place-items:center;color:var(--text-faint);font-size:11px;letter-spacing:.16em;text-transform:uppercase}
  .intern-slide .is-type{position:absolute;left:10px;top:10px;font-size:10px;padding:3px 9px;background:rgba(11,11,11,.7);color:#fff;border-radius:6px}
  .intern-slide .is-title{font-size:12px;line-height:1.55;color:var(--text)}
  .intern-empty{font-size:13px;color:var(--text-faint)}

  /* ── 作品详情 ───────────────────────── */
  .detail{padding:44px 0 140px}
  .back{margin-bottom:28px;background:none;border:none;font-size:11px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--text-dim);cursor:pointer;font-family:var(--sans)}
  .back:hover{color:var(--accent)}
  .detail-meta{display:flex;align-items:center;gap:12px;flex-wrap:wrap;font-size:11px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--text-faint);margin-bottom:24px}
  .detail-meta .dot{width:3px;height:3px;border-radius:50%;background:var(--text-faint)}
  .detail-title{font-size:clamp(28px,3.5vw,40px);font-weight:600;line-height:1.25;letter-spacing:-.02em;margin-bottom:24px}
  .detail-tagline{color:var(--text-dim);max-width:640px;margin-bottom:32px;font-size:16px;line-height:1.85}
  .detail-fields{display:grid;grid-template-columns:repeat(2,1fr);gap:18px 32px;padding:28px;border:1px solid var(--border);background:var(--bg-elevated);border-radius:14px;margin-bottom:40px}
  .field .field-label{font-size:11px;font-weight:500;letter-spacing:.12em;text-transform:uppercase;color:var(--text-faint);margin-bottom:5px}
  .field .field-value{font-size:14px;line-height:1.7;color:var(--text)}
  .detail-media{display:flex;flex-direction:column;gap:24px;margin-bottom:40px}
  .media-img{border:1px solid var(--border);overflow:hidden}
  .media-img img{width:100%}
  .media-ph{aspect-ratio:4/3;background:var(--bg-elevated);border:1px solid var(--border);display:grid;place-items:center;color:var(--text-faint);font-size:11px;letter-spacing:.16em;text-transform:uppercase}
  .video-item{display:grid;grid-template-columns:220px 1fr;gap:22px;border:1px solid var(--border);background:var(--bg-elevated);border-radius:14px;padding:20px}
  .video-qr{aspect-ratio:1;background:var(--bg);border:1px dashed var(--text-faint);border-radius:12px;display:grid;place-items:center;color:var(--text-faint);font-size:11px;text-align:center;padding:12px}
  .video-info h3{font-size:15px;font-weight:600;margin-bottom:8px}
  .video-info p{font-size:13px;color:var(--text-dim);margin-bottom:4px}
  .detail-body{max-width:720px;display:flex;flex-direction:column;gap:24px;margin-bottom:40px}
  .detail-body p{color:var(--text-dim);line-height:1.95}
  .detail-links{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:48px}
  .pager{display:flex;justify-content:space-between;gap:16px;border-top:1px solid var(--border);padding-top:24px}
  .pager a{font-size:13px;color:var(--text-dim);cursor:pointer}
  .pager a:hover{color:var(--accent)}

  /* ── 关于我 ───────────────────────── */
  .about{padding:44px 0 140px;display:flex;flex-direction:column;gap:48px}
  .about-block h2{font-size:16px;font-weight:600;letter-spacing:.02em;margin-bottom:18px;border-left:2px solid var(--accent);padding-left:13px}
  .about-list{display:flex;flex-direction:column;gap:16px}
  .about-item{display:grid;grid-template-columns:170px 1fr;gap:16px}
  .about-item .when{font-size:13px;color:var(--text-faint)}
  .about-item .what{font-size:14px;line-height:1.7;color:var(--text)}
  .about-item .what small{color:var(--text-dim)}
  .skill-tags{display:flex;gap:8px;flex-wrap:wrap}
  .life-note{color:var(--text-dim);font-size:14px}

  /* ── 总结自荐 ───────────────────────── */
  .summary{padding:56px 0 40px;border-top:1px solid var(--border);margin-top:40px}
  .summary-body{max-width:720px;display:flex;flex-direction:column;gap:22px}
  .summary-lead{font-size:16px;line-height:1.9;color:var(--text)}
  .summary-pitch{font-size:14px;line-height:1.9;color:var(--text-dim)}
  .summary-contact{display:flex;flex-direction:column;gap:12px;padding:8px 0}

  /* ── 页脚 ───────────────────────── */
  .footer{border-top:1px solid var(--border)}
  .footer-inner{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px;padding:48px 32px}
  .footer-copy{font-size:12px;color:var(--text-faint);letter-spacing:.05em}
  .footer-links{display:flex;gap:28px;list-style:none}
  .footer-links a{font-size:12px;font-weight:500;letter-spacing:.1em;color:var(--text-dim);transition:color .3s var(--ease)}
  .footer-links a:hover{color:var(--accent)}

  /* ── 自定义光标（桌面端） ───────────────────────── */
  .cursor-dot,.cursor-ring{position:fixed;top:0;left:0;pointer-events:none;z-index:9999;border-radius:50%;opacity:0;will-change:transform}
  .cursor-dot{width:6px;height:6px;background:var(--accent);transition:opacity .3s ease,width .3s var(--ease),height .3s var(--ease)}
  .cursor-ring{width:38px;height:38px;border:1px solid rgba(118,146,255,.4);transition:opacity .3s ease,width .35s var(--ease),height .35s var(--ease),background-color .35s var(--ease),border-color .35s var(--ease)}
  body.cursor-ready .cursor-dot,body.cursor-ready .cursor-ring{opacity:1}
  .cursor-ring.is-hover{width:72px;height:72px;border-color:var(--accent);background:rgba(118,146,255,.1)}
  @media (hover:hover) and (pointer:fine){
    body.cursor-ready,body.cursor-ready a,body.cursor-ready button,body.cursor-ready [role="button"]{cursor:none}
  }
  @media not all and (hover:hover) and (pointer:fine){
    .cursor-dot,.cursor-ring{display:none}
  }

  /* ── 响应式 ───────────────────────── */
  @media (max-width:900px){
    .grid{grid-template-columns:repeat(2,1fr);gap:36px 24px}
    .grid .card:nth-child(3n+2){margin-top:0}
    .grid .card:nth-child(2n){margin-top:32px}
    .detail-fields{grid-template-columns:1fr}
    .intern-card{grid-template-columns:1fr;gap:24px}
    .footer-inner{padding:36px 24px}
  }
  @media (max-width:640px){
    .wrap{padding:0 20px}
    .nav-menu{display:none}
    .nav-toggle{display:block}
    .intro{padding:120px 20px 80px}
    .grid{grid-template-columns:1fr;gap:40px}
    .grid .card:nth-child(2n){margin-top:0}
    .video-item{grid-template-columns:1fr}
    .about-item{grid-template-columns:1fr;gap:4px}
    .intern-card{padding:22px}
    .intern-slide{flex:0 0 200px}
    .footer-inner{padding:36px 20px}
  }
</style>
</head>
<body>

<!-- 自定义光标（桌面端） -->
<div class="cursor-ring" aria-hidden="true"></div>
<div class="cursor-dot" aria-hidden="true"></div>

<!-- ============ 顶部导航 ============ -->
<header class="nav">
  <div class="nav-inner">
    <a href="#/" class="logo">史羽梵<em>·</em>Portfolio</a>
    <nav>
      <ul class="nav-menu">
        <li><a href="#works">作品</a></li>
        <li><a href="#/about">关于我</a></li>
        <li><a href="#summary">联系</a></li>
      </ul>
    </nav>
    <a id="navResume" href="assets/resume.pdf" class="btn btn-primary" download>下载简历</a>
    <button class="nav-toggle" type="button" aria-label="菜单">菜单</button>
  </div>
</header>

<main>

  <!-- ============ 视图一：首页 ============ -->
  <section id="view-home">
    <div class="wrap">

      <!-- ① 个人简介（内容来自 PROFILE） -->
      <section class="intro" id="intro">
        <p class="hero-kicker" id="profileKicker"></p>
        <h1 class="hero-title" id="profileTitle"></h1>
        <p class="hero-desc" id="profileDesc"></p>
        <div class="intro-skills" id="profileSkills"></div>
        <div class="hero-actions">
          <a href="#works" class="btn btn-primary">查看作品</a>
          <a href="#summary" class="btn">联系我</a>
          <a id="introResume" href="assets/resume.pdf" class="btn" download>下载简历</a>
        </div>
      </section>

      <!-- ② 实习经历（内容来自 INTERNSHIPS） -->
      <section class="internships" id="internships">
        <div class="section-head"><h2>实习经历</h2><span>机构经历 · 能力与成果</span></div>
        <div class="intern-list" id="internList"></div>
      </section>

      <!-- ③ 作品栏目（分类导航内嵌） -->
      <section class="works-section" id="works">
        <div class="section-head"><h2>作品</h2><span id="workCount"></span></div>
        <div class="filters">
          <div class="filter-group" id="catFilters"></div>
          <div class="filter-group" id="roleFilters"></div>
        </div>
        <div id="workGrid"></div>
      </section>

      <!-- ④ 个人总结与自荐（内容来自 PROFILE） -->
      <section class="summary" id="summary">
        <div class="section-head"><h2>个人总结与自荐</h2><span>About &amp; Pitch</span></div>
        <div class="summary-body">
          <p class="summary-lead" id="profileSummary"></p>
          <p class="summary-pitch" id="profilePitch"></p>
          <div class="summary-contact">
            <div class="about-item"><div class="when">邮箱</div><div class="what" id="profileEmail"></div></div>
            <div class="about-item"><div class="when">微信</div><div class="what" id="profileWechat"></div></div>
          </div>
          <div class="hero-actions">
            <a id="summaryResume" href="assets/resume.pdf" class="btn btn-primary" download>下载简历</a>
            <a href="#/about" class="btn">完整履历</a>
          </div>
        </div>
      </section>
    </div>
  </section>

  <!-- ============ 视图二：作品详情 ============ -->
  <section id="view-detail" hidden>
    <div class="wrap detail">
      <button class="back" type="button" onclick="goHome()">← 返回作品列表</button>

      <div id="detailMeta" class="detail-meta"></div>
      <h1 id="detailTitle" class="detail-title"></h1>
      <p id="detailTagline" class="detail-tagline"></p>

      <div class="detail-fields">
        <div class="field"><div class="field-label">我的分工</div><div class="field-value" id="detailRole"></div></div>
        <div class="field"><div class="field-label">发布平台 / 来源</div><div class="field-value" id="detailPlatform"></div></div>
        <div class="field"><div class="field-label">传播与反馈</div><div class="field-value" id="detailMetrics"></div></div>
        <div class="field"><div class="field-label">作品形态</div><div class="field-value" id="detailType"></div></div>
      </div>

      <div id="detailMedia" class="detail-media"></div>
      <div id="detailBody" class="detail-body"></div>
      <div id="detailLinks" class="detail-links"></div>

      <nav class="pager">
        <a id="prevWork">← 上一件</a>
        <a id="nextWork">下一件 →</a>
      </nav>
    </div>
  </section>

  <!-- ============ 视图三：关于我 ============ -->
  <section id="view-about" hidden>
    <div class="wrap about">

      <div class="about-block">
        <h2>教育背景</h2>
        <div class="about-list">
          <div class="about-item">
            <div class="when">2026.09 — 至今</div>
            <div class="what">南京大学 · 新闻传播学院 · 传播学 学术硕士 <small>｜研究方向：健康传播、文化研究、视觉传播；导师：温乃楠</small></div>
          </div>
          <div class="about-item">
            <div class="when">2022.09 — 2026.06</div>
            <div class="what">南京大学 · 新闻传播学院 · 新闻学 文学学士 <small>｜毕业论文：场域与启蒙：孤岛时期上海《申报》救亡音乐报道研究（1937—1941）</small></div>
          </div>
        </div>
      </div>

      <div class="about-block">
        <h2>实习与实践经历</h2>
        <div class="about-list">
          <div class="about-item"><div class="when">2025.07 — 2025.10</div><div class="what">南京日报文旅事业部 · 文旅实习记者 <small>｜分工与成果待填</small></div></div>
          <div class="about-item"><div class="when">2024.09 — 2024.12</div><div class="what">国家地理中文网 · 视频编辑 <small>｜分工与成果待填</small></div></div>
          <div class="about-item"><div class="when">2024.08 — 2025.06</div><div class="what">南大未来编辑部 · 新潮 编委 <small>｜分工与成果待填</small></div></div>
          <div class="about-item"><div class="when">2022.09 — 2024.02</div><div class="what">南大招生小蓝鲸视觉工作室 · 视频剪辑 / 推文撰写 / 海报设计 <small>｜分工与成果待填</small></div></div>
          <div class="about-item"><div class="when">2024.07 — 2024.08</div><div class="what">共青团宁夏回族自治区委员会学校部 · 办公室助理 <small>｜分工与成果待填</small></div></div>
        </div>
      </div>

      <div class="about-block">
        <h2>技能</h2>
        <div class="skill-tags">
          <span class="role-tag">Photoshop</span><span class="role-tag">Illustrator</span><span class="role-tag">InDesign</span><span class="role-tag">Figma</span>
          <span class="role-tag">视频剪辑 / 包装</span><span class="role-tag">数据新闻可视化</span><span class="role-tag">STATA</span><span class="role-tag">Jupyter</span>
          <span class="role-tag">采访与选题策划</span><span class="role-tag">HTML / 前端基础</span>
        </div>
      </div>

      <div class="about-block">
        <h2>获奖与学术</h2>
        <div class="about-list">
          <div class="about-item"><div class="when">2025.05</div><div class="what">数据新闻《一票否决！联合国安理会五常否决票分析》· 第四届新视听融合创新创意大赛 内容创意赛道优秀奖</div></div>
          <div class="about-item"><div class="when">2025.07</div><div class="what">“多彩中国云南行”应用新闻传播融媒体实训营 · 十佳作品 1 项、优秀作品 4 项（云南网）</div></div>
          <div class="about-item"><div class="when">2023 — 2024</div><div class="what">国家级优秀大创项目 · 自我与社会交织的疗愈：乳腺癌患者线上疾痛叙事研究（团队核心成员）</div></div>
          <div class="about-item"><div class="when">2023 — 2024</div><div class="what">国家级优秀大创项目 · 沉默的田野——女性研究者性骚扰经历的叙述与伦理反思（团队核心成员）</div></div>
          <div class="about-item"><div class="when">2024</div><div class="what">南京大学第 27 届基础学科论坛三等奖</div></div>
        </div>
      </div>

      <div class="about-block">
        <h2>生活侧写（爱好）</h2>
        <p class="life-note">Procreate 绘画、听歌、运动（游泳 / 羽毛球 / 健身）。此区为个人展示，不作为正式作品。</p>
      </div>

      <div class="about-block">
        <h2>联系</h2>
        <div class="about-list">
          <div class="about-item"><div class="when">邮箱</div><div class="what" id="aboutEmail"></div></div>
          <div class="about-item"><div class="when">微信</div><div class="what" id="aboutWechat"></div></div>
          <div class="about-item"><div class="when">其他平台</div><div class="what">待补（公众号 / 视频号 / 摄影主页等）</div></div>
        </div>
      </div>

    </div>
  </section>

</main>

<!-- ============ 页脚 ============ -->
<footer class="footer">
  <div class="wrap footer-inner">
    <span class="footer-copy">© 2026 史羽梵</span>
    <ul class="footer-links">
      <li><a href="#/">作品</a></li>
      <li><a href="#/about">关于我</a></li>
      <li><a href="#summary">联系</a></li>
    </ul>
  </div>
</footer>

<script>
/* ============================================================
   ① 个人资料（改这里的文字即可，不用动下面的结构代码）
   ============================================================ */
const PROFILE = {
  kicker:'南京大学 · 新闻传播学院',
  titleLine1:'你好，我是史羽梵',
  titleLine2:'新传研一，做内容、视觉与影像。',
  desc:'传播学学术硕士在读（本科新闻学），研究方向为健康传播、文化研究与视觉传播。具备采写、数据新闻、视觉设计与音视频制作的复合能力，有国家地理中文网、南京日报、新潮等媒体实践经历。',
  skills:['采写与选题','数据新闻','视觉设计','视频剪辑 / 包装','信息可视化'],
  summary:'横跨采写、视觉、影像与数据的复合训练，先后在媒体一线完成选题、采访、成稿、可视化与短视频产出；擅长把复杂信息整理成可读、可视、可传播的内容，习惯在合作中把控质量与交付节奏。',
  pitch:'求职方向为内容运营 / 视觉设计 / 媒体策划，可快速上手选题策划、文案撰写、视觉物料与短视频包装。期待加入重视内容与审美的团队，把作品做扎实。',
  email:'502026110037@smail.nju.edu.cn',
  wechat:'待补',
  resume:'assets/resume.pdf'
};

/* ============================================================
   ② 作品分类与岗位方向（一般不用改）
   ============================================================ */
const CATEGORIES = [
  { key:'all',    label:'全部' },
  { key:'news',   label:'新闻与内容' },
  { key:'design', label:'视觉设计' },
];
const ROLES = [
  { key:'all',     label:'全部方向' },
  { key:'design',  label:'设计向' },
  { key:'content', label:'内容向' },
  { key:'ops',     label:'运营向' },
];
const CAT_LABEL = { news:'新闻与内容', design:'视觉设计' };
const MEDIA_LABEL = { text:'图文', video:'视频', photo:'摄影', plog:'Plog', design:'设计', ppt:'PPT', layout:'排版' };
/* 视觉设计内部板块（顺序即页面展示顺序） */
const DESIGN_GROUPS = [
  { key:'layout',  label:'图文排版' },
  { key:'drawing', label:'手绘插画' },
  { key:'ppt',     label:'PPT 设计' },
  { key:'photo',   label:'摄影作品' },
];

/* ============================================================
   ③ 作品列表（改文字 / 换图片都在这里）
   字段说明：
   id        唯一标识（英文，不要重复）
   title     作品标题
   tagline   一句话简介
   category  news 新闻与内容 / design 视觉设计
   sub       仅 design 用：layout 图文排版 / drawing 手绘插画 / ppt PPT 设计 / photo 摄影作品
   tags      二级标签（数组）
   roles     design 设计向 / content 内容向 / ops 运营向（可多选）
   year      年份
   platform  发布平台 / 来源
   role      我的分工
   metrics   传播与反馈（获奖 / 阅读 / 转载）
   type      图文 / 视频 / 摄影 / Plog / PPT / 排版 / 设计
   cover     封面图路径，放 assets/ 里；没图留 ''
   gallery   图集路径数组，没图留 []
   link      外链（原文 / 视频页），没有留 ''
   body      详情正文段落数组
   ============================================================ */
const WORKS = [
  // ── 新闻与内容 ──
  {
    id:'veto', title:'一票否决！联合国安理会五常否决票分析', tagline:'以 1971—2024 年安理会否决票数据，梳理五常权力格局与中国投票立场。',
    category:'news', tags:['数据新闻'], roles:['content','ops'], year:'2025',
    platform:'新潮 NewTide', role:'团队合作（作者：周吴越、王一如、史羽梵、毛梓烨）；具体分工待回填',
    metrics:'第四届新视听融合创新创意大赛 内容创意赛道优秀奖', type:'图文',
    cover:'assets/veto-cover.jpg', gallery:['assets/veto-02.jpg','assets/veto-03.jpg'],
    link:'', body:['项目背景与目标：待填。','我的工作与过程：待填（数据分析 / 可视化 / 撰稿 / 设计分别负责什么）。','结果与反思：待填。']
  },
  {
    id:'transfer', title:'南大 5 年 1060 条转专业数据分析', tagline:'基于 2020—2024 年转专业记录，拆解文理科流向与热门转入院系。',
    category:'news', tags:['数据新闻'], roles:['content','ops'], year:'2025',
    platform:'新潮 NewTide', role:'团队合作（作者：周吴越、陈秋韵、史羽梵）；具体分工待回填',
    metrics:'', type:'图文',
    cover:'assets/transfer-cover.jpg', gallery:['assets/transfer-02.jpg','assets/transfer-03.jpg'],
    link:'', body:['项目背景与目标：待填。','我的工作与过程：待填。','结果与反思：待填。']
  },
  {
    id:'chernobyl', title:'切尔诺贝利附近的狗已变异？别急着下结论！', tagline:'追溯“变异狗”说法的论文来源、传播路径与图片出处，甄别 AI 合成内容。',
    category:'news', tags:['事实核查'], roles:['content','ops'], year:'2024',
    platform:'新潮 NewTide', role:'团队合作（作者：王一如、史羽梵、毛梓烨）；具体分工待回填',
    metrics:'', type:'图文',
    cover:'assets/chernobyl-cover.jpg', gallery:['assets/chernobyl-02.jpg','assets/chernobyl-03.jpg'],
    link:'', body:['核查问题与信源：待填。','核查过程：待填。','结论与反思：待填。']
  },
  {
    id:'bite', title:'咀嚼焦虑：被忽视的咬颊困境', tagline:'从习惯、口腔医学到心理机制，解释反复咬颊背后的压力与身体反应。',
    category:'news', tags:['解释性报道'], roles:['content','ops'], year:'2025',
    platform:'待填（发布平台）', role:'独立完成（作者：史羽梵）',
    metrics:'', type:'图文',
    cover:'assets/bite-cover.jpg', gallery:['assets/bite-02.jpg','assets/bite-03.jpg'],
    link:'', body:['选题缘起与采访对象：待填。','写作与资料梳理：待填。','结果与反思：待填。']
  },
  {
    id:'fans', title:'第一波“苏 E”球迷，已经在南京逛起来了！', tagline:'跟随“苏超”球迷的脚步，记录赛事带动的南京文旅消费与城市游览。',
    category:'news', tags:['赛事民生'], roles:['content','ops'], year:'2025',
    platform:'南京日报 / 紫金山新闻', role:'实习生（实习生：史羽梵、黄心语、韩承翔）；具体分工待回填',
    metrics:'', type:'图文',
    cover:'assets/fans-cover.jpg', gallery:['assets/fans-02.jpg'],
    link:'', body:['采访与现场：待填。','写作与成稿：待填。','结果与反思：待填。']
  },
  {
    id:'video-lihongying', title:'西南联大博物馆馆长李红英：争分夺秒与时间赛跑', tagline:'人物访谈短片，记录博物馆馆长的史料保护与传播工作。',
    category:'news', tags:['视频','人物访谈'], roles:['design','content'], year:'2025',
    platform:'云南网（2025.07.15）', role:'团队合作（作者：柯昕煜、史羽梵、韩尹航、王一如）；分工待回填',
    metrics:'第五届大学生校园媒体大赛 公益传播优秀作品', type:'视频',
    cover:'assets/video-cover.jpg', gallery:[], link:'',
    body:['选题与拍摄：待填。','剪辑 / 包装：待填。','结果与反思：待填。']
  },
  {
    id:'video-aviator', title:'南京抗日航空烈士纪念馆举办活动', tagline:'纪念全民族抗战爆发 88 周年群众性纪念活动现场记录。',
    category:'news', tags:['视频','现场记录'], roles:['design','content'], year:'2025',
    platform:'南京日报 / 紫金山新闻', role:'实习生（史羽梵）；分工待回填',
    metrics:'', type:'视频',
    cover:'assets/video-cover.jpg', gallery:[], link:'',
    body:['现场拍摄与剪辑：待填。','结果与反思：待填。']
  },
  {
    id:'video-metro', title:'地铁五号线催生一批“网红打卡点”，游南京有了新玩法', tagline:'跟随新开通的地铁五号线，盘点沿线景区客流与消费提升。',
    category:'news', tags:['视频','城市文旅'], roles:['design','content'], year:'2025',
    platform:'南京日报 / 紫金山新闻', role:'实习生（史羽梵、张珊）；分工待回填',
    metrics:'', type:'视频',
    cover:'assets/video-cover.jpg', gallery:[], link:'',
    body:['选题与拍摄：待填。','剪辑 / 包装：待填。','结果与反思：待填。']
  },
  {
    id:'video-xuanwuhu', title:'载歌载舞玄武湖', tagline:'日落之后的玄武湖，市民歌舞与城市夜色的生活记录。',
    category:'news', tags:['视频','城市生活'], roles:['design','content'], year:'2025',
    platform:'新潮 NewTide', role:'团队合作（作者：史羽梵、安静静、郭欣哲）；分工待回填',
    metrics:'', type:'视频',
    cover:'assets/video-cover.jpg', gallery:[], link:'',
    body:['拍摄与剪辑：待填。','结果与反思：待填。']
  },

  // ── 视觉设计 · 图文排版（Plog / 排版样章 / 海报信息图） ──
  {
    id:'plog-1', title:'月度 Plog · 其一', tagline:'月度生活图文记录，4—8 张图。',
    category:'design', sub:'layout', tags:['Plog'], roles:['content','ops'], year:'2026',
    platform:'', role:'', metrics:'', type:'Plog',
    cover:'', gallery:[], link:'', body:['待补封面与 4—8 张图。']
  },
  {
    id:'plog-2', title:'月度 Plog · 其二', tagline:'月度生活图文记录，4—8 张图。',
    category:'design', sub:'layout', tags:['Plog'], roles:['content','ops'], year:'2026',
    platform:'', role:'', metrics:'', type:'Plog',
    cover:'', gallery:[], link:'', body:['待补封面与 4—8 张图。']
  },
  {
    id:'plog-3', title:'月度 Plog · 其三', tagline:'月度生活图文记录，4—8 张图。',
    category:'design', sub:'layout', tags:['Plog'], roles:['content','ops'], year:'2026',
    platform:'', role:'', metrics:'', type:'Plog',
    cover:'', gallery:[], link:'', body:['待补封面与 4—8 张图。']
  },
  {
    id:'design-layout', title:'排版样章（待补）', tagline:'刊物 / 图文长图 / 手册类排版练习与成品。',
    category:'design', sub:'layout', tags:['排版样章'], roles:['design'], year:'2026',
    platform:'', role:'', metrics:'', type:'排版',
    cover:'', gallery:[], link:'', body:['待补：排版样章内页、字体与栅格思路、成品用途。']
  },
  {
    id:'design-poster', title:'海报 / 信息图（待补）', tagline:'活动海报、信息可视化图与品牌视觉物料。',
    category:'design', sub:'layout', tags:['海报','信息图'], roles:['design'], year:'2026',
    platform:'', role:'', metrics:'', type:'设计',
    cover:'', gallery:[], link:'', body:['待补：独立海报、信息图、品牌视觉物料。']
  },

  // ── 视觉设计 · 手绘插画 ──
  {
    id:'design-drawing', title:'Procreate 绘画（待补）', tagline:'平涂与撞色方向的数字插画练习。',
    category:'design', sub:'drawing', tags:['绘画'], roles:['design'], year:'2025',
    platform:'', role:'独立创作', metrics:'', type:'设计',
    cover:'', gallery:[], link:'', body:['待补：插画作品封面与图集。']
  },

  // ── 视觉设计 · PPT 设计 ──
  {
    id:'design-ppt', title:'PPT 演示作品（待补）', tagline:'课程汇报 / 项目提案类 PPT，含版式、配色与信息层级设计。',
    category:'design', sub:'ppt', tags:['PPT'], roles:['design'], year:'2026',
    platform:'', role:'', metrics:'', type:'PPT',
    cover:'', gallery:[], link:'', body:['待补：PPT 封面页 / 内页截图、主题与用途、承担的设计工作。']
  },

  // ── 视觉设计 · 摄影作品 ──
  {
    id:'flowers', title:'光影纪实：在彩云之南体验亚洲最大鲜花市场', tagline:'昆明斗南花卉市场，花簇、人群与交易现场的纪实摄影组。',
    category:'design', sub:'photo', tags:['摄影','纪实'], roles:['design','content'], year:'2025',
    platform:'云南实训营作品', role:'独立拍摄；选片待回填',
    metrics:'', type:'摄影',
    cover:'assets/flowers-cover.jpg', gallery:['assets/flowers-02.jpg'],
    link:'', body:['拍摄背景与机位：待填。','选片思路：待填。']
  },
  {
    id:'photo-canyon', title:'安集海大峡谷', tagline:'10 月摄于新疆 · 安集海大峡谷。',
    category:'design', sub:'photo', tags:['摄影','风光'], roles:['design'], year:'2025',
    platform:'', role:'独立拍摄', metrics:'', type:'摄影',
    cover:'', gallery:[], link:'', body:['待补封面与图集。']
  },
  {
    id:'photo-yanchi', title:'燕雀湖', tagline:'12 月摄于南京 · 燕雀湖。',
    category:'design', sub:'photo', tags:['摄影','风光'], roles:['design'], year:'2025',
    platform:'', role:'独立拍摄', metrics:'', type:'摄影',
    cover:'', gallery:[], link:'', body:['待补封面与图集。']
  },
  {
    id:'photo-360', title:'360 摄影计划', tagline:'持续记录的系列摄影计划，按城市 / 题材积累成片。',
    category:'design', sub:'photo', tags:['摄影','系列'], roles:['design'], year:'2026',
    platform:'', role:'独立拍摄与选片', metrics:'', type:'摄影',
    cover:'', gallery:[], link:'', body:['待补：计划主题、拍摄计划与代表图集。']
  },
];

/* ============================================================
   ④ 实习经历（机构 / 岗位 / 简介 / 能力 / 成果 / 关联作品）
   workIds 填上面 WORKS 里的 id，点卡片可跳进对应作品详情
   ============================================================ */
const INTERNSHIPS = [
  {
    id:'natgeo', org:'国家地理中文网', role:'视频编辑', period:'2024.09 — 2024.12',
    slogan:'配合选题完成视频剪辑、字幕与包装，参与素材整理与成片输出。',
    skills:['视频剪辑','字幕包装','素材整理','选题配合'],
    highlights:[
      {title:'视频剪辑与包装', desc:'配合选题完成成片剪辑、字幕、信息层级与视听节奏把控，负责素材整理与输出。'},
      {title:'成果与反馈', desc:'成片数量、平台播放与反馈待填。'}
    ],
    workIds:[], link:''
  },
  {
    id:'njrb', org:'南京日报 · 文旅事业部', role:'文旅实习记者', period:'2025.07 — 2025.10',
    slogan:'深入现场采访与成稿，兼顾文旅、赛事题材的图文与视频记录。',
    skills:['现场采访','撰稿成稿','视频拍摄','剪辑包装'],
    highlights:[
      {title:'现场采访与成稿', desc:'跟进文旅、赛事选题，深入现场采访，协作完成图文撰写与见报。'},
      {title:'视频记录与剪辑', desc:'现场拍摄并剪辑短视频，配合平台后续传播。'},
      {title:'成果与反馈', desc:'见报刊发篇目、转载与传播数据待填。'}
    ],
    workIds:['fans','video-aviator','video-metro'], link:''
  },
  {
    id:'xinchao', org:'新潮 NewTide · 未来编辑部', role:'编委', period:'2024.08 — 2025.06',
    slogan:'参与内容策划与数据新闻生产，承担撰稿、信息可视化与内容统筹。',
    skills:['选题策划','数据新闻','撰稿','信息可视化'],
    highlights:[
      {title:'选题策划与数据新闻', desc:'参与选题讨论、资料梳理与数据整理，配合信息可视化呈现。'},
      {title:'撰稿与内容统筹', desc:'承担稿件撰写、版面与信息图配合，跟进内容发布。'},
      {title:'成果与反馈', desc:'代表作获奖、阅读与转载情况待填。'}
    ],
    workIds:['veto','transfer','chernobyl','video-xuanwuhu'], link:''
  },
];

/* ============================================================
   以下为渲染逻辑，一般不需要改动
   ============================================================ */
const state = { cat:'all', role:'all' };
const $ = (id)=>document.getElementById(id);

function renderProfile(){
  $('profileKicker').textContent = PROFILE.kicker;
  $('profileTitle').innerHTML = PROFILE.titleLine1 + '<br>' + PROFILE.titleLine2;
  $('profileDesc').textContent = PROFILE.desc;
  $('profileSkills').innerHTML = PROFILE.skills.map(s=>`<span class="role-tag">${s}</span>`).join('');
  $('profileSummary').textContent = PROFILE.summary;
  $('profilePitch').textContent = PROFILE.pitch;
  const mailto = 'mailto:' + PROFILE.email;
  const mailLink = `<a href="${mailto}">${PROFILE.email}</a>`;
  $('profileEmail').innerHTML = mailLink;
  $('aboutEmail').innerHTML = mailLink;
  $('profileWechat').textContent = PROFILE.wechat;
  $('aboutWechat').textContent = PROFILE.wechat;
  ['navResume','introResume','summaryResume'].forEach(id=>{ if($(id)) $(id).href = PROFILE.resume; });
}

function renderChips(){
  const catWrap = $('catFilters'), roleWrap = $('roleFilters');
  catWrap.innerHTML = '<span class="filter-label">分类</span>' +
    CATEGORIES.map(c=>`<button class="chip ${state.cat===c.key?'active':''}" data-cat="${c.key}">${c.label}</button>`).join('');
  roleWrap.innerHTML = '<span class="filter-label">方向</span>' +
    ROLES.map(r=>`<button class="chip ${state.role===r.key?'active':''}" data-role="${r.key}">${r.label}</button>`).join('');
  const countEl = $('workCount');
  if(countEl) countEl.textContent = `${filteredWorks().length} 件`;
  catWrap.querySelectorAll('[data-cat]').forEach(b=>b.onclick=()=>{state.cat=b.dataset.cat;renderChips();renderGrid();});
  roleWrap.querySelectorAll('[data-role]').forEach(b=>b.onclick=()=>{state.role=b.dataset.role;renderChips();renderGrid();});
}

function filteredWorks(){
  return WORKS.filter(w=>
    (state.cat==='all'||w.category===state.cat) &&
    (state.role==='all'||w.roles.includes(state.role))
  );
}

function cardHTML(w){
  const metaLabel = w.category==='design'
    ? (DESIGN_GROUPS.find(g=>g.key===w.sub)?.label || '视觉设计')
    : CAT_LABEL[w.category];
  return `
    <a class="card" href="#/works/${w.id}">
      <div class="card-cover">
        ${w.cover ? `<img src="${w.cover}" alt="${w.title}">` : `<div class="card-ph">封面待补</div>`}
      </div>
      <div class="card-body">
        <div class="card-meta"><span>${metaLabel}</span><span>·</span><span>${w.year}</span></div>
        <div class="card-title">${w.title}</div>
        <div class="card-desc">${w.tagline}</div>
        <div class="card-roles">${w.roles.map(r=>`<span class="role-tag">${ROLES.find(x=>x.key===r).label}</span>`).join('')}</div>
      </div>
    </a>`;
}

function renderGrid(){
  const grid = $('workGrid');
  const list = filteredWorks();
  if(!list.length){ grid.innerHTML = '<p style="color:var(--text-faint)">该筛选下暂无作品。</p>'; return; }

  // 视觉设计视图：按板块分组展示
  if(state.cat==='design'){
    grid.innerHTML = DESIGN_GROUPS.map(g=>{
      const items = list.filter(w=>w.sub===g.key);
      if(!items.length) return '';
      return `<div class="design-group">
        <h3 class="group-title">${g.label}</h3>
        <div class="grid">${items.map(cardHTML).join('')}</div>
      </div>`;
    }).join('');
    return;
  }
  grid.innerHTML = `<div class="grid">${list.map(cardHTML).join('')}</div>`;
}

function renderInternships(){
  const wrap = $('internList');
  wrap.innerHTML = INTERNSHIPS.map(it=>{
    const works = it.workIds.map(id=>WORKS.find(w=>w.id===id)).filter(Boolean);
    const rail = works.length
      ? `<div class="intern-rail">` + works.map(w=>`
          <a class="intern-slide" href="#/works/${w.id}">
            <div class="is-cover">
              ${w.cover?`<img src="${w.cover}" alt="${w.title}">`:`<div class="ph">封面待补</div>`}
              <span class="is-type">${MEDIA_LABEL[w.type]||w.type}</span>
            </div>
            <div class="is-title">${w.title}</div>
          </a>`).join('') + `</div>`
      : '<p class="intern-empty">关联作品待补。</p>';
    return `
      <article class="intern-card">
        <div class="intern-org">
          <div class="org-period">${it.period}</div>
          <div class="org-name">${it.org} <span class="sep">｜</span> ${it.role}</div>
          <p class="org-slogan">${it.slogan}</p>
          <div class="intern-skills">${it.skills.map(s=>`<span class="role-tag">${s}</span>`).join('')}</div>
          <div class="intern-highlights">
            ${it.highlights.map(h=>`<div class="hl-item"><span class="hl-title">${h.title}：</span>${h.desc}</div>`).join('')}
          </div>
        </div>
        <div class="intern-media">
          <div class="intern-rail-hint">Drag / Scroll ↔</div>
          ${rail}
        </div>
      </article>`;
  }).join('');
}

function renderDetail(id){
  const w = WORKS.find(x=>x.id===id);
  if(!w){ goHome(); return; }

  $('detailMeta').innerHTML = `<span>${CAT_LABEL[w.category]}</span><span>·</span><span>${MEDIA_LABEL[w.type]||w.type}</span><span>·</span><span>${w.tags.join(' / ')}</span>`;
  $('detailTitle').textContent = w.title;
  $('detailTagline').textContent = w.tagline;
  $('detailRole').textContent = w.role || '待填';
  $('detailPlatform').textContent = w.platform || '待填';
  $('detailMetrics').textContent = w.metrics || '暂无 / 待补';
  $('detailType').textContent = MEDIA_LABEL[w.type] || w.type;

  const media = $('detailMedia');
  if(w.type==='视频'){
    media.innerHTML = `
      <div class="video-item">
        <div class="video-qr">二维码 / 外链位<br>（待补）</div>
        <div class="video-info">
          <h3>${w.title}</h3>
          <p>${w.platform}</p>
          <p>点击跳转原平台观看；二维码图片待补。</p>
        </div>
      </div>`;
  } else {
    const cover = w.cover ? `<div class="media-img"><img src="${w.cover}" alt="${w.title}"></div>` : `<div class="media-ph">封面待补</div>`;
    const gallery = w.gallery.map(g=>`<div class="media-img"><img src="${g}" alt=""></div>`).join('');
    const ph = (!w.cover && !w.gallery.length) ? '<div class="media-ph">图集待补（4—8 张）</div>' : '';
    media.innerHTML = cover + gallery + ph;
  }

  $('detailBody').innerHTML = w.body.map(p=>`<p>${p}</p>`).join('');

  $('detailLinks').innerHTML = w.link
    ? `<a class="btn" href="${w.link}" target="_blank" rel="noopener">查看原文 / 原视频</a>`
    : '<span style="color:var(--text-faint);font-size:13px">外链待补</span>';

  const idx = WORKS.indexOf(w);
  const prev = WORKS[idx-1], next = WORKS[idx+1];
  $('prevWork').onclick = prev ? ()=>location.hash=`#/works/${prev.id}` : null;
  $('prevWork').textContent = prev ? `← ${prev.title}` : '已是第一件';
  $('nextWork').onclick = next ? ()=>location.hash=`#/works/${next.id}` : null;
  $('nextWork').textContent = next ? `${next.title} →` : '已是最后一件';
}

function goHome(){ location.hash = '#/'; }

function router(){
  const hash = location.hash || '#/';
  const home = $('view-home'), detail = $('view-detail'), about = $('view-about');
  home.hidden = true; detail.hidden = true; about.hidden = true;

  if(hash.startsWith('#/works/')){
    detail.hidden = false;
    renderDetail(hash.replace('#/works/',''));
    window.scrollTo(0,0);
  } else if(hash === '#/about'){
    about.hidden = false;
    window.scrollTo(0,0);
  } else {
    home.hidden = false;
    renderInternships(); renderChips(); renderGrid();
    if(hash !== '#works') window.scrollTo(0,0);
  }
}

/* ═══════════ 自定义光标（桌面端缓动圆点 + 圆环） ═══════════ */
(function initCursor(){
  const isFine = window.matchMedia('(hover: hover) and (pointer: fine)').matches;
  if(!isFine) return;
  const ring = document.querySelector('.cursor-ring');
  const dot  = document.querySelector('.cursor-dot');
  let mouseX=0, mouseY=0, ringX=0, ringY=0, dotX=0, dotY=0, visible=false;

  window.addEventListener('mousemove', function(e){
    mouseX=e.clientX; mouseY=e.clientY;
    if(!visible){ visible=true; document.body.classList.add('cursor-ready'); }
  }, { passive:true });
  document.addEventListener('mouseleave', function(){ visible=false; document.body.classList.remove('cursor-ready'); });
  document.addEventListener('mouseenter', function(){ if(mouseX||mouseY){ visible=true; document.body.classList.add('cursor-ready'); } });

  (function render(){
    ringX += (mouseX-ringX)*0.14; ringY += (mouseY-ringY)*0.14;
    dotX  += (mouseX-dotX)*0.55; dotY  += (mouseY-dotY)*0.55;
    ring.style.transform = 'translate('+ringX+'px,'+ringY+'px) translate(-50%,-50%)';
    dot.style.transform  = 'translate('+dotX+'px,'+dotY+'px) translate(-50%,-50%)';
    requestAnimationFrame(render);
  })();

  document.addEventListener('mouseover', function(e){
    if(e.target.closest('a,button,[role="button"]')) ring.classList.add('is-hover');
  });
  document.addEventListener('mouseout', function(e){
    if(e.target.closest('a,button,[role="button"]')) ring.classList.remove('is-hover');
  });
})();

window.addEventListener('hashchange', router);
window.addEventListener('DOMContentLoaded', ()=>{ renderProfile(); router(); });
</script>
</body>
</html>
