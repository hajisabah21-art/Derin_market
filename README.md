<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>دێرین مارکێت — دهۆک</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #eef2ef;
      --card: #fcfdfb;
      --ink: #18231d;
      --muted: #56635c;
      --accent: #1f5c3d;
      --accent-soft: #e6efe9;
      --border: #dce5df;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Noto Naskh Arabic", sans-serif;
      background: var(--bg);
      color: var(--ink);
      min-height: 100vh;
      padding: 24px 14px;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      line-height: 1.75;
    }

    .card {
      width: 100%;
      max-width: 520px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 28px 22px;
      box-shadow: 0 18px 40px rgba(24, 35, 29, 0.08);
    }

    .header {
      text-align: center;
      margin-bottom: 20px;
    }

    .badge {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-size: 13px;
      font-weight: 700;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 28px;
      color: var(--accent);
      margin-bottom: 4px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 15px;
    }

    .info-box {
      background: #f4f7f5;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px 16px;
      margin-bottom: 16px;
      font-size: 15px;
    }

    .info-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 4px 0;
    }

    .ltr {
      direction: ltr;
      unicode-bidi: isolate;
      font-weight: 700;
    }

    .actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      text-decoration: none;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 11px 12px;
      font-family: inherit;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      background: var(--accent-soft);
      color: var(--ink);
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    .social-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 20px;
    }

    .section-title {
      font-size: 17px;
      font-weight: 700;
      color: var(--accent);
      margin: 18px 0 10px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
    }

    .products {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .product {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 14px;
    }

    .toast {
      text-align: center;
      font-size: 13px;
      color: var(--accent);
      min-height: 20px;
      margin-bottom: 8px;
      font-weight: 600;
    }

    .map-link {
      display: block;
      text-align: center;
      margin-top: 14px;
      padding: 11px;
      border-radius: 12px;
      background: #f4f7f5;
      border: 1px solid var(--border);
      color: var(--accent);
      text-decoration: none;
      font-weight: 700;
    }

    @media (max-width: 440px) {
      .actions, .social-grid, .products {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <main class="card">
    <header class="header">
      <div class="badge">بەرهەمی تازە و خۆماڵی</div>
      <h1>دێرین مارکێت</h1>
      <p class="subtitle">دهۆک — حشرتا بنی</p>
    </header>

    <section class="info-box">
      <div class="info-row">
        <span>کاتی کارکردن:</span>
        <strong>٧:٠٠ بەیانی تا ٩:٠٠ شەو</strong>
      </div>
      <div class="info-row">
        <span>تەلەفۆن:</span>
        <span class="ltr">+9647503345535</span>
      </div>
    </section>

    <div class="actions">
      <button class="btn btn-primary" type="button" onclick="copyPhone()">کۆپیکردنی ژمارە</button>
      <a class="btn" href="tel:+9647503345535">پەیوەندی</a>
    </div>
    <div id="toast" class="toast"></div>

    <div class="social-grid">
      <a class="btn" href="https://wa.me/9647503345535" target="_blank" rel="noopener">واتساپ</a>
      <a class="btn" href="https://instagram.com" target="_blank" rel="noopener">ئینستاگرام</a>
      <a class="btn" href="https://tiktok.com" target="_blank" rel="noopener">تیک تۆک</a>
      <a class="btn" href="https://snapchat.com" target="_blank" rel="noopener">سناپچات</a>
    </div>

    <h2 class="section-title">بەرهەمە سەرەکییەکان</h2>
    <div class="products">
      <div class="product">شیر و ماستی مەڕی تازە</div>
      <div class="product">پەنیر و لۆرکی کوردی</div>
      <div class="product">دەو و شیرێژ</div>
      <div class="product">کەشک و ژاژی</div>
      <div class="product">تەحینی کونجی زێباری</div>
      <div class="product">تەحینی ئامێدی و نیشک</div>
    </div>

    <a class="map-link" href="https://maps.google.com/?q=Duhok" target="_blank" rel="noopener">
      بینینی شوێن لەسەر نەخشە (حشرتا بنی)
    </a>
  </main>

  <script>
    function copyPhone() {
      const phone = "+9647503345535";
      const toast = document.getElementById("toast");
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(phone).then(() => {
          toast.textContent = "ژمارەکە کۆپی کرا";
        }).catch(() => {
          toast.textContent = phone;
        });
      } else {
        toast.textContent = phone;
      }
    }
  </script>
</body>
</html>
