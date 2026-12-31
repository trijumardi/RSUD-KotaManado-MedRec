<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#fbf8f0">
  <title>Registrasi Pasien — Medika</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #172b4d;
      --muted: #718198;
      --line: #e4eaf1;
      --gold: #bd8a24;
      --gold-dark: #9c6c12;
      --wash: #f4f7fb;
      --mint: #e9f8f3;
      --shadow: 0 18px 55px rgb(26 55 95 / 8%);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    body {
      min-width: 320px;
      min-height: 100vh;
      margin: 0;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 86% 4%, rgb(249 235 198 / 58%), transparent 32rem),
        var(--wash);
    }

    button, input, select, textarea { font: inherit; }

    .topbar {
      height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 clamp(20px, 6vw, 88px);
      background: rgb(255 255 255 / 88%);
      border-bottom: 1px solid rgb(228 234 241 / 75%);
    }

    .brand { display: flex; align-items: center; gap: 11px; font-size: 18px; font-weight: 750; letter-spacing: -.5px; }
    .brand-mark {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      color: white;
      border-radius: 12px;
      background: linear-gradient(145deg, #dfb650, #a97617);
      box-shadow: 0 5px 13px rgb(189 138 36 / 24%);
    }
    .brand-mark svg { width: 22px; height: 22px; }
    .secure-note { display: flex; align-items: center; gap: 8px; color: var(--muted); font-size: 13px; }
    .secure-note svg { width: 16px; height: 16px; color: #43a787; }

    .app-shell { display: grid; grid-template-columns: 220px minmax(0, 1fr); gap: 28px; max-width: 1500px; margin: 0 auto; padding: 32px clamp(18px, 4vw, 56px) 60px; align-items: start; }
    .sidebar { position: sticky; top: 24px; padding: 18px 12px; background: #fff; border: 1px solid #e8edf3; border-radius: 16px; box-shadow: var(--shadow); }
    .sidebar-label { margin: 2px 10px 12px; color: #99a3b1; font-size: 10px; font-weight: 800; letter-spacing: 1.2px; text-transform: uppercase; }
    .side-nav { display: grid; gap: 5px; }
    .nav-link { display: flex; min-height: 46px; align-items: center; gap: 12px; padding: 0 11px; color: #68778b; border-radius: 10px; text-decoration: none; font-size: 12px; font-weight: 650; transition: background .15s, color .15s; }
    .nav-link:hover { color: var(--gold-dark); background: #fcf8ed; }
    .nav-link.active { color: #795b1e; background: #fbf3df; }
    .nav-link:focus-visible { outline: 3px solid #e8cf90; outline-offset: 2px; }
    .nav-link svg { width: 19px; height: 19px; flex: 0 0 auto; }
    main { min-width: 0; width: 100%; margin: 0; }
    .dashboard-section { margin-bottom: 25px; padding: 25px 27px; color: #fff; border-radius: 17px; background: linear-gradient(115deg, #9c6c12, #c99a38 72%, #d7b45d); box-shadow: 0 14px 30px rgb(156 108 18 / 15%); }
    .dashboard-section .eyebrow { color: #f7e9c6; }
    .dashboard-section h2 { margin: 0; font-size: 21px; letter-spacing: -.5px; }
    .dashboard-section p { margin: 7px 0 0; color: rgb(255 255 255 / 82%); font-size: 12px; }
    .dashboard-stats { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; margin-top: 21px; }
    .dashboard-stat { padding: 13px 15px; border: 1px solid rgb(255 255 255 / 20%); border-radius: 11px; background: rgb(255 255 255 / 12%); }
    .dashboard-stat span { display: block; color: rgb(255 255 255 / 78%); font-size: 10px; }
    .dashboard-stat strong { display: block; margin-top: 5px; font-size: 20px; }
    .intro { margin-bottom: 25px; }
    .eyebrow { margin: 0 0 10px; color: var(--gold-dark); font-size: 11px; font-weight: 800; letter-spacing: 1.5px; text-transform: uppercase; }
    h1 { margin: 0; font-size: clamp(27px, 4vw, 36px); letter-spacing: -1.3px; line-height: 1.2; }
    .intro-copy { margin: 10px 0 0; color: var(--muted); font-size: 15px; line-height: 1.6; }

    .form-card { overflow: hidden; background: white; border: 1px solid #e8edf3; border-radius: 18px; box-shadow: var(--shadow); }
    .form-heading { display: flex; align-items: center; gap: 13px; padding: 24px 30px 21px; border-bottom: 1px solid var(--line); }
    .heading-icon { display: grid; width: 42px; height: 42px; flex: 0 0 auto; place-items: center; color: var(--gold-dark); border-radius: 13px; background: #fbf3df; }
    .heading-icon svg { width: 21px; height: 21px; }
    .form-heading h2 { margin: 0; font-size: 16px; letter-spacing: -.2px; }
    .form-heading p { margin: 4px 0 0; color: var(--muted); font-size: 13px; }
    form { padding: 26px 30px 30px; }
    .section-title { display: flex; align-items: center; gap: 10px; margin: 0 0 19px; font-size: 14px; font-weight: 750; }
    .section-title::before { width: 3px; height: 17px; content: ""; border-radius: 4px; background: var(--gold); }
    .field-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 19px 22px; }
    .field { min-width: 0; }
    .field.full { grid-column: 1 / -1; }
    label, .field-label { display: block; margin-bottom: 8px; color: #34445c; font-size: 12px; font-weight: 700; }
    .required { color: #e35d68; }
    input, select, textarea {
      width: 100%;
      min-height: 46px;
      padding: 11px 13px;
      color: var(--ink);
      border: 1px solid #dfe6ee;
      border-radius: 9px;
      outline: none;
      background: #fff;
      transition: border-color .15s, box-shadow .15s;
    }
    input::placeholder, textarea::placeholder { color: #a4afbd; }
    input:focus, select:focus, textarea:focus { border-color: #d7b25c; box-shadow: 0 0 0 3px rgb(189 138 36 / 13%); }
    input[readonly] { color: #795b1e; background: #fcf8ed; cursor: default; }
    textarea { min-height: 88px; resize: vertical; }
    .control-with-icon { position: relative; }
    .control-with-icon input { padding-right: 43px; }
    .control-with-icon svg { position: absolute; top: 14px; right: 14px; width: 18px; height: 18px; color: #7b8ba1; pointer-events: none; }
    .helper { margin: 6px 0 0; color: #8492a5; font-size: 11px; }
    .divider { height: 1px; margin: 27px 0 24px; background: var(--line); }
    .age-pill { display: inline-flex; align-items: center; gap: 7px; margin-top: 7px; padding: 5px 9px; color: #248367; border-radius: 999px; background: var(--mint); font-size: 11px; font-weight: 650; }
    .age-pill svg { width: 13px; height: 13px; }
    .actions { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-top: 27px; padding-top: 23px; border-top: 1px solid var(--line); }
    .privacy { display: flex; align-items: center; gap: 8px; color: #8592a3; font-size: 11px; line-height: 1.5; }
    .privacy svg { width: 16px; height: 16px; flex: 0 0 auto; color: #42a181; }
    .submit-button {
      display: inline-flex;
      min-height: 46px;
      align-items: center;
      justify-content: center;
      gap: 9px;
      padding: 0 20px;
      color: #fff;
      border: 0;
      border-radius: 9px;
      background: var(--gold);
      box-shadow: 0 5px 12px rgb(189 138 36 / 22%);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: background .15s, transform .15s;
    }
    .submit-button:hover { background: var(--gold-dark); transform: translateY(-1px); }
    .submit-button:focus-visible { outline: 3px solid #e8cf90; outline-offset: 3px; }
    .submit-button svg { width: 17px; height: 17px; }
    .action-buttons { display: flex; align-items: center; gap: 10px; }
    .dashboard-button { display: inline-flex; min-height: 46px; align-items: center; justify-content: center; gap: 8px; padding: 0 16px; color: #795b1e; border: 1px solid #ead8aa; border-radius: 9px; background: #fffaf0; text-decoration: none; font-size: 13px; font-weight: 700; transition: background .15s, border-color .15s; }
    .dashboard-button:hover { border-color: #d7b25c; background: #fbf3df; }
    .dashboard-button:focus-visible { outline: 3px solid #e8cf90; outline-offset: 3px; }
    .dashboard-button svg { width: 17px; height: 17px; }
    .notice { display: none; margin: 0 30px 24px; padding: 12px 14px; color: #216b54; border: 1px solid #c7eadc; border-radius: 9px; background: #effaf5; font-size: 13px; }
    .notice.visible { display: block; }
    .data-section { margin-top: 26px; padding: 25px 27px 27px; background: #fff; border: 1px solid #e8edf3; border-radius: 16px; box-shadow: var(--shadow); }
    .data-heading { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; margin-bottom: 18px; }
    .data-heading h2 { margin: 0; font-size: 17px; letter-spacing: -.3px; }
    .data-heading p { margin: 6px 0 0; color: var(--muted); font-size: 12px; }
    .count-badge { flex: 0 0 auto; padding: 6px 10px; color: #795b1e; border-radius: 999px; background: #fbf3df; font-size: 11px; font-weight: 700; }
    .table-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 10px; }
    table { width: 100%; border-collapse: collapse; text-align: left; }
    th, td { padding: 12px 13px; border-bottom: 1px solid var(--line); font-size: 12px; white-space: nowrap; }
    th { color: #68778b; background: #f8fafc; font-size: 10px; font-weight: 750; letter-spacing: .45px; text-transform: uppercase; }
    tbody tr:last-child td { border-bottom: 0; }
    td { color: #34445c; }
    .empty-row td { padding: 22px 13px; color: #8a97a8; text-align: center; white-space: normal; }
    .clinic-name { color: #795b1e; font-weight: 700; }
    .pharmacy-message { display: flex; align-items: flex-start; gap: 14px; padding: 17px; border: 1px solid #f0e5c8; border-radius: 11px; background: #fffcf5; }
    .pharmacy-message svg { width: 24px; height: 24px; flex: 0 0 auto; color: var(--gold-dark); }
    .pharmacy-message strong { display: block; font-size: 13px; }
    .pharmacy-message p { margin: 5px 0 0; color: var(--muted); font-size: 12px; line-height: 1.5; }

    @media (max-width: 900px) {
      .app-shell { grid-template-columns: 1fr; gap: 18px; padding: 20px 18px 44px; }
      .sidebar { position: static; padding: 12px; }
      .sidebar-label { display: none; }
      .side-nav { display: flex; overflow-x: auto; gap: 6px; }
      .nav-link { min-width: max-content; }
      main { width: 100%; }
    }

    @media (max-width: 600px) {
      .topbar { height: 66px; padding-inline: 18px; }
      .secure-note { font-size: 0; }
      .secure-note svg { width: 19px; height: 19px; }
      .app-shell { padding: 14px 12px 36px; }
      .nav-link { min-height: 42px; gap: 8px; padding-inline: 9px; font-size: 11px; }
      .nav-link svg { width: 17px; height: 17px; }
      .dashboard-section { padding: 21px 18px; }
      .dashboard-stats { gap: 8px; }
      .dashboard-stat { padding: 11px 9px; }
      .dashboard-stat span { font-size: 9px; }
      .dashboard-stat strong { font-size: 17px; }
      .form-heading { padding: 20px 19px 18px; }
      form { padding: 22px 19px 22px; }
      .field-grid { grid-template-columns: 1fr; gap: 16px; }
      .field.full { grid-column: auto; }
      .divider { margin: 22px 0; }
      .actions { align-items: stretch; flex-direction: column-reverse; }
      .action-buttons { display: grid; grid-template-columns: 1fr 1.4fr; }
      .action-buttons > * { width: 100%; }
      .notice { margin-inline: 19px; }
      .data-section { padding: 20px 16px; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none"><path d="M12 5v14M5 12h14" stroke="currentColor" stroke-width="2.8" stroke-linecap="round"/></svg>
      </span>
      <span>medika<span style="color:#bd8a24">.</span></span>
    </div>
    <div class="secure-note">
      <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M12 3 5 6v5c0 4.7 2.9 8.1 7 10 4.1-1.9 7-5.3 7-10V6l-7-3Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/><path d="m9 12 2 2 4-4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
      Data Anda terlindungi
    </div>
  </header>

  <div class="app-shell">
    <aside class="sidebar" aria-label="Navigasi utama">
      <p class="sidebar-label">Menu utama</p>
      <nav class="side-nav">
        <a class="nav-link active" href="#dashboard" aria-current="page">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="3.5" y="3.5" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="13.5" y="3.5" width="7" height="4" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="13.5" y="10.5" width="7" height="10" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="3.5" y="13.5" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.7"/></svg>
          <span>Dashboard</span>
        </a>
        <a class="nav-link" href="#patients-title">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M7 3.5h7l4 4V20a1.5 1.5 0 0 1-1.5 1.5h-9A1.5 1.5 0 0 1 6 20V5a1.5 1.5 0 0 1 1-1.5Z" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/><path d="M14 3.8V8h4M9 12h6m-6 3.5h6" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/><path d="M12 10v4m-2-2h4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
          <span>Rekam Medis</span>
        </a>
        <a class="nav-link" href="#patient-form">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><circle cx="9" cy="8" r="3.2" stroke="currentColor" stroke-width="1.7"/><path d="M3.5 20v-1.2A5.3 5.3 0 0 1 8.8 13h.4a5.3 5.3 0 0 1 5.3 5.3V20m4-10v6m-3-3h6" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
          <span>Pendaftaran</span>
        </a>
        <a class="nav-link" href="#clinics-title">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M3.5 20.5h17M5 20V8l7-4 7 4v12.5M9 20v-5h6v5M9 9.5h.01M15 9.5h.01" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8.5v4m-2-2h4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
          <span>Rawat Jalan</span>
        </a>
        <a class="nav-link" href="#pharmacy">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="m8.2 4.5 11.3 11.3a3.5 3.5 0 0 1-5 5L3.2 9.5a3.5 3.5 0 0 1 5-5Z" stroke="currentColor" stroke-width="1.7"/><path d="m8.2 4.5-5 5m9.2 1.8-5 5" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/><path d="m15.4 15.2 2.5 2.5" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
          <span>Apotek</span>
        </a>
      </nav>
    </aside>
    <main>
    <section class="dashboard-section" id="dashboard" aria-labelledby="dashboard-title">
      <p class="eyebrow">Ringkasan klinik</p>
      <h2 id="dashboard-title">Dashboard</h2>
      <p>Ringkasan data pendaftaran dan layanan klinik.</p>
      <div class="dashboard-stats">
        <div class="dashboard-stat"><span>Total Pasien Terdaftar</span><strong id="dashboard-patient-count">0</strong></div>
        <div class="dashboard-stat"><span>Poliklinik Tersedia</span><strong>5</strong></div>
        <div class="dashboard-stat"><span>Status Layanan</span><strong>Aktif</strong></div>
      </div>
    </section>
    <div class="intro">
      <p class="eyebrow">Pendaftaran pasien</p>
      <h1>Data Pasien</h1>
      <p class="intro-copy">Lengkapi informasi pasien untuk memulai pendaftaran. Kolom bertanda <span class="required">*</span> wajib diisi.</p>
    </div>

    <section class="form-card" aria-labelledby="form-title">
      <div class="form-heading">
        <span class="heading-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none"><circle cx="9" cy="8" r="3.3" stroke="currentColor" stroke-width="1.7"/><path d="M3.5 20v-1.3A5.2 5.2 0 0 1 8.7 13h.6a5.2 5.2 0 0 1 5.2 5.2V20M16 5.2a3.3 3.3 0 0 1 0 6.4m1.3 2.1a5.2 5.2 0 0 1 3.2 4.8V20" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
        </span>
        <div>
          <h2 id="form-title">Informasi pasien</h2>
          <p>Masukkan data sesuai identitas resmi pasien.</p>
        </div>
      </div>

      <form id="patient-form">
        <h3 class="section-title">Identitas Pasien</h3>
        <div class="field-grid">
          <div class="field full">
            <label for="full-name">Nama lengkap <span class="required">*</span></label>
            <input id="full-name" name="fullName" type="text" placeholder="Contoh: Ahmad Pratama" autocomplete="name" required>
          </div>
          <div class="field">
            <label for="nik">NIK <span class="required">*</span></label>
            <input id="nik" name="nik" type="text" inputmode="numeric" pattern="[0-9]{16}" minlength="16" maxlength="16" placeholder="16 digit NIK" autocomplete="off" required>
            <p class="helper">Masukkan 16 digit Nomor Induk Kependudukan.</p>
          </div>
          <div class="field">
            <label for="gender">Jenis kelamin <span class="required">*</span></label>
            <select id="gender" name="gender" required>
              <option value="" selected disabled>Pilih jenis kelamin</option>
              <option value="Laki-laki">Laki-laki</option>
              <option value="Perempuan">Perempuan</option>
              <option value="Lainnya">Lainnya</option>
            </select>
          </div>
          <div class="field">
            <label for="clinic">Poliklinik <span class="required">*</span></label>
            <select id="clinic" name="clinic" required>
              <option value="" selected disabled>Pilih poliklinik</option>
              <option value="Poli Umum">Poli Umum</option>
              <option value="Poli Gigi">Poli Gigi</option>
              <option value="Poli Anak">Poli Anak</option>
              <option value="Poli Penyakit Dalam">Poli Penyakit Dalam</option>
              <option value="Poli Kebidanan &amp; Kandungan">Poli Kebidanan &amp; Kandungan</option>
            </select>
          </div>
          <div class="field">
            <label for="birth-date">Tanggal lahir <span class="required">*</span></label>
            <div class="control-with-icon">
              <input id="birth-date" name="birthDate" type="date" autocomplete="bday" required>
              <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="3.5" y="5" width="17" height="16" rx="2" stroke="currentColor" stroke-width="1.7"/><path d="M7.5 3v4M16.5 3v4M4 9.5h16" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
            </div>
          </div>
          <div class="field">
            <label for="age">Umur</label>
            <input id="age" name="age" type="text" placeholder="Terisi otomatis" readonly aria-live="polite">
            <span class="age-pill" id="age-detail" hidden>
              <svg viewBox="0 0 16 16" fill="none" aria-hidden="true"><circle cx="8" cy="8" r="6" stroke="currentColor" stroke-width="1.5"/><path d="m5.2 8.1 1.8 1.8 3.8-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
              Dihitung dari tanggal lahir
            </span>
          </div>
          <div class="field full">
            <label for="address">Alamat lengkap <span class="required">*</span></label>
            <textarea id="address" name="address" placeholder="Nama jalan, nomor rumah, kelurahan, kecamatan, kota" autocomplete="street-address" required></textarea>
          </div>
        </div>

        <div class="divider"></div>
        <h3 class="section-title">Informasi Kontak</h3>
        <div class="field-grid">
          <div class="field">
            <label for="phone">Nomor telepon <span class="required">*</span></label>
            <input id="phone" name="phone" type="tel" inputmode="tel" placeholder="Contoh: 0812 3456 7890" autocomplete="tel" required>
          </div>
          <div class="field">
            <label for="email">Email</label>
            <input id="email" name="email" type="email" placeholder="nama@email.com" autocomplete="email">
          </div>
        </div>

        <div class="actions">
          <div class="privacy">
            <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="5" y="10" width="14" height="11" rx="2" stroke="currentColor" stroke-width="1.8"/><path d="M8 10V7a4 4 0 0 1 8 0v3m-4 4v3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
            Informasi pasien dijaga kerahasiaannya.
          </div>
          <div class="action-buttons">
            <a class="dashboard-button" href="#dashboard">
              <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="3.5" y="3.5" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="13.5" y="3.5" width="7" height="4" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="13.5" y="10.5" width="7" height="10" rx="1.5" stroke="currentColor" stroke-width="1.7"/><rect x="3.5" y="13.5" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.7"/></svg>
              Dashboard
            </a>
            <button class="submit-button" type="submit">
              Simpan Data Pasien
              <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </button>
          </div>
        </div>
      </form>
      <div class="notice" id="success-notice" role="status" aria-live="polite"></div>
    </section>

    <section class="data-section" aria-labelledby="patients-title">
      <div class="data-heading">
        <div>
          <h2 id="patients-title">Data Pasien</h2>
          <p>Pasien yang ditambahkan melalui formulir ini.</p>
        </div>
        <span class="count-badge" id="patient-count">0 pasien</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Nama Pasien</th>
              <th>NIK</th>
              <th>Jenis Kelamin</th>
              <th>Tanggal Lahir</th>
              <th>Umur</th>
              <th>Alamat</th>
              <th>Telepon</th>
              <th>Email</th>
              <th>Poliklinik</th>
            </tr>
          </thead>
          <tbody id="patient-rows">
            <tr class="empty-row" id="empty-patients"><td colspan="9">Belum ada data pasien. Isi formulir di atas untuk menambahkan pasien.</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <section class="data-section" aria-labelledby="clinics-title">
      <div class="data-heading">
        <div>
          <h2 id="clinics-title">Daftar Poliklinik</h2>
          <p>Poliklinik yang tersedia untuk pendaftaran pasien.</p>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Poliklinik</th>
              <th>Layanan</th>
              <th>Jam Pelayanan</th>
            </tr>
          </thead>
          <tbody>
            <tr><td class="clinic-name">Poli Umum</td><td>Konsultasi kesehatan umum</td><td>Senin–Sabtu, 08.00–14.00</td></tr>
            <tr><td class="clinic-name">Poli Gigi</td><td>Pemeriksaan dan perawatan gigi</td><td>Senin–Jumat, 08.00–13.00</td></tr>
            <tr><td class="clinic-name">Poli Anak</td><td>Kesehatan dan tumbuh kembang anak</td><td>Senin–Jumat, 09.00–14.00</td></tr>
            <tr><td class="clinic-name">Poli Penyakit Dalam</td><td>Konsultasi penyakit dewasa</td><td>Senin–Jumat, 09.00–15.00</td></tr>
            <tr><td class="clinic-name">Poli Kebidanan &amp; Kandungan</td><td>Kesehatan ibu dan kandungan</td><td>Senin–Sabtu, 08.00–13.00</td></tr>
          </tbody>
        </table>
      </div>
    </section>
    <section class="data-section" id="pharmacy" aria-labelledby="pharmacy-title">
      <div class="data-heading">
        <div>
          <h2 id="pharmacy-title">Apotek</h2>
          <p>Informasi layanan farmasi klinik.</p>
        </div>
      </div>
      <div class="pharmacy-message">
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="m8.2 4.5 11.3 11.3a3.5 3.5 0 0 1-5 5L3.2 9.5a3.5 3.5 0 0 1 5-5Z" stroke="currentColor" stroke-width="1.7"/><path d="m8.2 4.5-5 5m9.2 1.8-5 5" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
        <div><strong>Layanan Apotek</strong><p>Menu apotek siap digunakan sebagai pintasan ke layanan farmasi. Pengelolaan resep dan persediaan obat belum terhubung pada halaman ini.</p></div>
      </div>
    </section>
  </main>
  </div>

  <script>
    const birthDateInput = document.querySelector("#birth-date");
    const ageInput = document.querySelector("#age");
    const ageDetail = document.querySelector("#age-detail");
    const form = document.querySelector("#patient-form");
    const notice = document.querySelector("#success-notice");
    const patientRows = document.querySelector("#patient-rows");
    const patientCount = document.querySelector("#patient-count");
    const dashboardPatientCount = document.querySelector("#dashboard-patient-count");
    const navLinks = document.querySelectorAll(".nav-link");

    const today = new Date();
    const localToday = new Date(today.getFullYear(), today.getMonth(), today.getDate());
    birthDateInput.max = [
      localToday.getFullYear(),
      String(localToday.getMonth() + 1).padStart(2, "0"),
      String(localToday.getDate()).padStart(2, "0")
    ].join("-");

    function calculateAge(value) {
      if (!value) return null;
      const [year, month, day] = value.split("-").map(Number);
      const birth = new Date(year, month - 1, day);
      if (
        birth.getFullYear() !== year ||
        birth.getMonth() !== month - 1 ||
        birth.getDate() !== day ||
        birth > localToday
      ) return null;

      let years = localToday.getFullYear() - year;
      let months = localToday.getMonth() - (month - 1);
      let days = localToday.getDate() - day;

      if (days < 0) {
        months -= 1;
        const previousMonthDays = new Date(localToday.getFullYear(), localToday.getMonth(), 0).getDate();
        days += previousMonthDays;
      }
      if (months < 0) {
        years -= 1;
        months += 12;
      }
      return { years, months, days };
    }

    function updateAge() {
      const age = calculateAge(birthDateInput.value);
      if (!birthDateInput.value) {
        ageInput.value = "";
        ageDetail.hidden = true;
        birthDateInput.setCustomValidity("");
        return;
      }
      if (!age) {
        ageInput.value = "";
        ageDetail.hidden = true;
        birthDateInput.setCustomValidity("Tanggal lahir tidak boleh melebihi hari ini.");
        return;
      }

      birthDateInput.setCustomValidity("");
      ageInput.value = `${age.years} tahun`;
      ageDetail.hidden = false;
      ageDetail.setAttribute("aria-label", `${age.years} tahun, ${age.months} bulan, ${age.days} hari`);
      ageInput.title = `${age.years} tahun, ${age.months} bulan, ${age.days} hari`;
    }

    function addPatientRow(patient) {
      patientRows.querySelector("#empty-patients")?.remove();
      const row = document.createElement("tr");
      const cells = [
        patient.name,
        patient.nik,
        patient.gender,
        patient.birthDate,
        patient.age,
        patient.address,
        patient.phone,
        patient.email || "—",
        patient.clinic
      ];
      for (const value of cells) {
        const cell = document.createElement("td");
        cell.textContent = value;
        row.append(cell);
      }
      patientRows.append(row);
      const total = patientRows.querySelectorAll("tr").length;
      patientCount.textContent = `${total} pasien`;
      dashboardPatientCount.textContent = total;
    }

    birthDateInput.addEventListener("input", updateAge);
    birthDateInput.addEventListener("change", updateAge);
    navLinks.forEach((link) => {
      link.addEventListener("click", () => {
        navLinks.forEach((item) => {
          item.classList.remove("active");
          item.removeAttribute("aria-current");
        });
        link.classList.add("active");
        link.setAttribute("aria-current", "page");
      });
    });
    form.addEventListener("submit", (event) => {
      event.preventDefault();
      updateAge();
      if (!form.reportValidity()) return;

      const formData = new FormData(form);
      const patientName = formData.get("fullName").trim();
      addPatientRow({
        name: patientName,
        nik: formData.get("nik"),
        gender: formData.get("gender"),
        birthDate: new Date(`${formData.get("birthDate")}T00:00:00`).toLocaleDateString("id-ID"),
        age: ageInput.value,
        address: formData.get("address").trim(),
        phone: formData.get("phone"),
        email: formData.get("email").trim(),
        clinic: formData.get("clinic")
      });
      notice.textContent = `Data pasien ${patientName} berhasil ditambahkan ke tabel.`;
      notice.classList.add("visible");
      form.reset();
      updateAge();
    });
  </script>
</body>
</html>
