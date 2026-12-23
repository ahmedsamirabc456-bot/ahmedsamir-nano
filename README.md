# ahmedsamir-nano
My Nanoscience Simulation - AhmedSamirGhazy Nano
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>الطاقة الشمسية | فريق جمعية الأورمان</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #070d19;
      --bg-card: rgba(15, 23, 42, 0.85);
      --gold: #f59e0b;
      --gold-light: #fcd34d;
      --cyan: #06b6d4;
      --emerald: #10b981;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Cairo', sans-serif;
    }

    body {
      background: radial-gradient(circle at top right, #1e293b 0%, #070d19 60%, #020617 100%);
      color: var(--text-main);
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    /* Progress Bar */
    .progress-container {
      width: 100%;
      height: 5px;
      background: rgba(255, 255, 255, 0.1);
      position: fixed;
      top: 0;
      right: 0;
      z-index: 100;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--gold), var(--cyan));
      transition: width 0.4s ease;
    }

    /* Slides Wrapper */
    .slides-wrapper {
      flex: 1;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .slide {
      position: absolute;
      width: 100%;
      max-width: 960px;
      min-height: 75vh;
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 24px;
      padding: 40px 35px;
      backdrop-filter: blur(12px);
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.6);
      opacity: 0;
      transform: translateX(-40px) scale(0.96);
      pointer-events: none;
      transition: all 0.5s cubic-bezier(0.22, 1, 0.36, 1);
      display: flex;
      flex-direction: column;
      justify-content: center;
      overflow-y: auto;
      max-height: 82vh;
    }

    .slide.active {
      opacity: 1;
      transform: translateX(0) scale(1);
      pointer-events: auto;
      z-index: 10;
    }

    .badge {
      display: inline-block;
      background: rgba(245, 158, 11, 0.15);
      color: var(--gold-light);
      border: 1px solid rgba(245, 158, 11, 0.4);
      padding: 6px 16px;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 18px;
      width: fit-content;
    }

    h1 {
      font-size: clamp(2rem, 4.5vw, 3.3rem);
      font-weight: 900;
      line-height: 1.25;
      margin-bottom: 15px;
      background: linear-gradient(135deg, #ffffff 30%, var(--gold-light) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    h2 {
      font-size: clamp(1.5rem, 3vw, 2.2rem);
      font-weight: 800;
      color: var(--gold-light);
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    p {
      font-size: clamp(1rem, 1.8vw, 1.2rem);
      line-height: 1.8;
      color: #e2e8f0;
      margin-bottom: 15px;
    }

    /* Team Grid with Photos */
    .team-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
      margin-top: 25px;
    }

    .team-card {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 16px;
      padding: 18px 14px;
      text-align: center;
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .team-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
    }

    .team-photo {
      width: 90px;
      height: 90px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid var(--gold);
      margin-bottom: 10px;
      background: rgba(255, 255, 255, 0.08);
    }

    .team-name {
      font-size: 1.15rem;
      font-weight: 700;
      color: #fff;
    }

    /* Content Cards */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-top: 15px;
    }

    .info-card {
      background: rgba(255, 255, 255, 0.04);
      border-right: 4px solid var(--cyan);
      padding: 18px;
      border-radius: 14px;
    }

    .info-card.gold-border { border-right-color: var(--gold); }
    .info-card.green-border { border-right-color: var(--emerald); }

    .info-card h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
      color: #fff;
    }

    .info-card p {
      font-size: 0.98rem;
      color: var(--text-muted);
      margin: 0;
    }

    /* Interactive Calculator */
    .calc-box {
      background: rgba(2, 6, 23, 0.7);
      border: 1px solid rgba(6, 182, 212, 0.35);
      border-radius: 18px;
      padding: 22px;
      margin-top: 15px;
    }

    .slider-group {
      margin-bottom: 18px;
    }

    .slider-label {
      display: flex;
      justify-content: space-between;
      font-weight: 700;
      margin-bottom: 8px;
      font-size: 1.05rem;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--gold);
      cursor: pointer;
    }

    .calc-results {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 12px;
      margin-top: 15px;
    }

    .result-pill {
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.35);
      border-radius: 12px;
      padding: 14px;
      text-align: center;
    }

    .result-pill .val {
      font-size: 1.5rem;
      font-weight: 900;
      color: #34d399;
      display: block;
    }

    .result-pill .lbl {
      font-size: 0.88rem;
      color: #cbd5e1;
    }

    /* Footer Controls */
    .controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 28px;
      background: rgba(2, 6, 23, 0.85);
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      z-index: 50;
    }

    .btn {
      background: linear-gradient(135deg, var(--gold), #d97706);
      color: #000;
      border: none;
      padding: 10px 24px;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.2s, opacity 0.2s;
    }

    .btn:hover:not(:disabled) {
      transform: scale(1.04);
    }

    .btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.2);
    }

    .slide-counter {
      font-weight: 700;
      color: var(--gold-light);
      font-size: 1rem;
    }

    .sun-icon {
      font-size: 3.5rem;
      margin-bottom: 10px;
      display: inline-block;
      animation: spin 16s linear infinite;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
  </style>
</head>
<body>

  <div class="progress-container">
    <div class="progress-bar" id="progressBar"></div>
  </div>

  <div class="slides-wrapper">

    <!-- Slide 1: Cover -->
    <section class="slide active">
      <div style="text-align: center;">
        <span class="sun-icon">☀️</span><br>
        <span class="badge">فريق جمعية الأورمان</span>
        <h1>الطاقة الشمسية<br>مستقبل الطاقة النظيفة والمستدامة</h1>
        <p style="color: var(--text-muted); max-width: 650px; margin: 0 auto;">
          عرض تقديمي تفاعلي يستعرض أهمية الطاقة الشمسية، آلية عملها، ومستقبلها في مصر والعالم.
        </p>

        <div class="team-grid">
          <div class="team-card">
            <img src="ahmed.jpg" alt="أحمد سمير" class="team-photo">
            <div class="team-name">أحمد سمير</div>
          </div>
          <div class="team-card">
            <img src="ali.jpg" alt="علي الرداد" class="team-photo">
            <div class="team-name">علي الرداد</div>
          </div>
          <div class="team-card">
            <img src="habiba.jpg" alt="حبيبة" class="team-photo">
            <div class="team-name">حبيبة</div>
          </div>
          <div class="team-card">
            <img src="nour.jpg" alt="نور" class="team-photo">
            <div class="team-name">نور</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Slide 2: What is Solar Energy -->
    <section class="slide">
      <span class="badge">مقدمة</span>
      <h2>ما هي الطاقة الشمسية؟</h2>
      <p>
        الطاقة الشمسية هي الضوء والحرارة المنبعثان من الشمس، واللذان يتم تحويلهما إلى طاقة كهربائية أو حرارية باستخدام تقنيات حديثة وصديقة للبيئة. تُعد الشمس أكبر وأنظف مصدر طاقة متجدد على وجه الأرض.
      </p>
      <div class="cards-grid">
        <div class="info-card gold-border">
          <h3>♻️ طاقة متجددة لا تنضب</h3>
          <p>متوفرة يومياً ومستمرة لمليارات السنين بعكس الوقود الأحفوري.</p>
        </div>
        <div class="info-card green-border">
          <h3>🌍 صديقة للبيئة</h3>
          <p>لا تصدر أي غازات دفيئة أو انبعاثات كربونية مسببة للاحتباس الحراري.</p>
        </div>
        <div class="info-card">
          <h3>💰 توفير اقتصادي</h3>
          <p>تقلل فواتير الكهرباء على المدى الطويل وتكاليف صيانتها منخفضة جداً.</p>
        </div>
      </div>
    </section>

    <!-- Slide 3: How Solar Panels Work -->
    <section class="slide">
      <span class="badge">آلية العمل</span>
      <h2>كيف تعمل الألواح الشمسية؟</h2>
      <p>تعتمد الألواح الشمسية (الخلايا الكهروضوئية - PV) على <strong>التأثير الكهروضوئي</strong> لتحويل ضوء الشمس مباشرة إلى كهرباء:</p>
      <div class="cards-grid">
        <div class="info-card gold-border">
          <h3>1. امتصاص الفوتونات</h3>
          <p>يسقط ضوء الشمس (الفوتونات) على طبقة السيليكون شبه الموصلة في اللوح الشمسي.</p>
        </div>
        <div class="info-card">
          <h3>2. تحرير الإلكترونات</h3>
          <p>تمنح الفوتونات طاقة للإلكترونات فتتحرر وتتحرك في اتجاه واحد مكونة تياراً كهربائياً مستمراً (DC).</p>
        </div>
        <div class="info-card green-border">
          <h3>3. العاكس (Inverter)</h3>
          <p>يحوّل التيار المستمر (DC) إلى تيار متردد (AC) مناسب لتشغيل المنازل والمصانع.</p>
        </div>
      </div>
    </section>

    <!-- Slide 4: Types of Solar Tech -->
    <section class="slide">
      <span class="badge">التقنيات</span>
      <h2>أنواع أنظمة الطاقة الشمسية</h2>
      <div class="cards-grid">
        <div class="info-card gold-border">
          <h3>1. الخلايا الكهروضوئية (PV)</h3>
          <p>الأكثر انتشاراً في المنازل ومحطات الكهرباء؛ تحوّل الضوء مباشرة إلى كهرباء باستخدام ألواح السيليكون.</p>
        </div>
        <div class="info-card">
          <h3>2. الطاقة الشمسية الحرارية</h3>
          <p>تستخدم المرايا لتركيز حرارة الشمس لتسخين المياه أو تشغيل توربينات توليد الكهرباء (CSP).</p>
        </div>
        <div class="info-card green-border">
          <h3>3. تطبيقات النانو تكنولوجي</h3>
          <p>تُستخدم المواد النانوية والنقاط الكمومية (Quantum Dots) لزيادة كفاءة الألواح الشمسية وتقليل تكلفتها.</p>
        </div>
      </div>
    </section>

    <!-- Slide 5: Interactive Simulator -->
    <section class="slide">
      <span class="badge">تجربة تفاعلية</span>
      <h2>احسب بنفسك: إنتاجية الألواح الشمسية ⚡</h2>
      <p>حرك الأشرطة لتعرف كمية الكهرباء التي ينتجها النظام الشمسي وتأثيره الإيجابي على البيئة:</p>

      <div class="calc-box">
        <div class="slider-group">
          <div class="slider-label">
            <span>عدد الألواح الشمسية (قدرة اللوح 550W)</span>
            <span id="panelsVal" style="color: var(--gold-light);">6 ألواح</span>
          </div>
          <input type="range" id="panelsSlider" min="1" max="30" value="6">
        </div>

        <div class="slider-group">
          <div class="slider-label">
            <span>ساعات الشمس المباشرة يومياً</span>
            <span id="hoursVal" style="color: var(--cyan);">7 ساعات</span>
          </div>
          <input type="range" id="hoursSlider" min="2" max="12" value="7">
        </div>

        <div class="calc-results">
          <div class="result-pill">
            <span class="val" id="dailyKwh">18.5</span>
            <span class="lbl">كيلووات/ساعة يومياً</span>
          </div>
          <div class="result-pill">
            <span class="val" id="monthlyKwh">554</span>
            <span class="lbl">كيلووات/ساعة شهرياً</span>
          </div>
          <div class="result-pill">
            <span class="val" id="co2Saved">2.8</span>
            <span class="lbl">طن CO₂ يتم منعها سنوياً</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Slide 6: Solar Energy in Egypt -->
    <section class="slide">
      <span class="badge">رؤية مصر</span>
      <h2>الطاقة الشمسية في مصر (مجمع بنبان)</h2>
      <p>
        تقع مصر ضمن <strong>"حزام الشمس العالمي"</strong>، مما يجعلها من أغنى دول العالم بالطاقة الشمسية بمتوسط سطوع يتراوح بين 9 و11 ساعة يومياً.
      </p>
      <div class="cards-grid">
        <div class="info-card gold-border">
          <h3>☀️ مجمع بنبان بأسوان</h3>
          <p>أحد أكبر مجمعات الطاقة الشمسية في العالم بقدرة تتجاوز 1,465 ميجاوات لتغطية احتياجات مئات الآلاف من المنازل.</p>
        </div>
        <div class="info-card green-border">
          <h3>🌱 رؤية مصر 2030</h3>
          <p>التوسع في الطاقة المتجددة والهيدروجين الأخضر لتقليل الاعتماد على الوقود الأحفوري.</p>
        </div>
      </div>
    </section>

    <!-- Slide 7: Challenges & Conclusion -->
    <section class="slide">
      <span class="badge">التحديات والخاتمة</span>
      <h2>التحديات والحلول المستقبلية</h2>
      <div class="cards-grid">
        <div class="info-card gold-border">
          <h3>التحديات الحالية</h3>
          <p>• ارتفاع التكلفة المبدئية للتركيب والبطاريات.<br>• انخفاض الإنتاج ليلاً أو في الأيام الغائمة.<br>• تراكم الأتربة على الألواح وتأثيرها على الكفاءة.</p>
        </div>
        <div class="info-card green-border">
          <h3>الحلول المستقبلية</h3>
          <p>• تطوير بطاريات تخزين عالية الكفاءة.<br>• استخدام طلاءات نانوية ذاتية التنظيف للألواح.<br>• دمج الأنظمة الشمسية مع الذكاء الاصطناعي لإدارة الشبكات.</p>
        </div>
      </div>
      <div style="text-align: center; margin-top: 28px; padding-top: 18px; border-top: 1px solid rgba(255,255,255,0.1);">
        <h3 style="color: var(--gold-light); font-size: 1.4rem;">شكراً لحسن استماعكم! 🌹</h3>
        <p style="color: var(--text-muted); font-size: 1rem; margin-top: 6px;">
          فريق جمعية الأورمان: أحمد سمير • علي الرداد • حبيبة • نور
        </p>
      </div>
    </section>

  </div>

  <!-- Navigation Controls -->
  <div class="controls">
    <button class="btn btn-secondary" id="prevBtn" disabled>السابق</button>
    <div class="slide-counter" id="slideCounter">1 / 7</div>
    <button class="btn" id="nextBtn">التالي</button>
  </div>

  <script>
    const slides = document.querySelectorAll('.slide');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const slideCounter = document.getElementById('slideCounter');
    const progressBar = document.getElementById('progressBar');
    let currentSlide = 0;

    function updateSlides() {
      slides.forEach((slide, index) => {
        slide.classList.toggle('active', index === currentSlide);
      });
      prevBtn.disabled = currentSlide === 0;
      nextBtn.disabled = currentSlide === slides.length - 1;
      slideCounter.textContent = `${currentSlide + 1} / ${slides.length}`;
      const progress = ((currentSlide + 1) / slides.length) * 100;
      progressBar.style.width = `${progress}%`;
    }

    prevBtn.addEventListener('click', () => {
      if (currentSlide > 0) {
        currentSlide--;
        updateSlides();
      }
    });

    nextBtn.addEventListener('click', () => {
      if (currentSlide < slides.length - 1) {
        currentSlide++;
        updateSlides();
      }
    });

    // Keyboard navigation
    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowLeft') {
        if (currentSlide < slides.length - 1) { currentSlide++; updateSlides(); }
      } else if (e.key === 'ArrowRight') {
        if (currentSlide > 0) { currentSlide--; updateSlides(); }
      }
    });

    // Interactive Calculator Logic
    const panelsSlider = document.getElementById('panelsSlider');
    const hoursSlider = document.getElementById('hoursSlider');
    const panelsVal = document.getElementById('panelsVal');
    const hoursVal = document.getElementById('hoursVal');
    const dailyKwh = document.getElementById('dailyKwh');
    const monthlyKwh = document.getElementById('monthlyKwh');
    const co2Saved = document.getElementById('co2Saved');

    function calculateSolar() {
      const panels = Number(panelsSlider.value);
      const hours = Number(hoursSlider.value);
      const panelKw = 0.55; // 550W panel
      const efficiency = 0.80; // system losses factor

      const daily = panels * panelKw * hours * efficiency;
      const monthly = daily * 30;
      const yearlyTonsCo2 = (daily * 365 * 0.42) / 1000;

      panelsVal.textContent = `${panels} ${panels === 1 ? 'لوح' : (panels <= 10 ? 'ألواح' : 'لوحاً')}`;
      hoursVal.textContent = `${hours} ساعات`;
      dailyKwh.textContent = daily.toFixed(1);
      monthlyKwh.textContent = Math.round(monthly);
      co2Saved.textContent = yearlyTonsCo2.toFixed(1);
    }

    panelsSlider.addEventListener('input', calculateSolar);
    hoursSlider.addEventListener('input', calculateSolar);

    updateSlides();
    calculateSolar();
  </script>
</body>
</html>
