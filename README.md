<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AOSB İtfaiye Dijital Komuta</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --bg-dark: #090b0e;
            --panel-bg: rgba(15, 18, 24, 0.88);
            --card-bg: rgba(24, 28, 36, 0.92);
            --border: rgba(255, 255, 255, 0.1);
            --accent: #dc2626;
            --accent-hover: #b91c1c;
            --text: #f3f4f6;
            --muted: #9ca3af;
        }

        * { box-sizing: border-box; }

        html, body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            background-color: var(--bg-dark);
            color: var(--text);
            font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        /* Profesyonel SVG İtfaiye / Komuta Arka Planı */
        body {
            background-image:
                radial-gradient(circle at 50% 0%, rgba(220, 38, 38, 0.22), transparent 55%),
                linear-gradient(180deg, rgba(9, 11, 14, 0.78) 0%, rgba(9, 11, 14, 0.94) 100%),
                url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 900'%3E%3Cdefs%3E%3ClinearGradient id='g1' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%23280d10'/%3E%3Cstop offset='100%25' stop-color='%230b0d11'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='1440' height='900' fill='url(%23g1)'/%3E%3Cg opacity='0.14' stroke='%23ef4444' fill='none'%3E%3Ccircle cx='720' cy='450' r='310' stroke-width='1.5'/%3E%3Ccircle cx='720' cy='450' r='215' stroke-dasharray='8 8'/%3E%3Cpath d='M720 110 L720 790 M380 450 L1060 450'/%3E%3C/g%3E%3Cg opacity='0.22' fill='%23181c24'%3E%3Cpath d='M0 720 L320 720 L360 660 L560 660 L590 610 L860 610 L895 675 L1440 675 L1440 900 L0 900 Z'/%3E%3Crect x='140' y='645' width='175' height='75' rx='8'/%3E%3Crect x='185' y='615' width='85' height='34' rx='5'/%3E%3C/g%3E%3C/svg%3E");
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            justify-content: center;
        }

        .master-panel {
            width: 100%;
            max-width: 820px;
            min-height: 100vh;
            background: var(--panel-bg);
            border-left: 1px solid var(--border);
            border-right: 1px solid var(--border);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(12px);
            display: flex;
            flex-direction: column;
        }

        .status-bar {
            background: linear-gradient(90deg, #991b1b, #dc2626, #991b1b);
            color: #fff;
            padding: 8px 14px;
            font-size: 12px;
            text-align: center;
            font-weight: 600;
            letter-spacing: 0.4px;
        }

        .commander-header {
            padding: 32px 20px 26px;
            text-align: center;
            border-bottom: 1px solid var(--border);
            background: rgba(255, 255, 255, 0.02);
        }

        .brand-badge {
            width: 66px;
            height: 66px;
            margin: 0 auto 14px;
            border-radius: 18px;
            background: rgba(220, 38, 38, 0.16);
            border: 1px solid rgba(239, 68, 68, 0.45);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #f87171;
            font-size: 30px;
            box-shadow: 0 0 28px rgba(220, 38, 38, 0.25);
        }

        .commander-header h1 {
            margin: 0;
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
        }

        .commander-sub {
            margin-top: 6px;
            font-size: 13px;
            color: var(--muted);
        }

        .search-container {
            padding: 18px 24px;
            position: sticky;
            top: 0;
            z-index: 100;
            background: rgba(12, 15, 20, 0.94);
            border-bottom: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .search-box {
            position: relative;
            display: flex;
            align-items: center;
        }

        .search-box i {
            position: absolute;
            left: 16px;
            color: #f87171;
            font-size: 16px;
        }

        #arama {
            width: 100%;
            padding: 14px 16px 14px 46px;
            background: #141820;
            border: 1px solid #2d3544;
            border-radius: 10px;
            color: #fff;
            font-size: 15px;
            outline: none;
            transition: border-color 0.2s, box-shadow 0.2s;
        }

        #arama:focus {
            border-color: #ef4444;
            box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.18);
        }

        .toolbar-row {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-wa {
            flex: 1;
            min-width: 240px;
            padding: 12px 16px;
            border: none;
            border-radius: 10px;
            color: #fff;
            font-weight: 600;
            font-size: 13px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: #16a34a;
            transition: background 0.2s;
        }

        .btn-wa:hover { background: #15803d; }

        .btn-tool {
            padding: 12px 15px;
            border: 1px solid #2d3544;
            border-radius: 10px;
            color: #e5e7eb;
            font-weight: 600;
            font-size: 13px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #1a202c;
            transition: background 0.2s;
        }

        .btn-tool:hover { background: #242c3b; }

        .wa-panel {
            display: none;
            background: #131720;
            border: 1px solid rgba(34, 197, 94, 0.45);
            border-radius: 12px;
            padding: 16px;
            margin: 16px 24px 0;
        }

        .wa-panel.open { display: block; }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
            gap: 10px;
            margin-bottom: 12px;
        }

        .form-grid input, .form-grid select {
            padding: 11px 12px;
            background: #0d1017;
            border: 1px solid #2d3544;
            border-radius: 8px;
            color: #fff;
            font-size: 14px;
        }

        .results-area {
            padding: 20px 24px 36px;
            flex-grow: 1;
        }

        .firma-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-left: 4px solid var(--accent);
            margin-bottom: 14px;
            padding: 18px 20px;
            border-radius: 12px;
        }

        .firma-name {
            color: #fff;
            font-size: 17px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .firma-info {
            color: #cbd5e1;
            font-size: 13.5px;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .firma-info i { color: #f87171; width: 18px; }

        .action-row {
            display: flex;
            gap: 10px;
            margin-top: 14px;
            flex-wrap: wrap;
        }

        .btn {
            flex: 1;
            min-width: 120px;
            padding: 12px 14px;
            border: none;
            border-radius: 9px;
            color: #fff;
            font-weight: 600;
            text-decoration: none;
            text-align: center;
            font-size: 13px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            cursor: pointer;
            transition: filter 0.2s;
        }

        .btn:hover { filter: brightness(1.08); }
        .btn-call { background: #15803d; }
        .btn-map { background: #1d4ed8; }
        .btn-loc-add { background: #b45309; }

        #loading { color: #f87171; text-align: center; padding: 40px; font-weight: 600; }

        #toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 9999;
            background: #111827;
            color: #fff;
            border: 1px solid #ef4444;
            padding: 12px 18px;
            border-radius: 10px;
            display: none;
            font-size: 13px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
        }
    </style>
</head>
<body>

<div class="master-panel">
    <div class="status-bar">
        <i class="fas fa-satellite-dish"></i> AOSB ACİL DURUM İHBAR HATTI: 0322 3943946 &bull; VARDİYA AMİRİ: MURAT ORTAÇ
    </div>

    <div class="commander-header">
        <div class="brand-badge"><i class="fas fa-fire-extinguisher"></i></div>
        <h1>AOSB Firmalar Ekranı</h1>
        <div class="commander-sub">Hızlı arama, arama/konum erişimi ve otomatik GPS konum kaydı</div>
    </div>

    <div class="search-container">
        <div class="search-box">
            <i class="fas fa-search"></i>
            <input type="text" id="arama" oninput="aramaYap()" placeholder="Firma adı, adres, vardiya veya personel ara...">
        </div>
        <div class="toolbar-row">
            <button class="btn-wa" type="button" onclick="whatsappGonder()">
                <i class="fab fa-whatsapp"></i> Yeni Firma kaydı için admine mesaj gönder
            </button>
            <button class="btn-tool" type="button" onclick="toggleWaPanel()">
                <i class="fas fa-pen"></i> Detay
            </button>
            <button class="btn-tool" type="button" onclick="verileriGetir()">
                <i class="fas fa-sync"></i> Yenile
            </button>
        </div>
    </div>

    <div id="waPanel" class="wa-panel">
        <div class="form-grid">
            <input type="text" id="w_ad" placeholder="Firma Adı">
            <select id="w_vardiya">
                <option value="A">A Vardiyası</option>
                <option value="B">B Vardiyası</option>
                <option value="C">C Vardiyası</option>
                <option value="D">D Vardiyası</option>
            </select>
            <input type="text" id="w_adres" placeholder="Adres / Cadde">
            <input type="text" id="w_tel" placeholder="Telefon">
            <input type="text" id="w_konum" placeholder="Konum / Koordinat">
            <input type="text" id="w_personel" placeholder="Gönderen Personel" value="Murat ORTAÇ">
        </div>
        <button class="btn-wa" type="button" onclick="whatsappGonder(true)">
            <i class="fab fa-whatsapp"></i> WhatsApp'ta Aç (05323943946)
        </button>
    </div>

    <div id="loading"><i class="fas fa-sync fa-spin"></i> Veriler senkronize ediliyor...</div>
    <div id="liste" class="results-area"></div>
</div>

<div id="toast"></div>

<script>
    const EXEC_URL = "https://script.google.com/macros/s/AKfycbxNd9D1CpzPdLT6kSJY0WBap2R4ezeb62CXGB6jYmE-rxhoo34tVb3MhWIC4NmLY2HxoQ/exec";
    const MODULE_KEY = "Firmalar";
    const ADMIN_WA_PHONE = "905323943946";
    const LOCATION_PIN = "394393";

    let firmaVerileri = [];

    function notify(msg) {
        const t = document.getElementById("toast");
        t.textContent = msg;
        t.style.display = "block";
        clearTimeout(window._toastTimer);
        window._toastTimer = setTimeout(() => { t.style.display = "none"; }, 3200);
    }

    function toggleWaPanel() {
        document.getElementById("waPanel").classList.toggle("open");
    }

    function whatsappGonder(withDetails = false) {
        let mesaj = "Merhaba Amirimiz, AOSB Firmalar ekranına YENİ FİRMA kaydı eklenmesini talep ediyorum.";

        if (withDetails) {
            const ad = document.getElementById("w_ad").value.trim();
            const vardiya = document.getElementById("w_vardiya").value;
            const adres = document.getElementById("w_adres").value.trim();
            const tel = document.getElementById("w_tel").value.trim();
            const konum = document.getElementById("w_konum").value.trim();
            const personel = document.getElementById("w_personel").value.trim();

            mesaj = [
                "Merhaba Amirimiz, yeni firma kaydı talebi:",
                ad ? `• Firma Adı: ${ad}` : "",
                `• Vardiya: ${vardiya}`,
                adres ? `• Adres: ${adres}` : "",
                tel ? `• Telefon: ${tel}` : "",
                konum ? `• Konum: ${konum}` : "",
                personel ? `• Gönderen: ${personel}` : ""
            ].filter(Boolean).join("\n");
        }

        const url = `https://wa.me/${ADMIN_WA_PHONE}?text=${encodeURIComponent(mesaj)}`;
        window.open(url, "_blank", "noopener,noreferrer");
    }

    // Büyük/küçük harf ve Türkçe karakter duyarsız arama normalizasyonu
    function normalizeTr(metin) {
        return String(metin || "")
            .replace(/İ/g, "i")
            .replace(/I/g, "i")
            .toLocaleLowerCase("tr-TR")
            .replace(/ç/g, "c")
            .replace(/ğ/g, "g")
            .replace(/ı/g, "i")
            .replace(/ö/g, "o")
            .replace(/ş/g, "s")
            .replace(/ü/g, "u")
            .replace(/\s+/g, " ")
            .trim();
    }

    function buildMapsHref(loc) {
        const val = String(loc || "").trim();
        if (!val) return "";
        if (/^https?:\/\//i.test(val)) return val;
        return `https://www.google.com/maps?q=${encodeURIComponent(val)}`;
    }

    async function verileriGetir() {
        const loading = document.getElementById("loading");
        loading.style.display = "block";
        loading.innerHTML = '<i class="fas fa-sync fa-spin"></i> Veriler senkronize ediliyor...';

        try {
            const response = await fetch(`${EXEC_URL}?action=bootstrap`, { cache: "no-store" });
            const payload = await response.json();

            const rawList = (payload && payload.modules && Array.isArray(payload.modules[MODULE_KEY]))
                ? payload.modules[MODULE_KEY]
                : [];

            firmaVerileri = rawList
                .map(row => ({
                    rowIndex: row._rowIndex,
                    vardiya: String(row["VARDİYA"] || "").trim(),
                    ad: String(row["FİRMA ADI"] || "").trim(),
                    adr: String(row["ADRES"] || "").trim(),
                    tel: String(row["TELEFON"] || "").trim(),
                    loc: String(row["KONUM"] || "").trim(),
                    personel: String(row["KAYIT EDEN PERSONEL"] || "").trim()
                }))
                .filter(f => f.ad !== "");

            loading.style.display = "none";
            aramaYap();
        } catch (err) {
            console.error("Bootstrap hatası:", err);
            loading.textContent = "Bağlantı hatası! Güncel veri tabanına erişilemedi.";
        }
    }

    function escapeHtml(str) {
        return String(str || "")
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;");
    }

    function listeyiGoster(veriler) {
        const liste = document.getElementById("liste");
        liste.innerHTML = "";

        if (!veriler.length) {
            liste.innerHTML = `<div style="color: #9ca3af; text-align: center; padding: 28px;">Kayıtlı firma bulunamadı.</div>`;
            return;
        }

        veriler.forEach(f => {
            const mapHref = buildMapsHref(f.loc);
            const telHref = f.tel.replace(/[^\d+]/g, "");
            const card = document.createElement("div");
            card.className = "firma-card";

            const locButtonHtml = mapHref
                ? `<a href="${escapeHtml(mapHref)}" target="_blank" rel="noopener noreferrer" class="btn btn-map"><i class="fas fa-location-arrow"></i> Konum</a>`
                : `<button type="button" class="btn btn-loc-add" onclick="otomatikKonumEkle(${Number(f.rowIndex || 0)}, this)"><i class="fas fa-crosshairs"></i> Konum Ekle</button>`;

            card.innerHTML = `
                <div class="firma-name">${escapeHtml(f.ad)}</div>
                <div class="firma-info"><i class="fas fa-map-marker-alt"></i> ${escapeHtml(f.adr || "Adres belirtilmemiş")}</div>
                ${f.vardiya ? `<div class="firma-info"><i class="fas fa-layer-group"></i> Vardiya: ${escapeHtml(f.vardiya)}</div>` : ""}
                ${f.personel ? `<div class="firma-info"><i class="fas fa-user-shield"></i> Kayıt: ${escapeHtml(f.personel)}</div>` : ""}
                <div class="action-row">
                    ${telHref ? `<a href="tel:${escapeHtml(telHref)}" class="btn btn-call"><i class="fas fa-phone"></i> Ara</a>` : ""}
                    ${locButtonHtml}
                </div>
            `;
            liste.appendChild(card);
        });
    }

    function aramaYap() {
        const q = normalizeTr(document.getElementById("arama").value);
        if (!q) {
            listeyiGoster(firmaVerileri);
            return;
        }

        const terms = q.split(" ").filter(Boolean);
        const filtered = firmaVerileri.filter(f => {
            const hay = normalizeTr(`${f.ad} ${f.adr} ${f.vardiya} ${f.personel}`);
            return terms.every(t => hay.includes(t));
        });
        listeyiGoster(filtered);
    }

    function konumAl() {
        return new Promise((resolve, reject) => {
            if (!navigator.geolocation) {
                reject(new Error("Bu cihazda GPS/Konum desteği bulunmuyor."));
                return;
            }
            navigator.geolocation.getCurrentPosition(
                pos => {
                    const lat = pos.coords.latitude.toFixed(6);
                    const lng = pos.coords.longitude.toFixed(6);
                    resolve(`${lat},${lng}`);
                },
                err => reject(new Error(err.message || "Konum izni verilmedi.")),
                { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }
            );
        });
    }

    async function otomatikKonumEkle(rowIndex, btnEl) {
        if (!rowIndex) {
            notify("Satır bilgisi bulunamadı.");
            return;
        }

        const sifre = prompt("Otomatik konum eklemek için şifreyi girin:");
        if (sifre === null) return;
        if (sifre.trim() !== LOCATION_PIN) {
            notify("Hatalı şifre! Konum eklenemedi.");
            return;
        }

        const originalHtml = btnEl.innerHTML;
        btnEl.disabled = true;
        btnEl.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Konum alınıyor...';

        try {
            const coords = await konumAl();
            const res = await fetch(EXEC_URL, {
                method: "POST",
                headers: { "Content-Type": "text/plain;charset=utf-8" },
                body: JSON.stringify({
                    action: "updateRecord",
                    module: MODULE_KEY,
                    rowIndex,
                    rowData: { "KONUM": coords }
                })
            });
            const data = await res.json();

            if (data && data.ok) {
                notify(`Konum kaydedildi: ${coords}`);
                await verileriGetir();
            } else {
                notify((data && data.message) || "Konum kaydedilemedi.");
                btnEl.disabled = false;
                btnEl.innerHTML = originalHtml;
            }
        } catch (err) {
            console.error("Konum ekleme hatası:", err);
            notify(err.message || "Konum alınırken hata oluştu.");
            btnEl.disabled = false;
            btnEl.innerHTML = originalHtml;
        }
    }

    verileriGetir();
</script>
</body>
</html>
