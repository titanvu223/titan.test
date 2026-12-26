<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lạc Việt Tử Vi — Luận Giải Mệnh Lý & Gieo Quẻ</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600&family=Noto+Serif:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-paper: #f5efe4;
      --bg-card: #fcf9f2;
      --bg-soft: #f1e9d8;
      --ink-main: #2b2118;
      --ink-sub: #615244;
      --ink-muted: #877666;
      --red-seal: #8c2318;
      --red-seal-hover: #701a11;
      --gold: #b88e44;
      --border: #dbccb2;
      --border-strong: #c6b18f;
      --shadow: 0 10px 30px rgba(43, 33, 24, 0.08);
      --radius: 10px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Noto Serif', Georgia, serif;
      background-color: var(--bg-paper);
      background-image:
        radial-gradient(circle at 18% 12%, rgba(184, 142, 68, 0.11), transparent 45%),
        radial-gradient(circle at 82% 85%, rgba(140, 35, 24, 0.07), transparent 45%),
        url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.032'/%3E%3C/svg%3E");
      color: var(--ink-main);
      line-height: 1.8;
      min-height: 100vh;
      padding: 32px 16px 64px;
    }

    .container {
      max-width: 740px;
      margin: 0 auto;
    }

    /* Phần đầu trang cổ điển */
    header {
      text-align: center;
      margin-bottom: 28px;
    }

    .seal-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 46px;
      height: 46px;
      border: 2px solid var(--red-seal);
      border-radius: 6px;
      color: var(--red-seal);
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 1px;
      line-height: 1.15;
      margin-bottom: 12px;
      background: rgba(140, 35, 24, 0.04);
      box-shadow: inset 0 0 0 2px var(--bg-paper), inset 0 0 0 3px rgba(140, 35, 24, 0.35);
    }

    header h1 {
      font-size: clamp(1.75rem, 4vw, 2.3rem);
      font-weight: 700;
      color: var(--ink-main);
      letter-spacing: 0.5px;
      margin-bottom: 6px;
    }

    header p {
      font-size: 0.96rem;
      color: var(--ink-sub);
      font-style: italic;
    }

    .divider {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 16px auto 0;
      max-width: 240px;
      color: var(--gold);
      font-size: 0.9rem;
    }

    .divider::before,
    .divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--border-strong), transparent);
    }

    /* Khung thẻ giấy cổ */
    .classic-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 28px 30px;
      box-shadow: var(--shadow);
      position: relative;
    }

    .classic-card::before {
      content: "";
      position: absolute;
      inset: 7px;
      border: 1px solid rgba(184, 142, 68, 0.25);
      border-radius: 6px;
      pointer-events: none;
    }

    /* Khu vực nhập liệu */
    .form-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 18px;
      position: relative;
      z-index: 1;
    }

    .field-group label.field-label {
      display: block;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.86rem;
      font-weight: 600;
      color: var(--ink-sub);
      margin-bottom: 7px;
      text-transform: uppercase;
      letter-spacing: 0.6px;
    }

    .text-input {
      width: 100%;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 1rem;
      color: var(--ink-main);
      background: #fffdf8;
      border: 1px solid var(--border-strong);
      border-radius: 7px;
      padding: 12px 14px;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .text-input::placeholder {
      color: #a69787;
    }

    .text-input:focus {
      border-color: var(--red-seal);
      box-shadow: 0 0 0 3px rgba(140, 35, 24, 0.1);
    }

    .dob-row {
      display: grid;
      grid-template-columns: 1fr 1fr 1.35fr;
      gap: 10px;
    }

    .dob-row .text-input {
      text-align: center;
    }

    /* 3 nút chọn chủ đề */
    .topic-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .topic-option {
      position: relative;
    }

    .topic-option input {
      position: absolute;
      opacity: 0;
      pointer-events: none;
    }

    .topic-card {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 14px 10px;
      border: 1px solid var(--border-strong);
      border-radius: 8px;
      background: #fffdf8;
      cursor: pointer;
      transition: all 0.2s ease;
      height: 100%;
    }

    .topic-card:hover {
      border-color: var(--gold);
      background: #fbf6eb;
    }

    .topic-icon {
      font-size: 1.35rem;
      margin-bottom: 4px;
      line-height: 1;
    }

    .topic-title {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--ink-main);
    }

    .topic-sub {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.76rem;
      color: var(--ink-muted);
      margin-top: 2px;
    }

    .topic-option input:checked + .topic-card {
      border-color: var(--red-seal);
      background: rgba(140, 35, 24, 0.06);
      box-shadow: 0 0 0 1px var(--red-seal);
    }

    .topic-option input:checked + .topic-card .topic-title {
      color: var(--red-seal);
    }

    /* Nút xác nhận / gieo quẻ */
    .submit-btn {
      width: 100%;
      margin-top: 6px;
      padding: 14px 20px;
      background: var(--red-seal);
      color: #fcf9f2;
      border: none;
      border-radius: 8px;
      font-family: 'Noto Serif', serif;
      font-size: 1.06rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
    }

    .submit-btn:hover {
      background: var(--red-seal-hover);
    }

    .submit-btn:active {
      transform: translateY(1px);
    }

    .error-msg {
      display: none;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.88rem;
      color: var(--red-seal);
      background: rgba(140, 35, 24, 0.07);
      border: 1px solid rgba(140, 35, 24, 0.25);
      border-radius: 6px;
      padding: 10px 14px;
    }

    /* Trạng thái đang lập quẻ */
    .loading-box {
      display: none;
      text-align: center;
      padding: 36px 20px;
      color: var(--ink-sub);
      font-style: italic;
    }

    .loading-spinner {
      width: 34px;
      height: 34px;
      border: 2px solid var(--border);
      border-top-color: var(--red-seal);
      border-radius: 50%;
      margin: 0 auto 12px;
      animation: spin 0.8s linear infinite;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    /* Khu vực kết quả */
    #resultSection {
      display: none;
      margin-top: 26px;
      animation: fadeUp 0.45s ease;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .result-header {
      text-align: center;
      padding-bottom: 18px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 22px;
    }

    .result-tag {
      display: inline-block;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.78rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--red-seal);
      background: rgba(140, 35, 24, 0.08);
      padding: 4px 12px;
      border-radius: 99px;
      margin-bottom: 8px;
    }

    .result-name {
      font-size: 1.48rem;
      font-weight: 700;
      color: var(--ink-main);
    }

    .result-meta {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.9rem;
      color: var(--ink-sub);
      margin-top: 4px;
    }

    /* Bảng thông số mệnh lý */
    .profile-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 24px;
    }

    .profile-item {
      background: var(--bg-soft);
      border: 1px solid var(--border);
      border-radius: 7px;
      padding: 11px 12px;
      text-align: center;
    }

    .profile-label {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--ink-muted);
      margin-bottom: 3px;
    }

    .profile-value {
      font-size: 0.96rem;
      font-weight: 700;
      color: var(--ink-main);
    }

    .profile-note {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.75rem;
      color: var(--ink-sub);
      margin-top: 2px;
    }

    /* Khối Quẻ Kinh Dịch */
    .hexagram-box {
      background: #f8f2e6;
      border: 1px solid var(--border-strong);
      border-left: 4px solid var(--red-seal);
      border-radius: 8px;
      padding: 18px 20px;
      margin-bottom: 24px;
      display: flex;
      gap: 18px;
      align-items: center;
    }

    .hex-symbol {
      font-size: 3.1rem;
      line-height: 1;
      color: var(--red-seal);
      flex-shrink: 0;
    }

    .hex-title {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--ink-main);
      margin-bottom: 4px;
    }

    .hex-rating {
      display: inline-block;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.76rem;
      font-weight: 600;
      color: #6b4e16;
      background: rgba(184, 142, 68, 0.2);
      padding: 2px 8px;
      border-radius: 4px;
      margin-left: 6px;
      vertical-align: middle;
    }

    .hex-poem {
      font-style: italic;
      color: var(--ink-sub);
      font-size: 0.95rem;
      margin: 6px 0 8px;
      line-height: 1.65;
    }

    .hex-meaning {
      font-size: 0.95rem;
      color: var(--ink-main);
    }

    /* Nội dung luận giải */
    .reading-block {
      margin-bottom: 22px;
    }

    .reading-block h3 {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--red-seal);
      margin-bottom: 9px;
      padding-bottom: 5px;
      border-bottom: 1px dashed var(--border-strong);
    }

    .reading-block p {
      font-size: 0.98rem;
      color: var(--ink-main);
      margin-bottom: 10px;
      text-align: justify;
    }

    .reading-block p:last-child {
      margin-bottom: 0;
    }

    .advice-list {
      list-style: none;
      display: grid;
      gap: 9px;
      margin-top: 8px;
    }

    .advice-list li {
      position: relative;
      padding-left: 20px;
      font-size: 0.96rem;
      color: var(--ink-main);
    }

    .advice-list li::before {
      content: "❖";
      position: absolute;
      left: 0;
      top: 0;
      color: var(--gold);
      font-size: 0.85rem;
    }

    /* Khu vực câu chuyện cuối bài */
    .story-box {
      margin-top: 28px;
      padding: 22px 24px;
      background: linear-gradient(180deg, #f8f2e4 0%, #f4ecdb 100%);
      border: 1px solid var(--border-strong);
      border-radius: 9px;
      position: relative;
    }

    .story-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 10px;
    }

    .story-badge {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.76rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      color: var(--red-seal);
    }

    .story-index {
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.76rem;
      color: var(--ink-muted);
    }

    .story-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--ink-main);
      margin-bottom: 10px;
    }

    .story-body {
      font-size: 0.97rem;
      color: var(--ink-main);
      text-align: justify;
      margin-bottom: 12px;
    }

    .story-moral {
      font-style: italic;
      font-size: 0.94rem;
      color: #6b231b;
      padding-top: 10px;
      border-top: 1px solid rgba(184, 142, 68, 0.35);
    }

    footer {
      text-align: center;
      margin-top: 26px;
      font-family: 'Be Vietnam Pro', sans-serif;
      font-size: 0.82rem;
      color: var(--ink-muted);
    }

    @media (max-width: 620px) {
      .classic-card {
        padding: 20px 18px 22px;
      }

      .topic-grid {
        grid-template-columns: 1fr;
      }

      .topic-card {
        flex-direction: row;
        justify-content: flex-start;
        text-align: left;
        gap: 12px;
        padding: 12px 14px;
      }

      .topic-icon {
        margin-bottom: 0;
      }

      .profile-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .hexagram-box {
        flex-direction: column;
        text-align: center;
      }

      .reading-block p,
      .story-body {
        text-align: left;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="seal-badge">TỬ<br />VI</div>
      <h1>Lạc Việt Tử Vi</h1>
      <p>Tinh hoa Tử Vi cổ học, Thần Số Học và Kinh Dịch — Soi sáng vận trình, tu tâm tích phước</p>
      <div class="divider">✦</div>
    </header>

    <main>
      <section class="classic-card" aria-label="Nhập thông tin tra cứu">
        <form id="tuviForm" class="form-grid" novalidate>
          <div class="field-group">
            <label class="field-label" for="fullName">Họ và tên</label>
            <input
              type="text"
              id="fullName"
              class="text-input"
              placeholder="Ví dụ: Nguyễn Minh Quân"
              autocomplete="name"
              required
            />
          </div>

          <div class="field-group">
            <label class="field-label">Ngày tháng năm sinh (Dương lịch)</label>
            <div class="dob-row">
              <input
                type="number"
                id="birthDay"
                class="text-input"
                placeholder="Ngày"
                min="1"
                max="31"
                inputmode="numeric"
                required
              />
              <input
                type="number"
                id="birthMonth"
                class="text-input"
                placeholder="Tháng"
                min="1"
                max="12"
                inputmode="numeric"
                required
              />
              <input
                type="number"
                id="birthYear"
                class="text-input"
                placeholder="Năm sinh"
                min="1920"
                max="2026"
                inputmode="numeric"
                required
              />
            </div>
          </div>

          <div class="field-group">
            <label class="field-label">Chọn phương diện muốn luận giải</label>
            <div class="topic-grid">
              <label class="topic-option">
                <input type="radio" name="topic" value="van_han" checked />
                <div class="topic-card">
                  <span class="topic-icon">☯</span>
                  <div>
                    <div class="topic-title">Vận Hạn</div>
                    <div class="topic-sub">Sao chiếu, lưu niên, phước đức</div>
                  </div>
                </div>
              </label>

              <label class="topic-option">
                <input type="radio" name="topic" value="tinh_duyen" />
                <div class="topic-card">
                  <span class="topic-icon">❀</span>
                  <div>
                    <div class="topic-title">Tình Duyên</div>
                    <div class="topic-sub">Nhân duyên, cảm xúc, gia đạo</div>
                  </div>
                </div>
              </label>

              <label class="topic-option">
                <input type="radio" name="topic" value="cong_viec" />
                <div class="topic-card">
                  <span class="topic-icon">❖</span>
                  <div>
                    <div class="topic-title">Công Việc</div>
                    <div class="topic-sub">Sự nghiệp, tài lộc, quý nhân</div>
                  </div>
                </div>
              </label>
            </div>
          </div>

          <div id="errorMsg" class="error-msg" role="alert"></div>

          <button type="submit" class="submit-btn">Gieo Quẻ Luận Giải</button>
        </form>
      </section>

      <div id="loadingBox" class="loading-box">
        <div class="loading-spinner"></div>
        <p>Đang an sao bản mệnh, lập quẻ lưu niên...</p>
      </div>

      <section id="resultSection" class="classic-card" aria-live="polite"></section>
    </main>

    <footer>
      Đức năng thắng số — Mệnh lý dùng để thấu hiểu bản thân và vun bồi điều thiện lành.
    </footer>
  </div>

  <script>
    /* =========================================================================
       1. DỮ LIỆU TỬ VI CỔ HỌC (CAN CHI, 60 HOA GIÁP NẠP ÂM, CỬU DIỆU, TAM TAI)
       ========================================================================= */
    const THIEN_CAN = ["Canh", "Tân", "Nhâm", "Quý", "Giáp", "Ất", "Bính", "Đinh", "Mậu", "Kỷ"];
    const DIA_CHI = ["Thân", "Dậu", "Tuất", "Hợi", "Tý", "Sửu", "Dần", "Mão", "Thìn", "Tỵ", "Ngọ", "Mùi"];

    // 30 cặp Nạp Âm chuẩn Lục Thập Hoa Giáp (tính từ Giáp Tý - Ất Sửu)
    const NAP_AM_30 = [
      { name: "Hải Trung Kim", hanh: "Kim", trait: "nội lực sâu kín, điềm đạm, càng trải nghiệm càng sáng giá" },
      { name: "Lư Trung Hỏa", hanh: "Hỏa", trait: "nhiệt huyết bền bỉ, ý chí tôi luyện qua thử thách" },
      { name: "Đại Lâm Mộc", hanh: "Mộc", trait: "tấm lòng rộng mở, có tố chất che chở và dẫn dắt người khác" },
      { name: "Lộ Bàng Thổ", hanh: "Thổ", trait: "vững vàng, thực tế, biết tích lũy từng bước chắc chắn" },
      { name: "Kiếm Phong Kim", hanh: "Kim", trait: "quyết đoán, sắc bén, giàu bản lĩnh khi gặp chuyện lớn" },
      { name: "Sơn Đầu Hỏa", hanh: "Hỏa", trait: "sáng tạo, giàu cảm hứng, khí chất rực rỡ và thẳng thắn" },
      { name: "Giản Hạ Thủy", hanh: "Thủy", trait: "tinh tế, linh hoạt, suy nghĩ thấu đáo và sâu sắc" },
      { name: "Thành Đầu Thổ", hanh: "Thổ", trait: "trung tín, trọng chữ nghĩa, là chỗ dựa đáng tin cậy" },
      { name: "Bạch Lạp Kim", hanh: "Kim", trait: "tâm hồn trong sáng, nhạy bén, càng rèn giũa càng thành khí" },
      { name: "Dương Liễu Mộc", hanh: "Mộc", trait: "mềm dẻo nhưng dẻo dai, khéo ứng xử và dễ tạo thiện cảm" },
      { name: "Tuyền Trung Thủy", hanh: "Thủy", trait: "thông tuệ, chân thành, có nguồn năng lượng nuôi dưỡng bền lâu" },
      { name: "Ốc Thượng Thổ", hanh: "Thổ", trait: "ngăn nắp, trọng nguyên tắc, biết giữ gìn thành quả" },
      { name: "Tích Lịch Hỏa", hanh: "Hỏa", trait: "nhanh nhạy, bứt phá mạnh mẽ, dám nghĩ dám làm" },
      { name: "Tùng Bách Mộc", hanh: "Mộc", trait: "kiên cường trước nghịch cảnh, giữ vững khí tiết và lập trường" },
      { name: "Trường Lưu Thủy", hanh: "Thủy", trait: "tầm nhìn xa rộng, ham học hỏi, hợp với sự phát triển lâu dài" },
      { name: "Sa Trung Kim", hanh: "Kim", trait: "ẩn chứa tài năng quý, cần sự kiên trì sàng lọc để tỏa sáng" },
      { name: "Sơn Hạ Hỏa", hanh: "Hỏa", trait: "ấm áp, hào sảng, sẵn lòng giúp đỡ người xung quanh" },
      { name: "Bình Địa Mộc", hanh: "Mộc", trait: "hòa nhã, dễ gần, nuôi dưỡng thành công từ sự bền bỉ" },
      { name: "Bích Thượng Thổ", hanh: "Thổ", trait: "cẩn trọng, giàu trách nhiệm, biết bảo vệ gia đạo và sự nghiệp" },
      { name: "Kim Bạch Kim", hanh: "Kim", trait: "tư duy rành mạch, trọng uy tín, hướng đến chuẩn mực cao" },
      { name: "Phú Đăng Hỏa", hanh: "Hỏa", trait: "trí tuệ soi đường, mang lại sự ấm áp và niềm vui cho mọi người" },
      { name: "Thiên Hà Thủy", hanh: "Thủy", trait: "giàu lòng trắc ẩn, trực giác nhạy bén và tư duy khoáng đạt" },
      { name: "Đại Trạch Thổ", hanh: "Thổ", trait: "bao dung, điềm tĩnh, khả năng thích nghi với nhiều hoàn cảnh" },
      { name: "Thoa Xuyến Kim", hanh: "Kim", trait: "khéo léo, có gu thẩm mỹ, biết trân trọng giá trị tinh tế" },
      { name: "Tang Đố Mộc", hanh: "Mộc", trait: "chịu khó, giàu sức sống, càng đi qua biến động càng trưởng thành" },
      { name: "Đại Khê Thủy", hanh: "Thủy", trait: "khí phách phóng khoáng, dám vượt khuôn khổ để vươn xa" },
      { name: "Sa Trung Thổ", hanh: "Thổ", trait: "cởi mở, chịu thương chịu khó, biết gắn kết lòng người" },
      { name: "Thiên Thượng Hỏa", hanh: "Hỏa", trait: "quang minh chính đại, giàu hoài bão và lòng tự trọng" },
      { name: "Thạch Lựu Mộc", hanh: "Mộc", trait: "bản lĩnh bền bỉ, mạnh mẽ vươn lên ngay cả ở nơi đất khô cằn" },
      { name: "Đại Hải Thủy", hanh: "Thủy", trait: "tâm lượng lớn lao, mưu lược sâu xa, không ngại sóng gió" }
    ];

    const NGU_HANH_SINH = { Mộc: "Hỏa", Hỏa: "Thổ", Thổ: "Kim", Kim: "Thủy", Thủy: "Mộc" };
    const NGU_HANH_KHAC = { Mộc: "Thổ", Thổ: "Thủy", Thủy: "Hỏa", Hỏa: "Kim", Kim: "Mộc" };

    // Bảng Cửu Diệu (chỉ số = tuoiMu % 9; 0 ứng với 9)
    const CUU_DIEU_NAM = {
      1: { name: "La Hầu", type: "Lưu tâm", note: "tránh tranh cãi thị phi, cẩn trọng giấy tờ và sức khỏe" },
      2: { name: "Thổ Tú", type: "Trung bình", note: "đầu năm hơi chậm nhưng giữ tâm tĩnh sẽ gặp quý nhân" },
      3: { name: "Thủy Diệu", type: "Cát tinh", note: "có lộc về tài chính và đi lại, lưu ý giữ lời ăn tiếng nói" },
      4: { name: "Thái Bạch", type: "Lưu tâm", note: "cẩn trọng chi tiêu và đầu tư mạo hiểm, lấy chữ tín làm gốc" },
      5: { name: "Thái Dương", type: "Đại cát", note: "vận khí hanh thông, công danh tài lộc có cơ hội tỏa sáng" },
      6: { name: "Vân Hớn", type: "Trung bình", note: "bình ổn là chính, tránh nóng nảy kẻo mất hòa khí" },
      7: { name: "Kế Đô", type: "Lưu tâm", note: "dễ có nỗi lo trong lòng, nên làm thiện và sẻ chia để hóa giải" },
      8: { name: "Thái Âm", type: "Đại cát", note: "thuận lợi về tình cảm, đất cát và sự nâng đỡ từ người thân" },
      0: { name: "Mộc Đức", type: "Cát tinh", note: "hòa hợp, hỷ sự gõ cửa, đường tiến thân êm ả và vững chắc" }
    };

    const CUU_DIEU_NU = {
      1: { name: "Kế Đô", type: "Lưu tâm", note: "nên giữ tâm an, tránh cả tin và chú ý nghỉ ngơi điều độ" },
      2: { name: "Vân Hớn", type: "Trung bình", note: "mọi việc ở mức vừa phải, giữ hòa khí trong nhà là cát lành" },
      3: { name: "Mộc Đức", type: "Cát tinh", note: "gặp nhiều may mắn, gia đạo êm ấm và có tin vui bất ngờ" },
      4: { name: "Thái Âm", type: "Đại cát", note: "duyên lành và tài vận khởi sắc, mưu sự dễ thành" },
      5: { name: "Thổ Tú", type: "Trung bình", note: "cần kiên trì bền sức, chậm mà chắc sẽ thu quả ngọt" },
      6: { name: "La Hầu", type: "Lưu tâm", note: "tránh lo âu thái quá, giữ gìn sức khỏe và chọn bạn mà chơi" },
      7: { name: "Thái Dương", type: "Cát tinh", note: "năng lượng dồi dào, thuận lợi cho học hỏi và mở rộng cơ hội" },
      8: { name: "Thái Bạch", type: "Lưu tâm", note: "quản lý tài chính chặt chẽ, không nên cho vay mượn vội vàng" },
      0: { name: "Thủy Diệu", type: "Cát tinh", note: "có duyên với tài lộc và người tốt, tránh đi xa khi thời tiết xấu" }
    };

    /* =========================================================================
       2. DỮ LIỆU THẦN SỐ HỌC & CUNG HOÀNG ĐẠO
       ========================================================================= */
    const SO_CHU_DAO_DATA = {
      1: {
        title: "Người Tiên Phong Độc Lập",
        van_han: "Bạn mang nguồn khí tự chủ mạnh mẽ, càng tự mình đứng dậy sau thử thách thì vận mệnh càng mở rộng. Cần tránh sự cố chấp hay ôm đồm một mình.",
        tinh_duyen: "Trong tình cảm bạn chân thành và có xu hướng bảo vệ người thương. Khi học cách lắng nghe và nhường nhịn cái tôi, duyên phận sẽ cực kỳ bền vững.",
        cong_viec: "Sở hữu tố chất khởi xướng và làm chủ công việc. Bạn dễ ghi dấu ấn khi được trao quyền tự quyết, đổi mới hoặc dẫn dắt đội nhóm."
      },
      2: {
        title: "Người Hòa Giải Giàu Trực Giác",
        van_han: "Phước khí của bạn đến từ sự hiền hòa và lòng thấu cảm. Bạn thường được người xung quanh quý mến, dễ gặp quý nhân giúp đỡ lúc cần.",
        tinh_duyen: "Tình duyên sâu sắc, coi trọng sự đồng điệu tâm hồn hơn vật chất. Hãy học cách chia sẻ mong muốn của mình rõ ràng thay vì âm thầm chịu đựng.",
        cong_viec: "Mạnh về kết nối, ngoại giao, chăm sóc khách hàng và làm việc nhóm. Hợp tác cùng cộng sự đáng tin cậy sẽ giúp bạn tiến rất xa."
      },
      3: {
        title: "Người Lan Tỏa Cảm Hứng",
        van_han: "Vận khí sáng nhất khi bạn giữ được tinh thần lạc quan và biết dùng lời nói gieo điều tích cực. Cần rèn tính tập trung để tránh phân tán năng lượng.",
        tinh_duyen: "Duyên dáng, ấm áp và dễ mang lại tiếng cười cho người bên cạnh. Mối quan hệ sẽ thêm mặn nồng khi có cả sự lãng mạn lẫn cam kết rõ ràng.",
        cong_viec: "Nổi trội trong lĩnh vực sáng tạo, truyền thông, giảng dạy, kinh doanh và giao tiếp. Ý tưởng dồi dào nếu đi kèm kỷ luật sẽ tạo ra tài lộc lớn."
      },
      4: {
        title: "Người Kiến Tạo Vững Chắc",
        van_han: "Số mệnh đi lên bằng nền móng thực chất, không dựa vào may rủi nhất thời. Càng kiên định và sống ngay thẳng, hậu vận càng vững vàng an khang.",
        tinh_duyen: "Yêu thương theo cách âm thầm, chung thủy và trách nhiệm. Đôi khi hơi khô khan, chỉ cần thêm chút cử chỉ quan tâm nhỏ sẽ khiến người thương rất ấm lòng.",
        cong_viec: "Giỏi tổ chức, quản trị, kỹ thuật, tài chính và xây dựng hệ thống bền vững. Chữ tín chính là tài sản lớn nhất đưa bạn lên vị thế cao."
      },
      5: {
        title: "Người Khám Phá Linh Hoạt",
        van_han: "Cuộc đời nhiều chuyển biến thú vị và cơ hội đến từ sự thay đổi. Biết giữ giới hạn lành mạnh và sự kiên trì sẽ giúp bạn biến biến động thành vận hội.",
        tinh_duyen: "Thu hút bởi sự phóng khoáng và nguồn năng lượng tươi mới. Tình yêu bền lâu nhất khi hai người vừa là bạn đồng hành vừa tôn trọng không gian riêng.",
        cong_viec: "Thích nghi cực nhanh với môi trường mới, hợp thương mại, du lịch, công nghệ, marketing hoặc nghề tự do cần sự xoay chuyển linh hoạt."
      },
      6: {
        title: "Người Giữ Lửa Yêu Thương",
        van_han: "Bạn mang phước đức gắn liền với gia đình và cộng đồng. Khi biết cân bằng giữa việc lo cho người khác và chăm sóc chính mình, vận trình sẽ rất êm ấm.",
        tinh_duyen: "Trái tim ấm áp, khao khát mái ấm trọn vẹn và hết lòng vì người thương. Cần tránh sự bao bọc quá mức để mối quan hệ luôn nhẹ nhàng tự nhiên.",
        cong_viec: "Tỏa sáng ở các ngành dịch vụ, giáo dục, y tế, thiết kế, nhân sự hoặc kinh doanh gắn với giá trị gia đình và cái đẹp."
      },
      7: {
        title: "Người Chiêm Nghiệm Trí Tuệ",
        van_han: "Sở hữu chiều sâu nội tâm và trực giác sắc bén. Những khoảng lặng học hỏi và rèn tâm chính là bước đệm giúp bạn hóa giải chướng ngại và thăng hoa.",
        tinh_duyen: "Không dễ mở lòng, nhưng một khi đã chọn thì rất sâu nặng và nghiêm túc. Hãy chia sẻ suy nghĩ nhiều hơn để đối phương hiểu tấm lòng chân thật của bạn.",
        cong_viec: "Rất hợp nghiên cứu, chuyên môn sâu, phân tích, cố vấn, công nghệ hoặc giảng huấn. Càng tinh thông một nghề, uy tín và thu nhập càng cao."
      },
      8: {
        title: "Người Bản Lĩnh & Thành Tựu",
        van_han: "Mang khí chất mạnh mẽ về tài chính và điều hành. Luật nhân quả vận hành rất rõ với bạn: càng làm ăn minh bạch và biết chia sẻ phước báu, tài lộc càng bền.",
        tinh_duyen: "Trọng sự bình đẳng, rõ ràng và đáng tin cậy. Khi bước về nhà, hãy tạm gác áp lực công việc để sự mềm mại nuôi dưỡng lửa ấm gia đạo.",
        cong_viec: "Có năng lực quản lý, đầu tư, kinh doanh và gánh vác trọng trách lớn. Biết kết hợp tầm nhìn xa với sự nhân hậu sẽ tạo nên sự nghiệp rực rỡ."
      },
      9: {
        title: "Người Nhân Hậu & Lý Tưởng",
        van_han: "Mang số mệnh phụng sự và rộng lượng. Càng biết buông bỏ chuyện cũ và gieo nhân lành cho đời, bạn càng đón nhận nhiều sự trợ duyên kỳ diệu.",
        tinh_duyen: "Yêu thương chân thành, vị tha và giàu lý tưởng. Hãy chọn người biết trân trọng sự tử tế của bạn thay vì chỉ cho đi một chiều.",
        cong_viec: "Phù hợp những công việc tạo giá trị xã hội, nghệ thuật, giáo dục, chữa lành, luật pháp hoặc quản lý hướng về cộng đồng."
      },
      11: {
        title: "Bậc Thầy Trực Giác (Số 11)",
        van_han: "Năng lượng tinh thần mạnh mẽ, nhạy cảm với biến chuyển xung quanh. Giữ tâm bình tĩnh và sống thực tế sẽ giúp bạn khai mở trực giác sáng suốt hiếm có.",
        tinh_duyen: "Cần một mối liên kết tâm hồn sâu sắc và tinh tế. Khi không đặt kỳ vọng hoàn hảo quá mức, tình yêu của bạn sẽ trở nên vô cùng thiêng liêng và ấm áp.",
        cong_viec: "Có sức ảnh hưởng tự nhiên trong vai trò dẫn dắt tinh thần, cố vấn, sáng tạo nghệ thuật, giáo dục hoặc truyền cảm hứng cho tập thể."
      },
      22: {
        title: "Kiến Trúc Sư Tầm Cỡ (Số 22)",
        van_han: "Kết hợp giữa tầm nhìn lớn lao và năng lực thực thi bền bỉ. Đừng vội nản lòng nếu giai đoạn đầu nhiều thử thách, vì nền móng lớn luôn cần thời gian xây đắp.",
        tinh_duyen: "Đề cao sự đồng hành dài lâu và cùng nhau xây dựng tương lai. Dành thời gian cho những niềm vui giản dị sẽ giúp tình cảm luôn tràn đầy sức sống.",
        cong_viec: "Có tiềm năng xây dựng những dự án, doanh nghiệp hoặc công trình có giá trị lâu dài cho nhiều người khi đi từng bước chắc chắn."
      },
      33: {
        title: "Người Nuôi Dưỡng Từ Bi (Số 33)",
        van_han: "Mang phước lành đặc biệt từ lòng nhân ái và sự lan tỏa điều tốt đẹp. Sự bình an nội tại chính là tấm lá chắn vững vàng nhất trước mọi biến động.",
        tinh_duyen: "Tình cảm sâu rộng, dịu dàng và giàu tính chữa lành. Cần giữ sự cân bằng để bản thân cũng được yêu thương và nâng niu xứng đáng.",
        cong_viec: "Thuận lợi lớn khi làm việc bằng cái tâm phụng sự trong giáo dục, y đức, nghệ thuật nhân văn hoặc lãnh đạo đầy thấu cảm."
      }
    };

    const NAM_CA_NHAN_DATA = {
      1: {
        theme: "Khởi đầu chu kỳ mới",
        van_han: "Đây là năm gieo hạt cho chặng đường 9 năm tiếp theo. Năng lượng đổi mới dồi dào, rất thích hợp để bỏ thói quen cũ và bước sang trang mới.",
        tinh_duyen: "Người độc thân dễ gặp nhân duyên mới bất ngờ; người có đôi nên cùng nhau tạo một mục tiêu hoặc trải nghiệm mới để làm tươi lại cảm xúc.",
        cong_viec: "Thời điểm thuận lợi để khởi động dự án mới, học kỹ năng mới hoặc chủ động đề xuất hướng đi riêng."
      },
      2: {
        theme: "Kết nối, kiên nhẫn & hài hòa",
        van_han: "Năm của sự lắng dịu và vun đắp. Không nên nóng vội đốt cháy giai đoạn; đi chậm, quan sát kỹ và giữ hòa khí sẽ mang lại kết quả tốt nhất.",
        tinh_duyen: "Rất đẹp cho việc bồi đắp tình cảm, hóa giải hiểu lầm và lắng nghe đối phương sâu sắc hơn.",
        cong_viec: "Hợp tác và làm việc nhóm đem lại lợi thế lớn hơn đơn độc. Hãy chăm chút các mối quan hệ đối tác và đồng nghiệp."
      },
      3: {
        theme: "Mở rộng giao tiếp & sáng tạo",
        van_han: "Vận khí tươi sáng, nhiều cơ hội giao lưu và niềm vui tinh thần. Chú ý quản lý chi tiêu hợp lý và tránh ôm quá nhiều việc cùng lúc.",
        tinh_duyen: "Sức hút cá nhân tăng cao, dễ có những cuộc gặp gỡ thú vị. Lời nói ngọt ngào chân thành là chìa khóa giữ lửa yêu thương.",
        cong_viec: "Thuận lợi để mở rộng thương hiệu cá nhân, phát huy ý tưởng mới, tiếp thị và kết nối khách hàng."
      },
      4: {
        theme: "Củng cố nền tảng & kỷ luật",
        van_han: "Năm đòi hỏi sự chăm chỉ, ngăn nắp và kiên định. Có thể cảm thấy áp lực hơn thường lệ, nhưng công sức bỏ ra năm nay sẽ thành gốc rễ bền lâu.",
        tinh_duyen: "Tình cảm đi vào chiều sâu thực tế, hướng tới sự cam kết, ổn định gia đạo và san sẻ trách nhiệm.",
        cong_viec: "Tập trung hoàn thiện quy trình, tích lũy chuyên môn và giữ kỷ luật tài chính thay vì mạo hiểm đầu tư ngắn hạn."
      },
      5: {
        theme: "Chuyển dịch, đổi mới & cơ hội",
        van_han: "Nhiều chuyển biến linh hoạt về môi trường, đi lại hoặc tư duy. Hãy mở lòng đón nhận cái mới nhưng vẫn giữ nguyên tắc an toàn cho bản thân.",
        tinh_duyen: "Cảm xúc nhiều sắc màu và sôi nổi. Người có đôi nên làm mới không khí hẹn hò để tránh sự nhàm chán; tránh quyết định tình cảm bốc đồng.",
        cong_viec: "Cơ hội bứt phá đến từ việc thay đổi cách làm, mở rộng thị trường hoặc thử sức ở vai trò linh hoạt hơn."
      },
      6: {
        theme: "Gia đạo, trách nhiệm & yêu thương",
        van_han: "Trọng tâm hướng về gia đình, người thân và sự bình an trong mái ấm. Năm thuận cho chuyện sửa sang nhà cửa, cưới hỏi hoặc chăm lo sức khỏe.",
        tinh_duyen: "Một trong những năm vượng nhất về tình duyên và hôn nhân. Duyên lành dễ đơm hoa kết trái nếu bạn mở lòng chân thành.",
        cong_viec: "Thành công gắn liền với chữ tín, sự tận tâm phục vụ và giữ gìn uy tín với cộng sự cũng như khách hàng."
      },
      7: {
        theme: "Chiêm nghiệm, học hỏi & trưởng thành",
        van_han: "Năm hướng nội để nâng cao trí tuệ và thanh lọc những điều không còn phù hợp. Đừng quá lo lắng nếu mọi thứ diễn ra chậm rãi — đó là lúc nội lực tích tụ.",
        tinh_duyen: "Cần sự thấu hiểu và tôn trọng khoảng riêng của nhau. Thời điểm tốt để nhìn rõ điều trái tim mình thực sự mong cầu.",
        cong_viec: "Tuyệt vời để đào sâu chuyên môn, học nâng cao, nghiên cứu chiến lược và rà soát lại các kế hoạch tài chính."
      },
      8: {
        theme: "Thu hoạch, tài lộc & khẳng định vị thế",
        van_han: "Năm gặt hái thành quả từ những nỗ lực nhiều năm trước. Tài chính và địa vị có bước tiến rõ rệt nếu bạn hành xử công tâm và minh bạch.",
        tinh_duyen: "Cần cân bằng giữa tham vọng sự nghiệp và thời gian dành cho người thân để niềm vui thành công được trọn vẹn.",
        cong_viec: "Vận sự nghiệp khởi sắc mạnh mẽ, thuận lợi cho thăng tiến, ký kết, mở rộng kinh doanh và gia tăng nguồn thu."
      },
      9: {
        theme: "Khép lại chu kỳ & gieo phước thiện",
        van_han: "Năm hoàn tất những việc dang dở và buông bỏ gánh nặng cũ để chuẩn bị cho chu kỳ mới. Làm việc thiện, giúp người năm nay tích phước cực dày.",
        tinh_duyen: "Những mối duyên chân thành sẽ thêm chín muồi, còn những điều cũ kỹ không phù hợp sẽ nhẹ nhàng khép lại để nhường chỗ cho bình an.",
        cong_viec: "Nên tổng kết dự án cũ, hoàn thiện những mục tiêu còn tồn đọng và chia sẻ kinh nghiệm thay vì mở quá nhiều đầu việc mới."
      }
    };

    /* =========================================================================
       3. DỮ LIỆU 16 QUẺ KINH DỊCH ỨNG NGHIỆM
       ========================================================================= */
    const QUE_KINH_DICH = [
      {
        symbol: "䷊",
        name: "Địa Thiên Thái",
        rating: "Đại Cát",
        poem: "Trời đất giao hòa vạn vật sinh,\nGió êm mây lặng sáng bình minh.\nLòng ngay giữ trọn đường nhân nghĩa,\nPhúc lộc tự nhiên đến cửa mình.",
        van_han: "Khí vận giao thông thuận hòa, chuyện cũ dần tháo gỡ, đón nhận nhiều tín hiệu an lành.",
        tinh_duyen: "Âm dương hòa hợp, hai lòng dễ cảm thông, tình duyên êm đềm và có bước tiến đáng mừng.",
        cong_viec: "Mưu sự hanh thông, trên dưới đồng lòng, dễ gặp thời cơ tốt để mở rộng thành quả."
      },
      {
        symbol: "䷍",
        name: "Hỏa Thiên Đại Hữu",
        rating: "Đại Cát",
        poem: "Mặt trời chính ngọ rọi muôn phương,\nĐức sáng tài cao rộng mở đường.\nChớ cậy giàu sang mà kiêu ngạo,\nKhiêm cung giữ phúc mãi bền trường.",
        van_han: "Vận sáng như mặt trời lên cao, dễ gặp may mắn và sự hỗ trợ đáng quý, càng khiêm nhường càng giữ được lộc.",
        tinh_duyen: "Tình cảm rạng rỡ, ấm áp và được gia đình hay bạn bè xung quanh ủng hộ.",
        cong_viec: "Tài lộc vượng phát, năng lực được ghi nhận rõ rệt, thuận cho ký kết và gia tăng thu nhập."
      },
      {
        symbol: "䷎",
        name: "Địa Sơn Khiêm",
        rating: "Cát Lành",
        poem: "Núi cao ẩn dưới đất bằng phẳng,\nNgười trí càng hay lại càng trầm.\nHạ mình một bước đường thêm rộng,\nMọi sự bình an vẹn tấm tâm.",
        van_han: "Nhờ biết khiêm cung mà tránh được thị phi, biến chuyện lớn thành nhỏ, càng đi về cuối càng hanh thông.",
        tinh_duyen: "Sự dịu dàng, nhún nhường và tôn trọng lẫn nhau là chất keo giữ tình yêu bền chặt dài lâu.",
        cong_viec: "Không phô trương mà tập trung làm thật, hiệu quả thật sẽ giúp bạn chiếm trọn lòng tin của cấp trên và khách hàng."
      },
      {
        symbol: "䷞",
        name: "Trạch Sơn Hàm",
        rating: "Cát Lành",
        poem: "Đầm trên núi dưới cảm thông nhau,\nChẳng hẹn mà nên nghĩa trước sau.\nChân thành một tấm lòng son sắt,\nDuyên đẹp tự nhiên khắc đậm sâu.",
        van_han: "Dễ gặp được những mối lương duyên tốt đẹp trong giao tiếp, tinh thần nhẹ nhõm và dễ hòa nhập.",
        tinh_duyen: "Quẻ thượng cát cho nhân duyên, báo hiệu sự rung động chân thành và gắn bó bền lâu.",
        cong_viec: "Hợp tác đôi bên cùng có lợi, khéo lắng nghe nhu cầu người khác sẽ giúp công việc suôn sẻ ngoài mong đợi."
      },
      {
        symbol: "䷤",
        name: "Phong Hỏa Gia Nhân",
        rating: "Cát Lành",
        poem: "Lửa ấm trong nhà gió nhẹ đưa,\nTrong êm ngoài thuận chẳng dư thừa.\nGiữ tròn đạo nghĩa cùng câu hứa,\nPhúc ấm truyền lâu tự thuở xưa.",
        van_han: "Gốc rễ bình an nằm ngay nơi gia đạo. Chăm chút người thân và giữ nền nếp sinh hoạt sẽ tăng mạnh vận may.",
        tinh_duyen: "Gia đình hòa thuận, tình cảm ấm áp và hướng về giá trị bền vững lâu dài.",
        cong_viec: "Xây dựng đội ngũ gắn bó như người một nhà và giữ vững nội bộ sẽ tạo nền tảng phát triển ổn định."
      },
      {
        symbol: "䷩",
        name: "Phong Lôi Ích",
        rating: "Đại Cát",
        poem: "Gió thổi sấm vang tiếp sức thêm,\nLàm điều có ích phúc thêm êm.\nThấy hay lập tức chuyên tâm học,\nChớ ngại đường xa bước vững bền.",
        van_han: "Có thêm nguồn trợ lực mới, càng chăm làm việc thiện ích cho người khác thì phước phần quay lại càng lớn.",
        tinh_duyen: "Hai người cùng giúp nhau tiến bộ, mang lại cảm giác an tâm và tích cực cho cuộc sống của nhau.",
        cong_viec: "Thời cơ thuận lợi để đầu tư vào kiến thức, mở rộng quy mô vừa sức và đón nhận thêm nguồn thu."
      },
      {
        symbol: "䷭",
        name: "Địa Phong Thăng",
        rating: "Cát Lành",
        poem: "Cây xanh từ đất vươn lên mãi,\nTừng nấc thang cao vững bước dài.\nBền chí chuyên cần không đốt cháy,\nRồi ngày hoa nở rợp tương lai.",
        van_han: "Vận trình đi lên từng bước vững chắc, càng kiên trì theo đuổi mục tiêu lành mạnh càng thấy rõ sự tiến bộ.",
        tinh_duyen: "Tình cảm phát triển tự nhiên từ sự thấu hiểu, không ồn ào nhưng ngày càng sâu sắc.",
        cong_viec: "Báo hiệu sự thăng tiến, nâng cao tay nghề và mở rộng uy tín theo hướng bền vững."
      },
      {
        symbol: "䷢",
        name: "Hỏa Địa Tấn",
        rating: "Cát Lành",
        poem: "Ánh dương ló rạng khỏi chân mây,\nTừng bước tiến lên vận đổi thay.\nGiữ lòng sáng tỏ làm điều chính,\nQuý nhân tương trợ chẳng đâu tày.",
        van_han: "Sau giai đoạn chờ đợi là lúc ánh sáng mở đường, tinh thần phấn chấn và gặp người dẫn lối tốt.",
        tinh_duyen: "Mối quan hệ có cơ hội bước sang nấc thang rõ ràng hơn khi cả hai thẳng thắn bày tỏ lòng mình.",
        cong_viec: "Công sức bỏ ra bắt đầu được nhìn thấy, rất thuận để thể hiện năng lực và nhận nhiệm vụ mới."
      },
      {
        symbol: "䷾",
        name: "Thủy Hỏa Ký Tế",
        rating: "Trung Cát",
        poem: "Nước lửa điều hòa việc đã nên,\nChớ vì thuận lợi hóa lơ đền.\nLo xa giữ vững từ khi thịnh,\nPhúc trạch dài lâu mãi vẹn nguyên.",
        van_han: "Nhiều việc đạt được trạng thái ổn định đáng quý. Điều quan trọng nhất là giữ sự cẩn trọng để duy trì thành quả.",
        tinh_duyen: "Tình cảm đã có nền tảng tốt; hãy tiếp tục chăm chút những điều nhỏ bé để ngọn lửa yêu thương không nguội lạnh.",
        cong_viec: "Dự án dễ hoàn tất đúng kỳ vọng, nhưng cần rà soát kỹ chi tiết cuối cùng và phòng ngừa rủi ro phát sinh."
      },
      {
        symbol: "䷴",
        name: "Phong Sơn Tiệm",
        rating: "Cát Lành",
        poem: "Cây thông trên núi lớn dần lên,\nChậm rãi mà sâu rễ vững bền.\nViệc tốt không cần vội vã quá,\nĐúng mùa hoa trái khắc đong đầy.",
        van_han: "Tiến chậm mà chắc là thượng sách. Mọi việc diễn tiến theo đúng trình tự sẽ tránh được sai sót đáng tiếc.",
        tinh_duyen: "Nhân duyên đẹp cần thời gian vun đắp tự nhiên, sự kiên nhẫn sẽ mang lại kết quả viên mãn.",
        cong_viec: "Xây dựng sự nghiệp từng bước bài bản, tránh nóng vội chạy theo lợi ích ngắn hạn."
      },
      {
        symbol: "䷌",
        name: "Thiên Hỏa Đồng Nhân",
        rating: "Cát Lành",
        poem: "Cùng chung chí hướng tấm lòng ngay,\nKết bạn bốn phương nghĩa đắp đầy.\nBỏ bớt tư tâm vì việc lớn,\nGian nan mấy chốc hóa thành may.",
        van_han: "Gặp gỡ được bạn hiền, cộng đồng tích cực giúp tinh thần vui vẻ và mở ra nhiều cơ hội bất ngờ.",
        tinh_duyen: "Duyên phận dễ nảy nở từ sự đồng điệu về quan điểm sống, sở thích hoặc qua giới thiệu của người thân tin cậy.",
        cong_viec: "Thành công lớn đến từ sức mạnh tập thể, hợp tác công bằng và chia sẻ lợi ích hài hòa."
      },
      {
        symbol: "䷟",
        name: "Lôi Phong Hằng",
        rating: "Trung Cát",
        poem: "Trời đất tuần hoàn giữ đạo thường,\nNgười bền ý chí ắt nên gương.\nKhông đổi lòng son khi gió nổi,\nLâu ngày tích đức hóa cát tường.",
        van_han: "Sự ổn định và đều đặn mang lại bình an. Duy trì thói quen sống lành mạnh sẽ giúp vận khí bền vững.",
        tinh_duyen: "Đề cao lòng chung thủy và sự bền bỉ đi cùng nhau qua cả ngày nắng lẫn ngày mưa.",
        cong_viec: "Kiên trì theo đuổi lĩnh vực sở trường sẽ mang lại thành quả vững chắc hơn là đứng núi này trông núi nọ."
      },
      {
        symbol: "䷓",
        name: "Phong Địa Quan",
        rating: "Trung Bình",
        poem: "Gió lướt mặt đất ngắm muôn nơi,\nTĩnh tâm quan sát hiểu lòng người.\nChớ vội hành động khi chưa rõ,\nThấu suốt căn nguyên việc mới xuôi.",
        van_han: "Thời điểm thích hợp để quan sát, học hỏi và nhìn lại chính mình trước khi đưa ra quyết định quan trọng.",
        tinh_duyen: "Nên lắng nghe và quan sát bằng sự bao dung thay vì suy đoán vội vàng khiến lòng bất an.",
        cong_viec: "Khảo sát thị trường, đánh giá kỹ thông tin và học hỏi từ người đi trước sẽ giúp bạn tránh được đường vòng."
      },
      {
        symbol: "䷨",
        name: "Sơn Trạch Tổn",
        rating: "Thử Thách Nhẹ",
        poem: "Bớt cái rườm rà giữ gốc bền,\nChịu thiệt một chút nghĩa thêm lên.\nLòng thành chẳng cần mâm cao cỗ,\nCất bỏ âu lo vận chuyển hên.",
        van_han: "Biết buông bỏ điều không cần thiết, tiết giản mong cầu và giữ tâm chân thành sẽ chuyển hao tổn thành phúc lợi.",
        tinh_duyen: "Bớt đi sự hơn thua đúng sai trong lời nói sẽ đổi lại được sự bình yên quý giá cho hai người.",
        cong_viec: "Nên cắt giảm chi phí không hiệu quả, tập trung nguồn lực vào việc cốt lõi nhất để bảo toàn tài chính."
      },
      {
        symbol: "䷜",
        name: "Khảm Vi Thủy",
        rating: "Thử Thách",
        poem: "Nước chảy qua ghềnh vẫn giữ dòng,\nNgười hiền gặp khó chẳng nao lòng.\nChữ tín làm thuyền vượt sóng dữ,\nQua cơn mưa lạnh thấy trời trong.",
        van_han: "Có thể gặp vài trở ngại nhỏ để rèn bản lĩnh. Giữ lòng ngay thẳng, không hoang mang thì mọi khó khăn đều sẽ qua.",
        tinh_duyen: "Đừng để nỗi lo hay sự im lặng tạo khoảng cách; cùng nhau đối diện thẳng thắn sẽ giúp tình cảm thêm vững.",
        cong_viec: "Cần thận trọng trong hợp đồng, dòng tiền và chuẩn bị phương án dự phòng để luôn giữ thế chủ động."
      },
      {
        symbol: "䷿",
        name: "Hỏa Thủy Vị Tế",
        rating: "Chuyển Vận",
        poem: "Đò gần cập bến chớ lơ là,\nCẩn trọng từng bước mới bình an.\nSắp qua khúc ngoặt sang trang mới,\nBền chí chuyên tâm ắt vẻ vang.",
        van_han: "Mọi việc đang ở giai đoạn chuyển giao quan trọng. Kiên nhẫn thêm một chút và giữ cẩn mật ở phút chót sẽ gặt hái trọn vẹn.",
        tinh_duyen: "Tình cảm còn cần thêm sự vun đắp để chín muồi, đừng vội nản lòng khi chưa thấy kết quả ngay lập tức.",
        cong_viec: "Thành quả đã ở rất gần, cần tập trung hoàn thiện dứt điểm từng khâu nhỏ để tránh sai sót đáng tiếc."
      }
    ];

    /* =========================================================================
       4. KHO 45 CÂU CHUYỆN NHÂN QUẢ (15 VẬN HẠN / 15 TÌNH DUYÊN / 15 CÔNG VIỆC)
       ========================================================================= */
    const STORY_LIBRARY = {
      van_han: [
        {
          id: "vh1",
          title: "Chiếc đèn lồng bên bến đò mưa",
          body: "Ông Tư làm nghề chèo đò ở khúc sông vắng. Đêm nào trời chuyển giông, dù đã nghỉ chèo, ông vẫn tự bỏ tiền dầu thắp một chiếc đèn lồng treo cao trước bến để thuyền bè qua lại không đâm vào bãi đá ngầm. Nhiều năm sau, một trận lũ lớn bất ngờ ập về lúc nửa đêm, nhà ông bị nước vây kín. Chính những người lái thuyền từng nhờ ánh đèn của ông đã kịp thời quay ghe tới đưa cả gia đình ông lên gò cao an toàn.",
          moral: "Ánh sáng ta thắp lên cho người khác đi qua đêm tối, đến một ngày sẽ soi đường cứu lấy chính mình."
        },
        {
          id: "vh2",
          title: "Tảng đá nhọn giữa con ngõ nhỏ",
          body: "Đầu ngõ xóm nghèo có một tảng đá nhọn trồi lên khiến người đi chợ sớm và trẻ nhỏ hay vấp ngã. Ai đi qua cũng chỉ lắc đầu trách móc rồi bước tránh. Riêng anh Hòa thợ mộc một buổi trưa nắng đã vác xà beng ra đào suốt hai tiếng, san phẳng lối đi cho cả xóm. Vài tháng sau, khi anh gặp tai nạn lao động cần phẫu thuật gấp, cả xóm tự nguyện gom góp lo liệu và chăm sóc mẹ già giúp anh vượt qua cơn hoạn nạn.",
          moral: "Phước đức không nằm ở những lời hứa lớn lao, mà ở việc lặng lẽ gỡ bớt một chướng ngại nhỏ cho đời."
        },
        {
          id: "vh3",
          title: "Bát cháo nóng cho người lỡ đường",
          body: "Cô Lan bán cháo sáng ven đường, tuy chẳng khá giả nhưng hễ thấy cụ già hay người nhặt ve chai đi qua vẻ mệt mỏi, cô đều múc tặng một bát cháo nóng kèm nụ cười niềm nở. Một buổi sáng mưa lạnh, cô mời một ông lão rách rưới bị tụt huyết áp vào ngồi nghỉ và cho ăn no. Không ngờ đó là cha của một vị bác sĩ đầu ngành đi lạc từ hôm trước; về sau khi con nhỏ của cô mắc bệnh hiếm, chính vị bác sĩ ấy đã tận tâm chữa khỏi hoàn toàn.",
          moral: "Một bát cơm trao đi bằng lòng từ ái có thể gieo nên mối thiện duyên cứu nguy vào lúc không ngờ nhất."
        },
        {
          id: "vh4",
          title: "Túi tiền bỏ quên ở bến xe",
          body: "Anh Tuấn chạy xe ôm công nghệ nhặt được một chiếc túi vải có hơn hai chục triệu đồng cùng tập hồ sơ bệnh án. Dù lúc ấy đang thiếu tiền đóng học phí cho con, anh vẫn lập tức dừng chạy cuốc mới, quay lại bệnh viện tìm đúng địa chỉ trả lại cho gia đình bệnh nhân đang khóc ngất vì lo sợ. Cảm kích tấm lòng ngay thẳng, người thân bệnh nhân đã giới thiệu anh vào làm lái xe chính thức với thu nhập ổn định và chế độ chu đáo.",
          moral: "Giữ lòng trong sạch trước món lợi không thuộc về mình là cách tích tụ phước báu bền vững nhất."
        },
        {
          id: "vh5",
          title: "Đong thêm gạo để giữ thể diện cho người nghèo",
          body: "Bà Ba mở tiệm gạo nhỏ ở phố huyện. Biết có một người mẹ góa con đông mỗi lần mua chỉ dám mua nửa cân, bà không bao giờ tỏ vẻ ban ơn mà luôn âm thầm xúc thêm một bát đầy cho vào túi để chị khỏi tủi thân. Mười năm sau, tiệm bà gặp trận hỏa hoạn từ nhà bên lan sang, chính những người hàng xóm từng chịu ơn tử tế của bà đã bất chấp nguy hiểm lao vào khuân hàng hóa và chung tay dựng lại mái nhà cho bà.",
          moral: "Giúp người đã quý, giúp mà vẫn giữ trọn lòng tự trọng cho họ thì phước đức lại càng dày gấp bội."
        },
        {
          id: "vh6",
          title: "Chiếc áo bông trên chuyến xe đèo",
          body: "Mùa đông rét cắt da, ông Minh đi buôn hàng miền ngược thấy một em bé co ro trên bến xe liền cởi chiếc áo bông dày nhường lại cho em rồi vào quán trà bên đường sưởi ấm đợi chuyến sau. Vì nán lại muộn hơn một tiếng, chuyến xe ông định đi ban đầu gặp sự cố sạt lở đất phía trước, còn ông hoàn toàn bình an vô sự.",
          moral: "Một niệm khởi lòng thương người đôi khi chính là nhịp dừng kỳ diệu giúp ta tránh khỏi tai ương."
        },
        {
          id: "vh7",
          title: "Bức thư minh oan cho người đồng nghiệp",
          body: "Trong công ty nọ xảy ra sự cố thất thoát dữ liệu, mọi nghi ngờ đều đổ dồn vào một nhân viên mới ít nói. Ai cũng ngại liên lụy nên im lặng, duy chỉ có Hưng bỏ cả cuối tuần kiểm tra lại nhật ký hệ thống rồi trình bày sự thật để minh oan cho bạn. Hai năm sau, khi Hưng bị một đối thủ chơi xấu vu khống trong dự án lớn, chính người đồng nghiệp năm xưa đã đứng ra cung cấp bằng chứng bảo vệ danh dự cho anh.",
          moral: "Bảo vệ lẽ phải cho người vô tội là tự xây cho mình tấm khiên bình an trước gió bão cuộc đời."
        },
        {
          id: "vh8",
          title: "Bình trà đá miễn phí trước cổng viện",
          body: "Suốt bảy năm trời, ông Sáu về hưu ngày nào cũng dậy từ năm giờ sáng đun nước lá vối, đặt bình trà sạch trước cổng bệnh viện huyện cho thân nhân người bệnh uống miễn phí. Chẳng cầu danh tiếng, ông chỉ thấy lòng vui khi người ta đỡ khát giữa trưa hè. Tuổi đã ngoài bảy mươi nhưng tinh thần ông luôn minh mẫn, bệnh xương khớp cũ dần thuyên giảm, con cháu trong nhà đều hiếu thảo hòa thuận.",
          moral: "Tâm hoan hỷ khi làm điều lành chính là liều thuốc dưỡng sinh quý giá nhất nuôi dưỡng thọ mệnh và phúc khí."
        },
        {
          id: "vh9",
          title: "Bờ rào lùi lại nửa thước",
          body: "Khi xây lại tường rào, nhà anh Dũng bàn với vợ tự nguyện lùi vào nửa thước đất để khúc cua đầu xóm rộng rãi, xe cứu thương hay người đi đêm dễ qua lại. Có người bảo anh dại vì đất đai đắt đỏ, anh chỉ cười bảo đổi chút đất lấy sự bình an cho cả xóm thì đáng lắm. Quả nhiên, từ ngày con ngõ thông thoáng, xóm giềng quý trọng nhà anh hết mực, việc buôn bán tại nhà cũng nhờ thế mà tấp nập bất ngờ.",
          moral: "Nhường người một bước không hề mất mát, trái lại mở rộng thêm đường phước cho chính gia đạo mình."
        },
        {
          id: "vh10",
          title: "Chuyến đò nửa đêm không nhận công",
          body: "Giữa đêm mưa gió, một người đàn ông hớt hải gọi cửa nhờ bác Hải chèo thuyền đưa vợ sắp sinh vượt sông sang trạm y tế. Không màng hiểm nguy hay tiền bạc, bác lập tức chèo xuyên sóng đưa hai mẹ con tới nơi bình an rồi lặng lẽ ra về. Hai mươi năm sau, con trai bác gặp tai nạn giao thông nặng ở thành phố, người bác sĩ trực đêm dốc hết tâm sức cứu sống cậu lại chính là đứa trẻ năm xưa chào đời nhờ chuyến đò ấy.",
          moral: "Nhân lành gieo xuống không bao giờ mất đi, chỉ chờ đúng thời khắc nở thành quả ngọt cứu độ đời ta."
        },
        {
          id: "vh11",
          title: "Nắm thóc giống chia đều sau mùa lũ",
          body: "Trận lụt lịch sử cuốn trôi gần hết lúa giống của làng, duy chỉ nhà cụ Khang ở gò cao giữ được kho thóc. Thay vì bán giá cao lúc khan hiếm, cụ chia một nửa cho các hộ khó khăn mượn không lấy lãi để kịp xuống vụ mới. Mùa sau lúa tốt bời bời, dân làng không những trả đủ mà từ đó trở đi hễ nhà cụ có việc lớn nhỏ, cả làng đều xúm vào giúp đỡ như người ruột thịt.",
          moral: "Lúc người khác ngặt nghèo mà ta biết sẻ chia, phước báu sinh ra đủ che chở cho cả một đời bình yên."
        },
        {
          id: "vh12",
          title: "Tờ giấy nợ được xé đi trong ngày cuối năm",
          body: "Ông Thành cho một người bạn cũ vay khoản tiền khá lớn để làm ăn, nhưng không may bạn ông lâm bệnh nặng khiến gia đình khánh kiệt. Chiều ba mươi Tết, ông Thành tới thăm, không đòi nợ mà mang theo giỏ quà rồi tự tay xé tờ giấy vay trước mặt vợ chồng bạn để họ yên tâm chữa bệnh. Lòng ông nhẹ bẫng như trút bỏ tảng đá, năm sau đó công việc của ông bất ngờ gặp thời thuận lợi, thu về gấp nhiều lần số tiền đã cho đi.",
          moral: "Lòng bao dung biết buông bỏ chấp niệm tiền bạc thường mở ra cánh cửa đón nhận những phước lành lớn hơn."
        },
        {
          id: "vh13",
          title: "Thầy thuốc không lấy tiền người cùng khổ",
          body: "Bác sĩ Hạnh mở phòng khám nhỏ ở vùng quê. Với người có điều kiện, ông thu phí vừa phải, còn hễ gặp cụ già neo đơn hay công nhân nghèo, ông đều khám kỹ rồi gói thuốc biếu không. Tiếng thơm về y đức lan khắp vùng, không ai ghen ghét đố kỵ; tuổi già ông sống an nhiên, con cái đều noi gương cha trở thành những người tài đức vẹn toàn.",
          moral: "Tích tiền bạc có lúc vơi cạn, tích âm đức thì càng dùng càng đầy, lưu truyền phúc ấm cho nhiều thế hệ."
        },
        {
          id: "vh14",
          title: "Lời khuyên ngăn cuộc xô xát",
          body: "Trên đường đi làm về, anh Nam thấy hai thanh niên va quệt xe suýt đánh nhau giữa ngã tư. Thay vì đứng quay phim hả hê, anh bước vào nhẹ nhàng hòa giải, thậm chí tự bỏ chút tiền lẻ mua giúp gương xe vỡ cho bên thiệt hại để hai người bắt tay bỏ qua. Sau đó không lâu, khi xe anh bị hỏng giữa đoạn đường vắng ban đêm, chính một trong hai chàng trai hôm ấy đã nhận ra và nhiệt tình sửa giúp miễn phí.",
          moral: "Hóa giải một cơn giận dữ cho đời cũng là gieo xuống hạt giống bình an cho những chặng đường ta đi."
        },
        {
          id: "vh15",
          title: "Rặng tre chắn gió ven sông",
          body: "Ông lão Năm sống một mình bên triền đê, mỗi mùa mưa xuống ông lại lặng lẽ trồng thêm vài khóm tre để giữ đất khỏi sạt lở. Nhiều người cười ông rảnh việc vì đất đê đâu phải đất nhà ông. Mười năm sau, rặng tre xanh rì hóa thành bức tường tự nhiên chắn trọn cơn bão lớn, bảo vệ nguyên vẹn cả xóm bãi và mái nhà nhỏ của ông đứng vững giữa phong ba.",
          moral: "Việc thiện làm không màng tư lợi sẽ kết thành bóng mát vững chãi che chở cho ta lúc gió bão cuộc đời."
        }
      ],
      tinh_duyen: [
        {
          id: "td1",
          title: "Chiếc ô nghiêng dưới cơn mưa chiều",
          body: "Chiều tan tầm mưa đổ như trút, Huy thấy một bà cụ bán rau đứng co ro trước hiên cửa hàng mà chẳng có áo mưa. Anh liền đưa chiếc ô duy nhất của mình che cho cụ đi bộ ra tận đầu ngõ rồi tự mình chạy dưới mưa về nhà. Cô gái đứng trú mưa cạnh đó chứng kiến trọn vẹn sự dịu dàng không màu mè ấy, bèn chạy theo gửi anh chiếc khăn giấy — từ một hành động tử tế vô tình, hai người nên duyên vợ chồng hạnh phúc.",
          moral: "Sự tử tế chân thật là sức hút đẹp đẽ nhất, tự nhiên dẫn lối những tâm hồn đồng điệu tìm thấy nhau."
        },
        {
          id: "td2",
          title: "Mười phút lặng im trước khi nói lời cay đắng",
          body: "Vợ chồng Minh và Thảo thuở mới cưới hay cãi vã chỉ vì những chuyện lặt vặt trong nhà. Một lần được người lớn khuyên bảo, hai người lập giao ước: hễ ai thấy sắp nổi nóng sẽ tự giác ra ban công hít thở mười phút rồi mới nói chuyện tiếp. Nhờ mười phút dịu lại ấy, biết bao câu nói tổn thương đã được thay bằng lời lắng nghe, giúp hôn nhân của họ đi qua hai mươi năm vẫn ấm êm như thuở ban đầu.",
          moral: "Nhịn nhau một lời lúc nóng giận là giữ lại được cả bầu trời bình yên cho mái ấm dài lâu."
        },
        {
          id: "td3",
          title: "Kỷ vật được trả lại nguyên vẹn",
          body: "Trong tiệm sách cũ, Mai vô tình nhặt được tấm ảnh gia đình đã ố vàng kèm địa chỉ mờ nhòe kẹp trong cuốn tiểu thuyết. Cô kiên nhẫn dò hỏi suốt một tuần để mang trả lại tận tay chủ nhân. Người nhận lại tấm ảnh là một kiến trúc sư trẻ đang xúc động vì tưởng đã mất kỷ vật duy nhất của bà ngoại. Sự tận tâm và trái tim ấm áp của Mai đã mở ra một mối nhân duyên sâu sắc, bền chặt.",
          moral: "Khi ta biết nâng niu những điều quý giá của người khác, duyên lành cũng sẽ nâng niu trái tim ta."
        },
        {
          id: "td4",
          title: "Bữa cơm nguội và lời cảm ơn muộn",
          body: "Bận rộn mưu sinh, anh Long dần coi những bữa cơm vợ nấu là điều hiển nhiên, ít khi trò chuyện khiến không khí gia đình ngày càng trầm lắng. Một đêm đi công tác về muộn, thấy vợ vẫn thức đợi hâm lại bát canh nóng, anh bất chợt ôm lấy vợ và nói lời cảm ơn chân thành. Chỉ một sự trân trọng giản dị ấy đã làm tan chảy mọi tủi thân âm ỉ, kéo lửa ấm trở về trọn vẹn trong ngôi nhà nhỏ.",
          moral: "Tình yêu không chết vì thiếu vật chất, mà chỉ nguội đi khi ta quên nói lời biết ơn với người bên cạnh."
        },
        {
          id: "td5",
          title: "Đóa hoa cúc ủng hộ cụ già bán rong",
          body: "Chiều thứ Bảy nào Nhi cũng ghé mua bó hoa cúc nhỏ của bà cụ ngồi cuối phố, chẳng mặc cả bao giờ mà còn hay hỏi thăm sức khỏe của bà. Chàng trai chủ tiệm cà phê đối diện lặng lẽ để ý thói quen nhân hậu ấy suốt nhiều tháng trời. Một ngày mưa, anh mời cô tách trà gừng nóng để làm quen, bảo rằng người biết thương một cụ già xa lạ chắc chắn sẽ là người bạn đời đáng trân quý cả cuộc đời.",
          moral: "Cách ta đối xử với những người yếu thế phản chiếu vẻ đẹp sâu thẳm nhất của tâm hồn và chiêu cảm lương duyên."
        },
        {
          id: "td6",
          title: "Chén trà ấm dành cho người đến trễ",
          body: "Buổi hẹn đầu tiên, xe của Quân bị hỏng giữa đường khiến anh đến muộn gần một tiếng trong bộ dạng lấm lem bụi đường, lòng áy náy vô cùng. Trái với dự đoán bị giận dỗi, Linh mỉm cười đưa anh cốc nước ấm và hỏi anh có bị ngã đau không. Sự bao dung nhẹ nhàng ấy khiến Quân nhận ra đây chính là bến đỗ bình yên mà anh tìm kiếm bấy lâu.",
          moral: "Sự dịu dàng và cảm thông đúng lúc có sức mạnh gắn kết hai trái tim hơn ngàn lời hoa mỹ."
        },
        {
          id: "td7",
          title: "Đôi giày mới cho cha già",
          body: "Dù lương tháng đầu tiên còn khiêm tốn, Phong vẫn dành dụm mua tặng cha đôi giày êm chân để cha đỡ đau khớp mỗi sáng đi bộ. Trong buổi họp mặt bạn bè, nghe mẹ Phong vô tình kể lại câu chuyện nhỏ ấy, cô bạn học cũ vốn kín tiếng bỗng nhìn anh bằng ánh mắt hoàn toàn khác. Hai người dần trò chuyện nhiều hơn rồi nên duyên vợ chồng, sống với nhau đầy hiếu nghĩa và kính trọng.",
          moral: "Người biết hiếu thảo và trân trọng gốc rễ gia đình tự thân đã mang sẵn nền móng của một cuộc hôn nhân hạnh phúc."
        },
        {
          id: "td8",
          title: "Hai chiếc bát sứ có vết rạn",
          body: "Cụ ông bảy mươi tuổi giữ mãi bộ bát cũ có vết rạn nhỏ khiến cháu ngoại thắc mắc sao không vứt đi mua bộ mới. Cụ cười hiền bảo rằng hôn nhân cũng như đồ gốm thủ công, sống bên nhau lâu ngày khó tránh có vài vết xước nhỏ; người khôn ngoan sẽ biết dùng vàng hàn lại cho đẹp hơn chứ không vội đập bỏ để đi tìm sự hoàn hảo không có thật.",
          moral: "Duyên bền không phải nhờ hai người hoàn hảo, mà nhờ hai người không hoàn hảo biết bao dung và sửa chữa cùng nhau."
        },
        {
          id: "td9",
          title: "Chú mèo nhỏ trước cổng khu trọ",
          body: "Đêm gió mùa về, một chú mèo con ướt sũng kêu yếu ớt trước cổng khu tập thể. Hà mang khăn ấm xuống lau cho nó, đúng lúc Khang ở tầng trên cũng mang hộp sữa xuống. Cùng nhau chăm sóc sinh linh bé nhỏ suốt những ngày sau đó, hai con người từng ngại mở lòng dần tìm thấy sự đồng cảm sâu sắc và viết nên câu chuyện tình yêu dịu dàng.",
          moral: "Lòng trắc ẩn là sợi dây tơ hồng tinh tế nhất, kéo những trái tim lương thiện đến gần bên nhau."
        },
        {
          id: "td10",
          title: "Cánh diều và sợi dây tin tưởng",
          body: "Trước kia Trang hay lo âu, liên tục kiểm soát tin nhắn và thời gian của người yêu khiến cả hai đều mệt mỏi. Khi nhận ra tình yêu cần không gian để thở, cô học cách tin tưởng, dành thời gian chăm sóc bản thân và ủng hộ đam mê của anh. Kỳ diệu thay, khi cô buông bớt sự kiểm soát, người yêu lại càng chủ động chia sẻ và gắn bó với cô hơn bao giờ hết.",
          moral: "Yêu thương chân chính không phải là nắm chặt trong tay, mà là trao nhau sự tin tưởng để cả hai tự nguyện quay về."
        },
        {
          id: "td11",
          title: "Chiếc khăn len đan còn vụng về",
          body: "Mùa đông đầu tiên quen nhau, Vy tự tay thức nhiều đêm đan tặng người yêu chiếc khăn len, dù mũi đan chỗ lỏng chỗ chặt chưa thật đều tay. Anh trân trọng quàng chiếc khăn ấy suốt nhiều mùa đông liền và tự hào kể với bạn bè. Vì cảm nhận được tấm lòng biết trân quý từng điều nhỏ bé ấy, Vy hết lòng vun vén cho tình yêu và cả hai cùng xây nên tổ ấm tràn ngập tiếng cười.",
          moral: "Biết trân trọng tấm lòng hơn hình thức bên ngoài sẽ khiến người thương nguyện ý dành cho ta cả đời dịu dàng."
        },
        {
          id: "td12",
          title: "Thói quen khen nhau mỗi sáng đầu tuần",
          body: "Sau mười năm chung sống, vợ chồng anh Kiên thấy mình chỉ toàn nói với nhau về hóa đơn và áp lực. Hai người bèn đặt ra một thói quen nhỏ: mỗi sáng thứ Hai sẽ nói cho nhau nghe một điều tốt đẹp mà đối phương đã làm trong tuần qua. Chỉ vài tháng sau, sự căng thẳng dần tan biến, nụ cười trở lại thường trực trên môi cả hai và con cái trong nhà cũng vui vẻ hẳn lên.",
          moral: "Tình cảm giống như khu vườn; ta tưới bằng lời ghi nhận mỗi ngày thì hoa hạnh phúc tự khắc nở rộ."
        },
        {
          id: "td13",
          title: "Bàn tay nắm chặt lúc trắng tay",
          body: "Khi công việc kinh doanh của Hưng phá sản, bạn bè xã giao dần thưa thớt, chỉ riêng cô bạn gái tên An vẫn ở bên, cùng anh thu vén nợ nần và động viên anh làm lại từ đầu. Chẳng những không oán trách, cô còn luôn giữ thể diện cho anh trước mặt mọi người. Năm năm sau, khi Hưng gây dựng lại sự nghiệp vững mạnh hơn xưa, anh cưới An và cả đời kính trọng, thương yêu vợ hết mực.",
          moral: "Nghĩa tình đi qua ngày gian khó mới là thứ vàng mười làm nên cuộc hôn nhân giàu sang cả vật chất lẫn tâm hồn."
        },
        {
          id: "td14",
          title: "Bữa cơm nhà thay cho cuộc vui ồn ào",
          body: "Từng có thời gian anh Đạt mải mê tiệc tùng xã giao bên ngoài khiến vợ con lủi thủi ăn cơm một mình. Một hôm nghe con nhỏ hỏi ngây thơ sao bố ít ăn cơm nhà thế, anh giật mình tỉnh ngộ, chủ động giảm hẳn những cuộc gặp không cần thiết để về nấu nướng cùng vợ. Từ đó gia đạo êm ấm lạ thường, tâm anh vững vàng hơn nên sự nghiệp bên ngoài cũng hanh thông hơn trước.",
          moral: "Gia hòa vạn sự hưng — dành thời gian chân thành cho người thân là cách nuôi dưỡng phước tình duyên bền chặt nhất."
        },
        {
          id: "td15",
          title: "Nụ cười rạng rỡ với người phục vụ",
          body: "Trong buổi gặp mặt làm quen tại một quán ăn đông khách, nhân viên vô tình làm đổ chút nước ra bàn. Thay vì cau có trách mắng, Ngọc nhẹ nhàng giúp bạn trẻ ấy lau bàn và mỉm cười bảo không sao đâu. Chàng trai ngồi đối diện lập tức cảm mến sự thanh lịch và nhân hậu tự nhiên của cô; anh biết rằng người giữ được vẻ điềm đạm khi gặp sự cố nhỏ sẽ cùng anh đi qua được mọi thăng trầm cuộc sống.",
          moral: "Vẻ đẹp dịu dàng của tâm tính luôn là tín hiệu rõ ràng nhất thu hút một mối lương duyên xứng đáng."
        }
      ],
      cong_viec: [
        {
          id: "cv1",
          title: "Cái đinh đóng kỹ ở mặt khuất",
          body: "Anh thợ mộc trẻ tên Sơn khi đóng tủ gỗ cho khách luôn bào nhẵn và đóng đinh thật chắc cả ở mặt sau áp sát tường — nơi chẳng mấy ai nhìn tới. Chủ nhà lúc dọn phòng vô tình xoay tủ lại, vô cùng kinh ngạc trước sự tỉ mỉ ấy. Ấn tượng bởi chữ tâm trong nghề, vị khách đã giới thiệu Sơn làm nội thất cho cả khu biệt thự mới, mở ra xưởng mộc lớn nổi tiếng khắp vùng.",
          moral: "Sự tử tế khi không ai nhìn thấy chính là nền móng vững chắc nhất làm nên danh tiếng và tài lộc lâu dài."
        },
        {
          id: "cv2",
          title: "Hạt gạo sạch giữa thời chạy theo lợi nhuận",
          body: "Gia đình ông Bình buôn gạo lâu năm. Có đợt giá gạo tăng cao, nhiều nơi trộn gạo cũ để tăng lời, nhưng ông kiên quyết giữ đúng chất lượng, thà lãi mỏng chứ không dối khách. Khi thị trường bão hòa và khách hàng trở nên thận trọng, đại lý của ông lại là nơi duy nhất đông nghịt người mua, rồi phát triển thành thương hiệu gạo sạch được siêu thị lớn ký hợp đồng dài hạn.",
          moral: "Lợi ích gian dối chỉ đến nhất thời, còn chữ tín giữ trọn sẽ mang lại nguồn tài lộc bền vững suốt đời."
        },
        {
          id: "cv3",
          title: "Lời nhận lỗi thẳng thắn của người nhân viên trẻ",
          body: "Trong buổi tổng kết dự án, một lỗi nhỏ ở khâu báo giá khiến công ty mất khoản lời nhỏ. Thay vì đổ lỗi cho bộ phận khác, nhân viên trẻ tên Đức đứng dậy nhận trách nhiệm do mình sơ suất và trình bày ngay phương án khắc phục triệt để. Giám đốc không những không phạt mà còn đánh giá rất cao bản lĩnh trung thực của anh, nửa năm sau cất nhắc anh lên vị trí trưởng nhóm.",
          moral: "Dám nhận sai và chịu trách nhiệm đến cùng là phẩm chất hiếm quý đưa người làm nghề lên vị thế lãnh đạo."
        },
        {
          id: "cv4",
          title: "Người kỹ sư không giấu nghề",
          body: "Chú Hải là kỹ sư lành nghề, mỗi khi có thực tập sinh hay nhân viên mới vào xưởng, chú đều tận tình vẽ sơ đồ chỉ dẫn cặn kẽ mà không sợ người khác giỏi hơn mình. Nhiều năm sau, khi chú mở xưởng cơ khí riêng gặp lúc khó khăn đầu ra, chính những người học trò năm xưa nay đã thành trưởng phòng ở các nhà máy lớn đồng loạt giới thiệu đơn hàng giúp xưởng chú phát đạt rực rỡ.",
          moral: "Nâng đỡ người khác cùng tiến bộ không làm ta mất đi chỗ đứng, mà xây nên mạng lưới quý nhân vô giá."
        },
        {
          id: "cv5",
          title: "Chiếc cân đủ lạng giữa chợ phiên",
          body: "Chị Hoa bán nông sản ở góc chợ nhỏ, lúc nào cũng chọn rau tươi và cân đủ thậm chí nhỉnh thêm chút cho khách vui. Ai mua một lần cũng thành khách quen. Nhờ sự thật thà ấy, từ một sạp nhỏ ban đầu, chị được chủ vườn tin tưởng gửi bán độc quyền rồi từng bước mở rộng thành chuỗi cửa hàng thực phẩm sạch ăn nên làm ra.",
          moral: "Thiệt một chút trước mắt để giữ lòng tin khách hàng là khoản đầu tư sinh lời bền bỉ nhất trong kinh doanh."
        },
        {
          id: "cv6",
          title: "Lời từ chối hợp đồng mờ ám",
          body: "Công ty nhỏ của anh Việt từng được mời tham gia một dự án có khoản lợi nhuận cực lớn nhưng yêu cầu làm sai lệch tiêu chuẩn vật tư. Dù đang rất cần vốn xoay vòng, anh vẫn dứt khoát từ chối vì không muốn đánh đổi lương tâm. Một năm sau, dự án kia đổ bể khiến các bên liên quan vướng vòng lao lý, còn doanh nghiệp anh được đối tác quốc tế tin tưởng tìm đến ký hợp đồng minh bạch lớn gấp nhiều lần.",
          moral: "Giữ vững đạo đức nghề nghiệp là cách tự bảo vệ sự nghiệp vững vàng nhất trước những cạm bẫy ngắn hạn."
        },
        {
          id: "cv7",
          title: "Nồi nước dùng không bớt xương ngày vắng khách",
          body: "Mở quán phở trong con hẻm nhỏ, thời gian đầu quán cô Mai rất vắng. Có người khuyên cô giảm bớt thịt xương để đỡ lỗ, nhưng cô kiên quyết giữ đúng công thức ninh xương thật ngọt như nấu cho người nhà ăn. Thực khách ăn một lần nhớ mãi rồi rủ thêm bạn bè tới, chẳng bao lâu quán nhỏ luôn kín bàn từ sáng sớm và mở thêm được hai chi nhánh mới.",
          moral: "Chất lượng thật không bao giờ bị chôn vùi; chỉ cần đủ kiên nhẫn, giá trị chân chính sẽ tự tìm thấy người trân trọng."
        },
        {
          id: "cv8",
          title: "Mười lăm phút đến sớm mỗi ngày",
          body: "Từ ngày đầu đi làm, Thư luôn giữ thói quen đến văn phòng sớm mười lăm phút để sắp xếp công việc chu đáo trước giờ họp. Một buổi sáng, đối tác quan trọng bất ngờ ghé công ty sớm hơn lịch hẹn khi mọi người chưa kịp tới. Thư bình tĩnh đón tiếp, trình bày mạch lạc toàn bộ hồ sơ dự án, tạo ấn tượng xuất sắc giúp công ty ký được hợp đồng lớn và mở ra bước ngoặt thăng tiến cho chính cô.",
          moral: "Kỷ luật nhỏ lặp lại đều đặn mỗi ngày chính là bệ phóng để ta sẵn sàng đón bắt cơ hội lớn khi thời tới."
        },
        {
          id: "cv9",
          title: "Lời khuyên thật lòng của chủ tiệm thuốc",
          body: "Một khách hàng mang đơn định mua loại thực phẩm bổ sung rất đắt tiền, nhưng dược sĩ Tâm xem kỹ tình trạng rồi nhẹ nhàng khuyên khách chỉ cần điều chỉnh ăn uống nghỉ ngơi và dùng loại cơ bản giá rẻ hơn nhiều. Hôm đó tiệm mất một đơn hàng lớn, nhưng vị khách vô cùng cảm phục, kể lại khắp khu phố khiến tiệm thuốc của Tâm trở thành địa chỉ uy tín nhất vùng.",
          moral: "Đặt lợi ích thực sự của khách hàng lên trên doanh số nhất thời sẽ mang về niềm tin và sự nghiệp hưng thịnh lâu dài."
        },
        {
          id: "cv10",
          title: "Hai lớp túi bọc hàng trong cơn mưa bão",
          body: "Làm nghề giao hàng, anh Kiên gặp cơn mưa lớn giữa lúc đang chở đơn sách quý của khách. Thay vì chạy vội cho xong chuyến, anh tấp vào hiên quán mua thêm hai lớp túi bóng bọc thật kín để sách không dính một giọt nước. Nhận gói hàng khô ráo từ tay người giao hàng ướt sũng, vị giám đốc nhà sách lập tức mời anh về làm quản lý đội vận chuyển với thu nhập và tương lai rộng mở.",
          moral: "Không có công việc nào là nhỏ bé khi ta đặt vào đó sự tận tâm và lòng tự trọng nghề nghiệp."
        },
        {
          id: "cv11",
          title: "Cuốn sổ ghi chép những lần thất bại",
          body: "Khởi nghiệp xưởng bánh nhỏ, hai năm đầu Linh liên tục gặp trục trặc về công thức và nguồn nguyên liệu. Thay vì nản chí bỏ cuộc hay đổ lỗi cho thị trường, cô ghi chép cẩn thận từng sai sót, lắng nghe từng góp ý khó nghe nhất của khách hàng để sửa đổi mỗi ngày. Đến năm thứ ba, sản phẩm của cô hoàn thiện vượt trội và nhanh chóng chiếm lĩnh thị trường địa phương.",
          moral: "Mỗi lần vấp ngã được nhìn nhận bằng thái độ cầu tiến đều là một bậc thang đưa sự nghiệp lên tầm cao mới."
        },
        {
          id: "cv12",
          title: "Người chủ biết chia phần thưởng xứng đáng",
          body: "Khi công ty thiết kế có năm đầu tiên lãi lớn, thay vì giữ phần lớn lợi nhuận cho riêng mình, giám đốc Huy trích thưởng công bằng cho từng nhân viên từ người thiết kế chính đến chị tạp vụ. Nhờ cảm nhận được sự trân trọng thật lòng, toàn thể nhân sự gắn bó hết mình, nhiều người giỏi chủ động xin về đầu quân giúp công ty phát triển vượt bậc suốt nhiều năm liền.",
          moral: "Tài tụ thì nhân tán, tài tán thì nhân tụ — biết chia sẻ thành quả với cộng sự sẽ quy tụ được hiền tài dựng nên nghiệp lớn."
        },
        {
          id: "cv13",
          title: "Chữ hẹn vàng của người thợ may già",
          body: "Tiệm may của bác Tám nằm sâu trong ngõ nhỏ nhưng suốt ba mươi năm lúc nào cũng đông khách. Bí quyết của bác rất giản dị: đã hẹn ngày giờ nào giao áo thì dù có phải thức thêm buổi tối bác vẫn hoàn thành chuẩn chỉnh từng đường kim mũi chỉ, chưa từng để khách phải đi lại hai lần. Sự đúng hẹn ấy đã biến tiệm nhỏ thành địa chỉ quen thuộc của cả ba thế hệ khách hàng.",
          moral: "Giữ đúng lời hứa từ những việc nhỏ nhất là thương hiệu cá nhân đắt giá mà không tiền bạc nào mua được."
        },
        {
          id: "cv14",
          title: "Năm năm lặng lẽ mài một mũi dùi",
          body: "Thấy bạn bè nhảy việc liên tục theo các trào lưu kiếm tiền nhanh, Hoàng vẫn chọn kiên trì gắn bó và đào sâu nghề lập trình hệ thống suốt năm năm trời. Khi thị trường biến động và những trào lưu ngắn hạn thoái trào, trình độ chuyên sâu vững vàng của Hoàng trở thành thứ vô cùng khan hiếm, giúp anh được các tập đoàn lớn săn đón với mức đãi ngộ mơ ước.",
          moral: "Sự nghiệp vững bền được xây bằng chiều sâu năng lực chứ không phải tốc độ chạy theo đám đông."
        },
        {
          id: "cv15",
          title: "Chiếc cầu nhỏ nối đường làm ăn",
          body: "Thu mua nông sản ở vùng sâu, thấy cây cầu gỗ bắc qua suối đã mục nát khiến bà con chở hàng vất vả, anh Tùng tự trích một phần lợi nhuận góp cùng dân bản dựng lại cầu bê tông chắc chắn. Từ ngày có cầu mới, xe cộ đi lại thông suốt, bà con tin yêu dành những mùa quả ngon nhất bán cho anh trước tiên, giúp việc làm ăn ngày càng phát đạt bền vững.",
          moral: "Làm giàu đi đôi với tạo lợi ích cho cộng đồng xung quanh thì con đường sự nghiệp tự khắc rộng mở thênh thang."
        }
      ]
    };

    /* =========================================================================
       5. CÁC HÀM TÍNH TOÁN CHÍNH XÁC (TỬ VI, THẦN SỐ, CHIÊM TINH, CHỐNG LẶP)
       ========================================================================= */
    const memoryStoryBags = {};
    const memoryLastStory = {};

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function stripVietnamese(str) {
      return str
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .replace(/đ/g, "d")
        .replace(/Đ/g, "D")
        .toUpperCase()
        .replace(/[^A-Z]/g, "");
    }

    function sumDigits(n) {
      return String(Math.abs(n))
        .split("")
        .reduce((acc, ch) => acc + Number(ch), 0);
    }

    function reduceNumerology(n, keepMaster = true) {
      let val = Number(n);
      while (val > 9) {
        if (keepMaster && (val === 11 || val === 22 || val === 33)) break;
        val = sumDigits(val);
      }
      return val;
    }

    function calcLifePath(day, month, year) {
      const total = sumDigits(day) + sumDigits(month) + sumDigits(year);
      return reduceNumerology(total, true);
    }

    function calcPersonalYear(day, month, currentYear) {
      const total = sumDigits(day) + sumDigits(month) + sumDigits(currentYear);
      return reduceNumerology(total, false);
    }

    function calcNameNumber(fullName) {
      const clean = stripVietnamese(fullName);
      if (!clean) return 1;
      let total = 0;
      for (let i = 0; i < clean.length; i++) {
        const code = clean.charCodeAt(i) - 64; // A=1..Z=26
        total += ((code - 1) % 9) + 1;
      }
      return reduceNumerology(total, true);
    }

    function getCanChi(year) {
      const canIdx = ((year % 10) + 10) % 10;
      const chiIdx = ((year % 12) + 12) % 12;
      return {
        can: THIEN_CAN[canIdx],
        chi: DIA_CHI[chiIdx],
        canIdx,
        chiIdx,
        full: `${THIEN_CAN[canIdx]} ${DIA_CHI[chiIdx]}`
      };
    }

    function getNapAm(year) {
      const cycle60 = (((year - 4) % 60) + 60) % 60;
      return NAP_AM_30[Math.floor(cycle60 / 2)];
    }

    function getZodiac(day, month) {
      const signs = [
        { name: "Ma Kết", end: [1, 19], elem: "Đất", vibe: "bền bỉ, sâu sắc và trọng trách nhiệm" },
        { name: "Bảo Bình", end: [2, 18], elem: "Khí", vibe: "độc lập, giàu ý tưởng và nhân văn" },
        { name: "Song Ngư", end: [3, 20], elem: "Nước", vibe: "giàu lòng trắc ẩn và trực giác tinh tế" },
        { name: "Bạch Dương", end: [4, 19], elem: "Lửa", vibe: "nhiệt huyết, thẳng thắn và dũng cảm" },
        { name: "Kim Ngưu", end: [5, 20], elem: "Đất", vibe: "điềm đạm, chân thành và kiên định" },
        { name: "Song Tử", end: [6, 20], elem: "Khí", vibe: "lanh lợi, linh hoạt và giàu sức hút" },
        { name: "Cự Giải", end: [7, 22], elem: "Nước", vibe: "ấm áp, chu đáo và nặng tình gia đạo" },
        { name: "Sư Tử", end: [8, 22], elem: "Lửa", vibe: "hào sảng, tự tin và giàu khí chất" },
        { name: "Xử Nữ", end: [9, 22], elem: "Đất", vibe: "cẩn trọng, tinh tường và cầu toàn" },
        { name: "Thiên Bình", end: [10, 22], elem: "Khí", vibe: "hài hòa, tinh tế và công tâm" },
        { name: "Bọ Cạp", end: [11, 21], elem: "Nước", vibe: "sâu sắc, bản lĩnh và chung thủy" },
        { name: "Nhân Mã", end: [12, 21], elem: "Lửa", vibe: "lạc quan, phóng khoáng và ham học hỏi" }
      ];
      for (const s of signs) {
        if (month === s.end[0] && day <= s.end[1]) return s;
        if (month === s.end[0] - 1 && day > 22) continue;
      }
      if (month === 12 && day >= 22) return signs[0];
      return signs[month % 12];
    }

    function analyzeNguHanhYear(birthHanh, yearHanh) {
      if (birthHanh === yearHanh) {
        return {
          status: "Bình Hòa (Tương Trợ)",
          desc: `Bản mệnh hành ${birthHanh} gặp năm hành ${yearHanh} tạo thế tương trợ vững vàng, mọi việc ít sóng gió lớn, thuận lợi phát huy thế mạnh sẵn có.`
        };
      }
      if (NGU_HANH_SINH[yearHanh] === birthHanh) {
        return {
          status: "Tương Sinh (Được Nâng Đỡ)",
          desc: `Năm hành ${yearHanh} sinh cho bản mệnh ${birthHanh}, báo hiệu vận khí thuận chiều, dễ gặp cơ hội tốt và được quý nhân trợ lực.`
        };
      }
      if (NGU_HANH_SINH[birthHanh] === yearHanh) {
        return {
          status: "Sinh Xuất (Cống Hiến Tạo Thành Quả)",
          desc: `Bản mệnh ${birthHanh} sinh xuất cho năm hành ${yearHanh}, cho thấy bạn sẽ bỏ khá nhiều tâm sức để xây dựng và chăm lo, nhưng càng cho đi đúng chỗ càng tạo ra giá trị bền lâu.`
        };
      }
      if (NGU_HANH_KHAC[birthHanh] === yearHanh) {
        return {
          status: "Chế Khắc (Chủ Động Vượt Khó)",
          desc: `Bản mệnh ${birthHanh} khắc chế năm hành ${yearHanh}, dù công việc có thử thách đòi hỏi nỗ lực cao nhưng bạn vẫn đủ bản lĩnh làm chủ tình thế nếu giữ sự điềm tĩnh.`
        };
      }
      return {
        status: "Tương Khắc (Cần Cẩn Trọng & Tu Tâm)",
        desc: `Năm hành ${yearHanh} khắc bản mệnh ${birthHanh}, nhắc nhở bạn nên lấy sự cẩn trọng và nhẫn nại làm đầu, tránh vội vàng nóng nảy để biến áp lực thành động lực trưởng thành.`
      };
    }

    function analyzeAnnualFactors(birthChiIdx, currentChiIdx, tuoiMu) {
      const notes = [];

      // Thái Tuế & Tam Hợp
      if (birthChiIdx === currentChiIdx) {
        notes.push("Gặp năm Trực Thái Tuế (năm tuổi): dễ có thay đổi quan trọng, nên giữ tâm bình an, tránh quyết định vội vàng và làm nhiều việc thiện để trợ vận.");
      } else if ((birthChiIdx + 6) % 12 === currentChiIdx) {
        notes.push("Gặp Lục Xung với địa chi năm hiện tại: cần tiết chế cảm xúc, giữ hòa khí trong lời nói và kiểm tra kỹ các kế hoạch quan trọng.");
      } else if (birthChiIdx % 4 === currentChiIdx % 4) {
        notes.push("Đắc thế Tam Hợp với địa chi năm hiện tại: nhân hòa thuận lợi, dễ gặp người đồng hành tốt và cơ hội hanh thông.");
      } else {
        notes.push("Địa chi bình hòa với lưu niên: vận trình ổn định, thành bại chủ yếu nằm ở sự nỗ lực và lựa chọn sáng suốt của chính bạn.");
      }

      // Tam Tai
      let tamTaiYears = [];
      if ([0, 4, 8].includes(birthChiIdx)) tamTaiYears = [6, 7, 8];      // Thân Tý Thìn -> Dần Mão Thìn
      else if ([6, 10, 2].includes(birthChiIdx)) tamTaiYears = [0, 1, 2]; // Dần Ngọ Tuất -> Thân Dậu Tuất
      else if ([3, 7, 11].includes(birthChiIdx)) tamTaiYears = [9, 10, 11]; // Hợi Mão Mùi -> Tỵ Ngọ Mùi
      else tamTaiYears = [3, 4, 5];                                       // Tỵ Dậu Sửu -> Hợi Tý Sửu

      const ttPos = tamTaiYears.indexOf(currentChiIdx);
      if (ttPos === 0) notes.push("Bước vào năm đầu Tam Tai: không nên khởi sự mạo hiểm vượt quá khả năng, tập trung giữ chắc nền tảng hiện có.");
      else if (ttPos === 1) notes.push("Đang ở năm giữa Tam Tai: duy trì công việc đang làm ổn định, tránh thay đổi đột ngột và chú ý chăm sóc sức khỏe.");
      else if (ttPos === 2) notes.push("Năm cuối Tam Tai: khó khăn dần khép lại, vận khí bắt đầu hanh thông hơn vào giai đoạn nửa cuối năm.");

      // Kim Lâu
      const kl = tuoiMu % 9;
      if ([1, 3, 6, 8].includes(kl)) {
        const klMap = { 1: "Kim Lâu Thân", 3: "Kim Lâu Thê", 6: "Kim Lâu Tử", 8: "Kim Lâu Súc" };
        notes.push(`Tuổi mụ ${tuoiMu} chạm hạn ${klMap[kl]}: nếu dự định đại sự như xây nhà hoặc cưới hỏi, nên tham khảo thêm ngày giờ cát lành và giữ tâm thiện hòa.`);
      }

      return notes;
    }

    function getAgeStageAdvice(tuoiMu, topic) {
      if (tuoiMu < 18) {
        return {
          stage: "Tuổi Thiếu Niên (Đang ươm mầm tri thức)",
          text:
            topic === "van_han"
              ? "Ở độ tuổi này, phước lớn nhất là sức khỏe, sự hiếu kính cha mẹ và thói quen học tập tốt. Hãy tránh xa môi trường tiêu cực và nuôi dưỡng tấm lòng lương thiện từ sớm."
              : topic === "tinh_duyen"
              ? "Tình cảm tuổi học trò đẹp nhất ở sự trong sáng, chân thành và cùng nhau tiến bộ trong học tập. Hãy giữ sự cân bằng để tương lai rộng mở."
              : "Sự nghiệp của bạn bắt đầu từ chính nền tảng kiến thức, ngoại ngữ và kỹ năng tự học ngay hôm nay. Đọc nhiều sách hay sẽ mở ra chân trời lớn sau này."
        };
      }
      if (tuoiMu <= 25) {
        return {
          stage: "Tuổi Thanh Niên (Lập thân & Định hướng)",
          text:
            topic === "van_han"
              ? "Độ tuổi giàu sức trẻ và nhiều ngã rẽ mới. Đừng ngại va vấp học hỏi, nhưng luôn giữ lối sống lành mạnh, tránh nóng vội chạy theo lợi ích nhất thời."
              : topic === "tinh_duyen"
              ? "Thời kỳ rực rỡ để thấu hiểu bản thân và tìm người đồng điệu. Hãy ưu tiên chọn người có nhân cách tử tế, biết tôn trọng và cùng bạn trưởng thành."
              : "Giai đoạn vàng để tích lũy trải nghiệm thực tế và rèn một chuyên môn sắc bén. Sự chăm chỉ ở tuổi đôi mươi sẽ tạo đòn bẩy cho cả thập kỷ tiếp theo."
        };
      }
      if (tuoiMu <= 35) {
        return {
          stage: "Tuổi Trưởng Thành (Lập nghiệp & An gia)",
          text:
            topic === "van_han"
              ? "Gánh vác nhiều mục tiêu cùng lúc khiến áp lực đôi khi tăng cao. Hãy giữ nhịp sống điều độ, biết phân bổ sức lực và tích lũy quỹ dự phòng cho gia đình."
              : topic === "tinh_duyen"
              ? "Tình duyên bước vào giai đoạn chín muồi của sự cam kết và xây dựng tổ ấm. Sự thấu hiểu, chia sẻ việc nhà và minh bạch tài chính sẽ giữ gia đạo vững bền."
              : "Thời điểm bứt phá mạnh nhất về chuyên môn, vị thế và thu nhập. Hãy xây dựng uy tín cá nhân vững chắc và mở rộng những mối quan hệ hợp tác đáng tin cậy."
        };
      }
      if (tuoiMu <= 50) {
        return {
          stage: "Tuổi Trung Niên (Vững vàng & Chín muồi)",
          text:
            topic === "van_han"
              ? "Trụ cột của gia đình nên sức khỏe và sự bình tĩnh là tài sản quý nhất. Khám sức khỏe định kỳ, giảm căng thẳng và gieo phúc đức giúp hậu vận hanh thông."
              : topic === "tinh_duyen"
              ? "Qua nhiều năm gắn bó, điều nuôi dưỡng tình cảm bền lâu là sự trân trọng, trò chuyện chân thành và cùng nhau chăm lo cho thế hệ sau."
              : "Độ tuổi phát huy bản lĩnh quản trị, chiều sâu kinh nghiệm và tầm nhìn bền vững. Nên ưu tiên sự an toàn tài chính và truyền lửa cho lớp kế cận."
        };
      }
      if (tuoiMu <= 65) {
        return {
          stage: "Tuổi Tri Thiên Mệnh (Thu hoạch & An hòa)",
          text:
            topic === "van_han"
              ? "Thời điểm sống chậm lại để lắng nghe cơ thể và tận hưởng thành quả lao động. Giữ tâm nhẹ nhàng, tránh ôm đồm chuyện lo toan giúp tinh thần minh mẫn dài lâu."
              : topic === "tinh_duyen"
              ? "Tình nghĩa bạn đời lúc này quý hơn vàng. Sự ân cần sớm hôm và hòa khí giữa các thế hệ trong nhà chính là phúc khí lớn nhất."
              : "Thích hợp chuyển sang vai trò cố vấn, quản lý nhẹ nhàng hoặc đầu tư an toàn. Bảo toàn tài sản và giữ sức khỏe quan trọng hơn việc chạy đua mạo hiểm."
        };
      }
      return {
        stage: "Tuổi Lão Niên (An lạc & Tích đức)",
        text:
          topic === "van_han"
            ? "Phước phần tuổi già nằm ở tâm an lạc, vận động nhẹ nhàng và niềm vui sum vầy bên con cháu. Sống rộng lượng, vui vẻ mỗi ngày là bí quyết kéo dài tuổi thọ."
            : topic === "tinh_duyen"
            ? "Tình thân gia đình và sự bầu bạn tuổi xế chiều vô cùng đáng quý. Những lời dạy bảo dịu dàng của bạn là chỗ dựa tinh thần ấm áp cho con cháu."
            : "Mọi lo toan danh lợi nên buông nhẹ; bạn có thể chia sẻ vốn sống quý giá như một niềm vui tinh thần và an hưởng tuổi già thanh thản."
      };
    }

    // Chọn quẻ Kinh Dịch ổn định theo dữ liệu bản mệnh + năm hiện tại + chủ đề
    function pickHexagram(fullName, day, month, year, currentYear, topic) {
      const clean = stripVietnamese(fullName);
      let nameSum = 0;
      for (let i = 0; i < clean.length; i++) {
        nameSum += clean.charCodeAt(i) * (i + 1);
      }
      const topicWeight = topic === "van_han" ? 3 : topic === "tinh_duyen" ? 7 : 11;
      const seed = (nameSum + day * 13 + month * 31 + year * 7 + currentYear * 5 + topicWeight) % QUE_KINH_DICH.length;
      return QUE_KINH_DICH[seed];
    }

    // Thuật toán Túi Xáo Bài (Shuffle Bag) bảo đảm không lặp truyện
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function drawUniqueStory(topic) {
      const list = STORY_LIBRARY[topic];
      const bagKey = `lacviet_story_bag_${topic}`;
      const lastKey = `lacviet_story_last_${topic}`;

      let bag = null;
      let lastId = null;

      try {
        const savedBag = localStorage.getItem(bagKey);
        if (savedBag) bag = JSON.parse(savedBag);
        lastId = localStorage.getItem(lastKey);
      } catch (e) {
        bag = memoryStoryBags[topic] || null;
        lastId = memoryLastStory[topic] || null;
      }

      if (!Array.isArray(bag) || bag.length === 0) {
        const allIds = list.map((s) => s.id);
        bag = shuffleArray(allIds);
        if (lastId && bag.length > 1 && bag[bag.length - 1] === lastId) {
          // Đổi phần tử sắp rút để tránh trùng liền kề giữa hai chu kỳ
          [bag[0], bag[bag.length - 1]] = [bag[bag.length - 1], bag[0]];
        }
      }

      const drawnId = bag.pop();
      const storyIndex = list.findIndex((s) => s.id === drawnId);
      const story = list[storyIndex] || list[0];

      try {
        localStorage.setItem(bagKey, JSON.stringify(bag));
        localStorage.setItem(lastKey, story.id);
      } catch (e) {
        memoryStoryBags[topic] = bag;
        memoryLastStory[topic] = story.id;
      }

      return {
        story,
        number: storyIndex + 1,
        total: list.length
      };
    }

    /* =========================================================================
       6. XỬ LÝ FORM VÀ HIỂN THỊ KẾT QUẢ LUẬN GIẢI
       ========================================================================= */
    const form = document.getElementById("tuviForm");
    const errorMsg = document.getElementById("errorMsg");
    const loadingBox = document.getElementById("loadingBox");
    const resultSection = document.getElementById("resultSection");

    // Cập nhật giới hạn năm tối đa theo năm hiện hành
    const NOW_YEAR = new Date().getFullYear();
    document.getElementById("birthYear").max = NOW_YEAR;

    function showError(text) {
      errorMsg.textContent = text;
      errorMsg.style.display = "block";
    }

    function clearError() {
      errorMsg.style.display = "none";
      errorMsg.textContent = "";
    }

    function isValidDate(d, m, y) {
      if (!Number.isInteger(d) || !Number.isInteger(m) || !Number.isInteger(y)) return false;
      if (y < 1920 || y > NOW_YEAR || m < 1 || m > 12 || d < 1 || d > 31) return false;
      const dt = new Date(y, m - 1, d);
      return dt.getFullYear() === y && dt.getMonth() === m - 1 && dt.getDate() === d;
    }

    form.addEventListener("submit", function (e) {
      e.preventDefault();
      clearError();

      const fullName = document.getElementById("fullName").value.trim().replace(/\s+/g, " ");
      const day = parseInt(document.getElementById("birthDay").value, 10);
      const month = parseInt(document.getElementById("birthMonth").value, 10);
      const year = parseInt(document.getElementById("birthYear").value, 10);
      const topic = document.querySelector('input[name="topic"]:checked').value;

      if (fullName.length < 2) {
        showError("Xin vui lòng nhập đầy đủ họ và tên của người cần tra cứu.");
        return;
      }

      if (!isValidDate(day, month, year)) {
        showError(`Ngày tháng năm sinh chưa hợp lệ. Vui lòng nhập đúng ngày dương lịch (từ năm 1920 đến ${NOW_YEAR}).`);
        return;
      }

      // Hiệu ứng lập quẻ ngắn gọn, trang nhã
      resultSection.style.display = "none";
      loadingBox.style.display = "block";

      setTimeout(() => {
        renderResult({ fullName, day, month, year, topic });
        loadingBox.style.display = "none";
        resultSection.style.display = "block";
        resultSection.scrollIntoView({ behavior: "smooth", block: "start" });
      }, 550);
    });

    function renderResult({ fullName, day, month, year, topic }) {
      const currentYear = NOW_YEAR;
      const tuoiMu = currentYear - year + 1;

      const birthCC = getCanChi(year);
      const yearCC = getCanChi(currentYear);
      const birthNapAm = getNapAm(year);
      const yearNapAm = getNapAm(currentYear);

      const saoNam = CUU_DIEU_NAM[tuoiMu % 9];
      const saoNu = CUU_DIEU_NU[tuoiMu % 9];

      const lifePath = calcLifePath(day, month, year);
      const lifePathInfo = SO_CHU_DAO_DATA[lifePath] || SO_CHU_DAO_DATA[9];
      const personalYear = calcPersonalYear(day, month, currentYear);
      const personalYearInfo = NAM_CA_NHAN_DATA[personalYear];
      const nameNumber = calcNameNumber(fullName);
      const nameInfo = SO_CHU_DAO_DATA[nameNumber] || SO_CHU_DAO_DATA[1];
      const zodiac = getZodiac(day, month);

      const nguHanhRel = analyzeNguHanhYear(birthNapAm.hanh, yearNapAm.hanh);
      const annualFactors = analyzeAnnualFactors(birthCC.chiIdx, yearCC.chiIdx, tuoiMu);
      const ageAdvice = getAgeStageAdvice(tuoiMu, topic);
      const hex = pickHexagram(fullName, day, month, year, currentYear, topic);
      const { story, number: storyNum, total: storyTotal } = drawUniqueStory(topic);

      const topicMeta = {
        van_han: {
          tag: `Luận Giải Vận Hạn Năm ${yearCC.full} (${currentYear})`,
          storyBadge: "Câu Chuyện Tích Đức Đón Phước",
          focusTitle: `Chi Tiết Vận Hạn & Lưu Niên ${currentYear}`
        },
        tinh_duyen: {
          tag: `Luận Giải Tình Duyên & Gia Đạo Năm ${currentYear}`,
          storyBadge: "Câu Chuyện Gieo Duyên Lành",
          focusTitle: `Chi Tiết Nhân Duyên & Tình Cảm Năm ${currentYear}`
        },
        cong_viec: {
          tag: `Luận Giải Công Việc & Tài Lộc Năm ${currentYear}`,
          storyBadge: "Câu Chuyện Đạo Hành Nghiệp",
          focusTitle: `Chi Tiết Sự Nghiệp & Tài Vận Năm ${currentYear}`
        }
      }[topic];

      // Tổng hợp lời khuyên cụ thể theo từng chủ đề
      const advices = [];
      if (topic === "van_han") {
        advices.push(`Sao chiếu mệnh năm nay — Nam mạng: Sao ${saoNam.name} (${saoNam.type}, ${saoNam.note}); Nữ mạng: Sao ${saoNu.name} (${saoNu.type}, ${saoNu.note}).`);
        advices.push(`Hành trình Năm cá nhân số ${personalYear} (${personalYearInfo.theme}): ưu tiên hành xử chừng mực, giữ tâm sáng và trân trọng sức khỏe.`);
        advices.push(`Bản mệnh ${birthNapAm.name} kết hợp danh tính mang năng lượng số ${nameNumber} (${nameInfo.title}): hãy dùng sự chân thành và việc thiện nhỏ mỗi ngày để hóa giải chướng ngại.`);
      } else if (topic === "tinh_duyen") {
        advices.push(`Cung ${zodiac.name} (nguyên tố ${zodiac.elem}) mang nét ${zodiac.vibe}; kết hợp Nạp âm ${birthNapAm.name} giúp bạn có sức hút rất riêng khi sống thật với cảm xúc.`);
        advices.push(`Năm cá nhân số ${personalYear} (${personalYearInfo.theme}): ${personalYearInfo.tinh_duyen}`);
        advices.push(`Chìa khóa giữ duyên lành: lắng nghe sâu sắc hơn, nói lời dịu dàng và tránh để áp lực bên ngoài ảnh hưởng tới người thương.`);
      } else {
        advices.push(`Năng lượng Họ Tên ứng với số ${nameNumber} (${nameInfo.title}) bổ trợ cho Con số chủ đạo ${lifePath}: phát huy đúng thế mạnh cốt lõi sẽ giúp bạn nổi bật bền vững.`);
        advices.push(`Năm cá nhân số ${personalYear} (${personalYearInfo.theme}): ${personalYearInfo.cong_viec}`);
        advices.push(`Lưu ý tài lộc năm ${yearCC.full}: hành xử minh bạch, giữ trọn chữ tín và luôn duy trì khoản dự phòng an toàn.`);
      }

      const annualListHtml = annualFactors.map((item) => `<li>${escapeHtml(item)}</li>`).join("");
      const adviceListHtml = advices.map((item) => `<li>${escapeHtml(item)}</li>`).join("");

      const dd = String(day).padStart(2, "0");
      const mm = String(month).padStart(2, "0");

      resultSection.innerHTML = `
        <div class="result-header">
          <div class="result-tag">${escapeHtml(topicMeta.tag)}</div>
          <h2 class="result-name">${escapeHtml(fullName)}</h2>
          <div class="result-meta">
            Sinh ngày ${dd}/${mm}/${year} • Tuổi ${birthCC.full} (${tuoiMu} tuổi âm lịch) • Cung ${zodiac.name}
          </div>
        </div>

        <div class="profile-grid">
          <div class="profile-item">
            <div class="profile-label">Bản Mệnh Nạp Âm</div>
            <div class="profile-value">${birthNapAm.name}</div>
            <div class="profile-note">Hành ${birthNapAm.hanh}</div>
          </div>
          <div class="profile-item">
            <div class="profile-label">Số Chủ Đạo</div>
            <div class="profile-value">Số ${lifePath}</div>
            <div class="profile-note">Tên ứng số ${nameNumber}</div>
          </div>
          <div class="profile-item">
            <div class="profile-label">Năm Cá Nhân ${currentYear}</div>
            <div class="profile-value">Số ${personalYear}</div>
            <div class="profile-note">${personalYearInfo.theme}</div>
          </div>
          <div class="profile-item">
            <div class="profile-label">Ngũ Hành Lưu Niên</div>
            <div class="profile-value">${nguHanhRel.status.split(" (")[0]}</div>
            <div class="profile-note">Năm ${yearCC.full} (${yearNapAm.hanh})</div>
          </div>
          <div class="profile-item">
            <div class="profile-label">Sao Chiếu (Nam)</div>
            <div class="profile-value">${saoNam.name}</div>
            <div class="profile-note">${saoNam.type}</div>
          </div>
          <div class="profile-item">
            <div class="profile-label">Sao Chiếu (Nữ)</div>
            <div class="profile-value">${saoNu.name}</div>
            <div class="profile-note">${saoNu.type}</div>
          </div>
        </div>

        <div class="hexagram-box">
          <div class="hex-symbol" aria-hidden="true">${hex.symbol}</div>
          <div>
            <div class="hex-title">
              Quẻ Kinh Dịch: ${hex.name}
              <span class="hex-rating">${hex.rating}</span>
            </div>
            <div class="hex-poem">${hex.poem.replace(/\n/g, "<br />")}</div>
            <div class="hex-meaning"><strong>Lời bàn quẻ:</strong> ${hex[topic]}</div>
          </div>
        </div>

        <div class="reading-block">
          <h3>1. Tổng Quan Căn Mệnh & Khí Chất</h3>
          <p>
            Người tuổi <strong>${birthCC.full}</strong> mang nạp âm <strong>${birthNapAm.name}</strong>, có khí chất nền tảng là ${birthNapAm.trait}.
            Kết hợp cùng Thần Số Học <strong>Con số chủ đạo ${lifePath} — ${lifePathInfo.title}</strong> và cung <strong>${zodiac.name}</strong> (${zodiac.vibe}),
            bạn sở hữu nội lực riêng biệt giúp định hình rõ con đường trưởng thành.
          </p>
          <p>
            <strong>Độ tuổi hiện tại — ${ageAdvice.stage}:</strong> ${ageAdvice.text}
          </p>
        </div>

        <div class="reading-block">
          <h3>2. ${escapeHtml(topicMeta.focusTitle)}</h3>
          <p>${nguHanhRel.desc}</p>
          <p><strong>Luận theo Thần Số Học bản mệnh:</strong> ${lifePathInfo[topic]}</p>
          <p><strong>Vận khí Năm cá nhân số ${personalYear} (${currentYear}):</strong> ${personalYearInfo[topic]}</p>
        </div>

        <div class="reading-block">
          <h3>3. Yếu Tố Tử Vi Lưu Niên & Lời Khuyên Cải Vận</h3>
          <ul class="advice-list">
            ${annualListHtml}
            ${adviceListHtml}
          </ul>
        </div>

        <aside class="story-box" aria-label="Câu chuyện chiêm nghiệm">
          <div class="story-header">
            <span class="story-badge">✦ ${escapeHtml(topicMeta.storyBadge)}</span>
            <span class="story-index">Truyện số ${storyNum}/${storyTotal}</span>
          </div>
          <h4 class="story-title">${escapeHtml(story.title)}</h4>
          <p class="story-body">${escapeHtml(story.body)}</p>
          <div class="story-moral">“${escapeHtml(story.moral)}”</div>
        </aside>
      `;
    }
  </script>
</body>
</html
