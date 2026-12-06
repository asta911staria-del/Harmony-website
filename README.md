<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#071f1b">
  <title>هارموني | الوجود والصحة</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
  <style>
    :root {
      --bg: #071f1b;
      --bg-soft: #0b2b25;
      --panel: rgba(17, 54, 45, .72);
      --panel-solid: #10372e;
      --text: #f3fff9;
      --muted: #b7d0c5;
      --mint: #9af2c4;
      --lime: #d3f36b;
      --line: rgba(211,243,220,.14);
      --shadow: 0 24px 70px rgba(0,0,0,.28);
      --radius: 24px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; min-height: 100vh; color: var(--text);
      background:
        radial-gradient(ellipse at 12% 8%, rgba(52,180,125,.18), transparent 34%),
        radial-gradient(ellipse at 90% 40%, rgba(181,220,91,.11), transparent 32%),
        linear-gradient(145deg, #061915, #0a2822 55%, #071d19);
      font-family: "Cairo", sans-serif; line-height: 1.9; overflow-x: hidden;
    }
    body::before {
      content: ""; position: fixed; inset: 0; pointer-events: none; opacity: .13; z-index: -1;
      background-image: radial-gradient(rgba(218,255,231,.55) .7px, transparent .7px);
      background-size: 24px 24px;
      mask-image: linear-gradient(to bottom, black, transparent 85%);
    }
    button, a { font: inherit; }
    button { cursor: pointer; }
    .shell { width: min(1420px, 100%); margin: auto; padding: 24px; }
    .topbar {
      display: flex; align-items: center; justify-content: space-between; gap: 18px;
      padding: 13px 18px; margin-bottom: 24px; border: 1px solid var(--line);
      background: rgba(8,34,29,.72); backdrop-filter: blur(18px);
      border-radius: 20px; box-shadow: 0 12px 40px rgba(0,0,0,.14);
      position: sticky; top: 12px; z-index: 20;
    }
    .brand { display:flex; align-items:center; gap:12px; font-weight:900; font-size:18px; }
    .brand-mark {
      width: 44px; height: 44px; display:grid; place-items:center; border-radius:15px;
      color:#08251d; background:linear-gradient(135deg,var(--lime),var(--mint));
      box-shadow: 0 0 28px rgba(154,242,196,.25); font-size:20px;
    }
    .brand small { display:block; color:var(--muted); font-size:11px; font-weight:600; margin-top:-5px; }
    .top-note { color:var(--muted); font-size:13px; }
    .layout { display:grid; grid-template-columns: 265px minmax(0,1fr); gap:24px; align-items:start; }
    .sidebar {
      position: sticky; top: 102px; padding: 18px; border:1px solid var(--line);
      border-radius: var(--radius); background:rgba(11,43,36,.78);
      backdrop-filter:blur(18px); box-shadow:var(--shadow);
    }
    .side-label { color:#8eb8a5; font-size:11px; font-weight:800; letter-spacing:1.4px; padding:7px 12px 12px; }
    .nav-btn {
      width:100%; display:flex; align-items:center; gap:13px; text-align:right;
      padding:13px 14px; margin:4px 0; border:1px solid transparent; border-radius:15px;
      color:#c6ddd2; background:transparent; transition: .25s ease; font-size:14px; font-weight:700;
    }
    .nav-btn i { width:21px; color:#9bcdb2; text-align:center; font-size:16px; }
    .nav-btn:hover { transform:translateX(-4px); background:rgba(154,242,196,.08); color:white; }
    .nav-btn.active {
      color:#08251d; background:linear-gradient(100deg,var(--mint),var(--lime));
      box-shadow:0 9px 24px rgba(154,242,196,.17);
    }
    .nav-btn.active i { color:#174b36; }
    .side-foot { margin:20px 8px 5px; padding:15px 13px; border-top:1px solid var(--line); color:#91b5a4; font-size:12px; }
    .content { min-width:0; }
    .page { display:none; animation: pageIn .55s cubic-bezier(.2,.8,.2,1) both; }
    .page.active { display:block; }
    @keyframes pageIn { from { opacity:0; transform:translateY(18px) scale(.99); } to { opacity:1; transform:none; } }
    .hero {
      min-height:340px; position:relative; overflow:hidden; isolation:isolate;
      display:flex; align-items:flex-end; padding:clamp(25px,5vw,58px);
      border-radius:30px; margin-bottom:24px; border:1px solid rgba(255,255,255,.15);
      box-shadow:var(--shadow); background-size:cover; background-position:center;
    }
    .hero::before { content:""; position:absolute; inset:0; z-index:-1; background:linear-gradient(270deg,rgba(3,25,20,.94),rgba(4,30,24,.68) 53%,rgba(4,25,21,.14)); }
    .hero::after {
      content:""; position:absolute; width:290px; height:290px; border:1px solid rgba(220,255,228,.23);
      border-radius:50%; left:-75px; top:-100px; box-shadow:0 0 0 35px rgba(220,255,228,.035),0 0 0 70px rgba(220,255,228,.025);
      animation: float 8s ease-in-out infinite; z-index:-1;
    }
    @keyframes float { 0%,100%{transform:translateY(0) rotate(0)} 50%{transform:translateY(18px) rotate(8deg)} }
    .hero-copy { max-width:760px; }
    .eyebrow { display:inline-flex; align-items:center; gap:8px; padding:6px 13px; border:1px solid rgba(210,255,224,.25); border-radius:99px; color:#d5ffe5; background:rgba(8,40,31,.45); font-size:12px; font-weight:700; }
    .hero h1 { font-size:clamp(30px,4.2vw,52px); line-height:1.35; margin:16px 0 8px; font-weight:900; letter-spacing:-1px; }
    .hero p { color:#d2e8dc; font-size:clamp(14px,1.5vw,17px); max-width:690px; margin:0; }
    .hero-home { background-image:url("https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1800&q=85"); }
    .hero-articles { background-image:url("https://images.unsplash.com/photo-1490645935967-10de6ba17061?auto=format&fit=crop&w=1800&q=85"); }
    .hero-tips { background-image:url("https://images.unsplash.com/photo-1506126613408-eca07ce68773?auto=format&fit=crop&w=1800&q=85"); }
    .hero-about { background-image:url("https://images.unsplash.com/photo-1521737711867-e3b97375f902?auto=format&fit=crop&w=1800&q=85"); }
    .hero-contact { background-image:url("https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1800&q=85"); }
    .glass-card {
      padding:clamp(22px,3.5vw,38px); margin-bottom:22px; border-radius:var(--radius);
      border:1px solid var(--line); background:linear-gradient(145deg,rgba(18,57,47,.88),rgba(10,39,33,.82));
      box-shadow:var(--shadow); backdrop-filter:blur(12px);
    }
    .section-kicker { color:var(--mint); font-size:12px; font-weight:800; letter-spacing:1px; }
    h2 { color:#f2fff7; font-size:clamp(21px,2.5vw,28px); line-height:1.5; margin:7px 0 16px; }
    h3 { color:var(--lime); font-size:18px; margin:25px 0 10px; }
    p, li { color:#c4dacf; font-size:15px; }
    p { margin:10px 0 16px; }
    ul, ol { padding-right:23px; }
    li { margin:10px 0; padding-right:4px; }
    b { color:#eaffd9; }
    .quote {
      margin:24px 0; padding:20px 22px; border-right:4px solid var(--lime);
      border-radius:14px 0 0 14px; background:rgba(211,243,107,.07);
      color:#e6ffd9; font-size:17px; font-weight:600;
    }
    .feature-grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:15px; margin:20px 0 4px; }
    .feature {
      padding:20px; border-radius:18px; border:1px solid var(--line);
      background:rgba(255,255,255,.035); transition:.3s ease;
    }
    .feature:hover { transform:translateY(-6px); border-color:rgba(154,242,196,.45); background:rgba(154,242,196,.07); }
    .feature i { color:var(--lime); font-size:23px; margin-bottom:9px; }
    .feature strong { display:block; color:#effff4; font-size:15px; }
    .feature span { color:#9dbdaf; font-size:12px; }
    .article-image {
      width:100%; height:260px; object-fit:cover; border-radius:18px; display:block;
      margin:0 0 25px; filter:saturate(.88); transition:transform .7s ease,filter .7s ease;
    }
    .glass-card:hover .article-image { filter:saturate(1.08); }
    .image-frame { overflow:hidden; border-radius:18px; margin-bottom:25px; }
    .image-frame .article-image { margin:0; }
    .team-list { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:12px; margin-top:18px; }
    .team-member { padding:17px; border-radius:15px; border:1px solid var(--line); background:rgba(255,255,255,.045); color:#e9fff1; font-weight:800; }
    .team-member i { color:var(--mint); margin-left:8px; }
    .contact-link {
      display:inline-flex; align-items:center; gap:10px; padding:12px 18px; border-radius:13px;
      color:#08251d; text-decoration:none; font-weight:900; background:linear-gradient(100deg,var(--mint),var(--lime));
      transition:.25s ease; overflow-wrap:anywhere;
    }
    .contact-link:hover { transform:translateY(-3px); box-shadow:0 12px 28px rgba(154,242,196,.2); }
    footer { text-align:center; color:#789b8b; font-size:12px; padding:24px 10px 12px; }
    .reveal { opacity:0; transform:translateY(22px); transition:opacity .7s ease,transform .7s ease; }
    .reveal.visible { opacity:1; transform:none; }
    .progress { position:fixed; top:0; right:0; height:3px; width:0; background:linear-gradient(90deg,var(--mint),var(--lime)); z-index:100; box-shadow:0 0 12px var(--mint); }
    .mobile-menu { display:none; border:1px solid var(--line); background:rgba(154,242,196,.1); color:var(--mint); border-radius:12px; padding:10px 13px; }
    .mobile-nav { display:none; }
    @media (max-width:900px) {
      .shell { padding:14px; }
      .layout { grid-template-columns:1fr; }
      .sidebar { display:none; position:static; }
      .sidebar.open { display:block; }
      .mobile-menu { display:inline-flex; align-items:center; gap:8px; }
      .top-note { display:none; }
      .mobile-nav { display:block; }
      .feature-grid { grid-template-columns:1fr 1fr; }
    }
    @media (max-width:560px) {
      .shell { padding:10px; }
      .topbar { top:6px; padding:10px 12px; margin-bottom:14px; border-radius:16px; }
      .brand { font-size:15px; }
      .brand-mark { width:39px; height:39px; }
      .hero { min-height:300px; border-radius:22px; padding:24px; margin-bottom:15px; }
      .hero::before { background:linear-gradient(270deg,rgba(3,25,20,.95),rgba(4,30,24,.72)); }
      .glass-card { border-radius:19px; padding:20px; margin-bottom:15px; }
      .article-image { height:190px; }
      .feature-grid,.team-list { grid-template-columns:1fr; }
      p,li { font-size:14px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *,*::before,*::after { scroll-behavior:auto !important; animation-duration:.01ms !important; transition-duration:.01ms !important; }
      .reveal { opacity:1; transform:none; }
    }
  </style>
</head>
<body>
  <div class="progress" id="progress"></div>
  <div class="shell">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark"><i class="fa-solid fa-leaf"></i></div>
        <div>هارموني <small>الوجود والصحة · توازن يبدأ من الداخل</small></div>
      </div>
      <div class="top-note">مساحة للوعي، العافية، والحياة المتوازنة ✦</div>
      <button class="mobile-menu" id="menuToggle" aria-expanded="false"><i class="fa-solid fa-bars"></i> القائمة</button>
    </header>

    <div class="layout">
      <aside class="sidebar" id="sidebar">
        <div class="side-label">اكتشف هارموني</div>
        <button class="nav-btn active" data-page="home"><i class="fa-solid fa-seedling"></i> فلسفة التوازن</button>
        <button class="nav-btn" data-page="articles"><i class="fa-solid fa-book-open"></i> مقالات علمية ومفاهيمية</button>
        <button class="nav-btn" data-page="tips"><i class="fa-solid fa-spa"></i> أطروحات يومية</button>
        <button class="nav-btn" data-page="about"><i class="fa-solid fa-people-group"></i> فلسفتنا وفريق العمل</button>
        <button class="nav-btn" data-page="contact"><i class="fa-solid fa-comments"></i> حوار وتواصل</button>
        <div class="side-foot">🌿 المعرفة الواعية تصنع فرقاً صغيراً كل يوم.</div>
      </aside>

      <main class="content">
        <section class="page active" id="home">
          <div class="hero hero-home">
            <div class="hero-copy">
              <span class="eyebrow"><i class="fa-solid fa-sparkles"></i> فلسفة العيش بوعي</span>
              <h1>أنطولوجيا الجسد<br>والوعي الرقمي</h1>
              <p>استعادة التناغم الفسيولوجي والنفسي في عصر الشاشات والتدفق المعلوماتي.</p>
            </div>
          </div>
          <article class="glass-card reveal">
            <div class="section-kicker">01 — رؤيتنا</div>
            <h2>الجسد كمعبد للوعي: نحو فلسفة صحية جديدة</h2>
            <p>ليس الجسد البشري مجرد آلة بيولوجية نستهلكها لتأدية المهام، بل هو "المكان الأول" الذي نختبر من خلاله الوجود. إن الصحة الحقيقية في منظورها الفلسفي الحديث تتجاوز غياب المرض الفسيولوجي؛ إنها حالة من "التناغم الديناميكي" بين الخلايا، المشاعر، والمحيط البيئي.</p>
            <div class="quote">"إننا لا نملك أجساداً، بل نحن أجسادنا... وحين نفقد التواصل مع الحقيقة البيولوجية لجسدنا، ينفصل الوعي عن مرساه الأصلي."</div>
            <p>في عالم اليوم المحكوم بالسرعة والافتراضية، يتعرض الإنسان لما يُعرف بفقدان الاتصال بالتجربة الحية (Disembodiment). تهدف هذه المنصة إلى إعادة تأطير نمط الحياة الصحي كفعل مقاومة واعية ضد الخمول البيولوجي والتشتت الذهني، مستندة إلى علوم الأعصاب والطب الوقائي.</p>
            <div class="feature-grid">
              <div class="feature"><i class="fa-solid fa-brain"></i><strong>وعي ذهني</strong><span>مساحة للتركيز والهدوء</span></div>
              <div class="feature"><i class="fa-solid fa-heart-pulse"></i><strong>عافية متوازنة</strong><span>عادات صحية مستدامة</span></div>
              <div class="feature"><i class="fa-solid fa-leaf"></i><strong>حياة واعية</strong><span>انسجام مع العالم من حولنا</span></div>
            </div>
          </article>
        </section>

        <section class="page" id="articles">
          <div class="hero hero-articles">
            <div class="hero-copy">
              <span class="eyebrow"><i class="fa-solid fa-book-open"></i> معرفة تستند إلى البحث</span>
              <h1>الأطروحات والمقالات<br>الموثقة</h1>
              <p>قراءات تربط الفسيولوجيا بالتحليل السلوكي، وتفتح باب التساؤل والتعلّم.</p>
            </div>
          </div>
          <article class="glass-card reveal">
            <div class="image-frame"><img class="article-image" loading="lazy" src="https://images.unsplash.com/photo-1498837167922-ddd27525d352?auto=format&fit=crop&w=1400&q=85" alt="أطعمة متنوعة ضمن نمط غذائي متوازن"></div>
            <div class="section-kicker">مقال 01 — التغذية</div>
            <h2>ميكانيكا التغذية والتحول الميتابوليزمي</h2>
            <p>تُمثّل التغذية عملية كيميائية وحيوية يتم من خلالها تحويل البيئة الخارجية إلى خلايا داخلية. إن الطعام الذي نستهلكه ليس مجرد سعرات حرارية للتزود بالمهام، بل هو مدخل يؤثر في وظائف الجسم وتنظيمها.</p>
            <h3>الأبعاد العلمية للتغذية وتجدد الخلايا</h3>
            <ol>
              <li><b>المرونة الميتابوليزمية (Metabolic Flexibility):</b> ترتبط قدرة الجسم على استخدام مصادر الطاقة المختلفة بنمط التغذية والنشاط والصحة الأيضية العامة.</li>
              <li><b>الحركة والإجهاد التأكسدي:</b> يرتبط النشاط البدني المنتظم بوظائف الدماغ والصحة العامة، كما تسهم عوامل النمو العصبي في دعم التعلّم والذاكرة.</li>
              <li><b>محور الأمعاء والدماغ (Gut-Brain Axis):</b> توجد علاقة تواصل معقدة بين الجهاز الهضمي والجهاز العصبي، ويُعد الميكروبيوم أحد مجالات البحث النشطة.</li>
            </ol>
            <p><b>للاطلاع العلمي:</b> Nature Reviews Endocrinology · المعاهد الوطنية للصحة NIH.</p>
          </article>
          <article class="glass-card reveal">
            <div class="image-frame"><img class="article-image" loading="lazy" src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1400&q=85" alt="شخص يستخدم الحاسوب والأجهزة الرقمية"></div>
            <div class="section-kicker">مقال 02 — الوعي الرقمي</div>
            <h2>السيكولوجيا الرقمية وفلسفة الترطيب</h2>
            <p>يقف الإنسان المعاصر على مفترق طرق بين واقع حيوي يحتاج المادة، وواقع افتراضي يمتص الانتباه. لذلك يصبح بناء علاقة متوازنة مع التقنية جزءاً من العناية بالنفس.</p>
            <h3>التوازن البيولوجي في العصر الرقمي</h3>
            <ul>
              <li><b>الترطيب (Hydration):</b> يساعد شرب الماء بانتظام على دعم الوظائف الطبيعية للجسم، وقد يؤثر نقص السوائل في الانتباه والشعور بالإجهاد.</li>
              <li><b>الاستراحة الرقمية (Digital Detox):</b> وضع حدود مرنة لاستخدام الأجهزة وأخذ فواصل من الإشعارات قد يساعد على حماية الانتباه وتنظيم الوقت.</li>
              <li><b>إعادة الاتصال بالواقع:</b> تخصيص وقت للأنشطة الواقعية والهوايات والتواصل الاجتماعي يخلق توازناً أفضل مع العالم الافتراضي.</li>
            </ul>
            <p><b>للاطلاع العلمي:</b> الجمعية الأمريكية لعلم النفس APA · دوريات الجمعية الطبية الأمريكية.</p>
          </article>
        </section>

        <section class="page" id="tips">
          <div class="hero hero-tips">
            <div class="hero-copy">
              <span class="eyebrow"><i class="fa-solid fa-sun"></i> خطوات صغيرة وأثر مستمر</span>
              <h1>أطروحات وركائز<br>يومية</h1>
              <p>تطبيقات سلوكية بسيطة لتجسيد فلسفة التوازن البيولوجي في الحياة اليومية.</p>
            </div>
          </div>
          <article class="glass-card reveal">
            <div class="image-frame"><img class="article-image" loading="lazy" src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&w=1400&q=85" alt="جلسة يوغا واسترخاء في الطبيعة"></div>
            <div class="section-kicker">روتين متوازن</div>
            <h2>ركائز الحياة الواعية والمستدامة</h2>
            <ul>
              <li><b>النوم والإيقاع اليومي (Circadian Rhythm):</b> يساعد انتظام مواعيد النوم والاستيقاظ على دعم الساعة البيولوجية ووظائف الجسم.</li>
              <li><b>الوعي في الاستهلاك الغذائي:</b> اختر وجبات متنوعة ومتوازنة، واستمع إلى إشارات الجوع والشبع دون اتباع قواعد قاسية أو حرمان.</li>
              <li><b>الوعي المعرفي:</b> تحقّق من مصادر المعلومات الصحية قبل تبنيها أو مشاركتها، وميّز بين البحث العلمي والرأي الشخصي.</li>
              <li><b>إراحة العين:</b> جرّب قاعدة 20-20-20 أثناء استخدام الشاشات: كل 20 دقيقة، انظر إلى شيء يبعد نحو 20 قدماً لمدة 20 ثانية.</li>
            </ul>
          </article>
        </section>

        <section class="page" id="about">
          <div class="hero hero-about">
            <div class="hero-copy">
              <span class="eyebrow"><i class="fa-solid fa-people-group"></i> فريق الرؤية</span>
              <h1>من نحن؟</h1>
              <p>عقول شابة توظّف المعرفة والتكنولوجيا لبناء مجتمع أكثر وعياً.</p>
            </div>
          </div>
          <article class="glass-card reveal">
            <div class="image-frame"><img class="article-image" loading="lazy" src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=1400&q=85" alt="فريق يتعاون حول طاولة عمل"></div>
            <div class="section-kicker">رؤيتنا الإنسانية</div>
            <h2>المعرفة والتقنية في خدمة الإنسان</h2>
            <p>نحن فريق من الطلاب تجمعنا رؤية واحدة: إعادة بناء العلاقة بين الإنسان والتقنية على أسس صحية وفلسفية رصينة. نؤمن بأن المعرفة الموثوقة هي الخطوة الأولى نحو بناء مجتمع يتمتع بالوعي الذاتي والسلامة الفسيولوجية. ينطلق مشروعنا من الإيمان بأن التكنولوجيا يجب أن تكون أداة لتسخير طاقات الإنسان، لا قيداً يحدّ من إمكاناته الجسدية والعقلية.</p>
            <h3>فريق العمل والقائمون على تطوير المشروع</h3>
            <div class="team-list">
              <div class="team-member"><i class="fa-solid fa-user-astronaut"></i> مجد علي</div>
              <div class="team-member"><i class="fa-solid fa-user-astronaut"></i> جواد القواقزه</div>
              <div class="team-member"><i class="fa-solid fa-user-astronaut"></i> عمر الهيبه</div>
            </div>
          </article>
        </section>

        <section class="page" id="contact">
          <div class="hero hero-contact">
            <div class="hero-copy">
              <span class="eyebrow"><i class="fa-solid fa-paper-plane"></i> نرحب بصوتك</span>
              <h1>حوار وتواصل<br>بناء</h1>
              <p>الأفكار والأسئلة بداية كل مشروع يتطور وينمو.</p>
            </div>
          </div>
          <article class="glass-card reveal">
            <div class="image-frame"><img class="article-image" loading="lazy" src="https://images.unsplash.com/photo-1423666639041-f56000c27a9a?auto=format&fit=crop&w=1400&q=85" alt="رسائل وتواصل"></div>
            <div class="section-kicker">ابقَ على تواصل</div>
            <h2>قنوات التواصل العلمي والفلسفي</h2>
            <p>يسعدنا استقبال مقترحاتكم وآرائكم وتساؤلاتكم حول المحتوى المطروح عبر البريد الإلكتروني المخصص للفريق:</p>
            <a class="contact-link" href="mailto:majd911saleh@gmail.com"><i class="fa-regular fa-envelope"></i> majd911saleh@gmail.com</a>
            <p style="margin-top:20px;color:#9ebcad">نرحب بمساهماتكم في تطوير المنصة ونشر الوعي والتوازن البيولوجي.</p>
          </article>
        </section>

        <footer>جميع الحقوق محفوظة — مشروع فلسفة نمط الحياة الصحي © 2026 <span style="color:#b7ef9b">✦</span> صُنع بعناية</footer>
      </main>
    </div>
  </div>

  <script>
    const navButtons = document.querySelectorAll(".nav-btn");
    const pages = document.querySelectorAll(".page");
    const sidebar = document.getElementById("sidebar");
    const menuToggle = document.getElementById("menuToggle");

    function showPage(pageId) {
      pages.forEach(page => page.classList.toggle("active", page.id === pageId));
      navButtons.forEach(btn => btn.classList.toggle("active", btn.dataset.page === pageId));
      sidebar.classList.remove("open");
      menuToggle.setAttribute("aria-expanded", "false");
      menuToggle.innerHTML = '<i class="fa-solid fa-bars"></i> القائمة';
      window.scrollTo({ top: 0, behavior: "smooth" });
      observeReveals();
    }

    navButtons.forEach(button => {
      button.addEventListener("click", () => showPage(button.dataset.page));
    });

    menuToggle.addEventListener("click", () => {
      const opened = sidebar.classList.toggle("open");
      menuToggle.setAttribute("aria-expanded", String(opened));
      menuToggle.innerHTML = opened
        ? '<i class="fa-solid fa-xmark"></i> إغلاق'
        : '<i class="fa-solid fa-bars"></i> القائمة';
    });

    let revealObserver;
    function observeReveals() {
      if (revealObserver) revealObserver.disconnect();
      revealObserver = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add("visible");
            revealObserver.unobserve(entry.target);
          }
        });
      }, { threshold: 0.12 });
      document.querySelectorAll(".page.active .reveal").forEach(el => revealObserver.observe(el));
    }
    observeReveals();

    window.addEventListener("scroll", () => {
      const max = document.documentElement.scrollHeight - window.innerHeight;
      const progress = max > 0 ? (window.scrollY / max) * 100 : 0;
      document.getElementById("progress").style.width = progress + "%";
    }, { passive: true });
  </script>
</body>
</html>
