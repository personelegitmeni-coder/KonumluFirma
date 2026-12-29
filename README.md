<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AOSB İtfaiye Dijital Komuta</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
    <style>
        :root {
            --bg-dark: #090b0e;
            --panel-bg: #0f131a;
            --card-bg: #161c26;
            --border: rgba(255, 255, 255, 0.1);
            --accent: #dc2626;
            --text: #f3f4f6;
            --muted: #9ca3af;
        }

        * { box-sizing: border-box; }

        html, body {
            margin: 0;
            padding: 0;
            height: 100%;
            background: var(--bg-dark);
            color: var(--text);
            font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        .app-shell {
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        .status-bar {
            background: linear-gradient(90deg, #991b1b, #dc2626, #991b1b);
            color: #fff;
            padding: 8px 14px;
            font-size: 12px;
            text-align: center;
            font-weight: 600;
            flex-shrink: 0;
        }

        .workspace {
            display: grid;
            grid-template-columns: minmax(360px, 520px) 1fr;
            flex: 1;
            min-height: calc(100vh - 32px);
        }

        .left-panel {
            background: var(--panel-bg);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            height: calc(100vh - 32px);
            overflow: hidden;
        }

        .panel-header {
            padding: 18px 20px 14px;
            border-bottom: 1px solid var(--border);
            background: rgba(255, 255, 255, 0.02);
        }

        .panel-header h1 {
            margin: 0;
            font-size: 19px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .panel-header h1 i { color: #f87171; }

        .search-area {
            padding: 14px 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            gap: 10px;
            background: #0c1016;
        }

        .search-box {
            position: relative;
            display: flex;
            align-items: center;
        }

        .search-box i {
            position: absolute;
            left: 14px;
            color: #f87171;
            z-index: 2;
        }

        #arama {
            width: 100%;
            padding: 12px 14px 12px 42px;
            background: #151b24;
            border: 1px solid #2b3546;
            border-radius: 8px;
            color: #fff;
            font-size: 14px;
            outline: none;
        }

        #arama:focus { border-color: #ef4444; }

        .search-blink-hint {
            position: absolute;
            left: 42px;
            right: 14px;
            color: #fca5a5;
            font-size: 13px;
            pointer-events: none;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            animation: blinkHint 1.25s ease-in-out infinite;
        }

        .search-box.has-value .search-blink-hint,
        #arama:focus + .search-blink-hint {
            opacity: 0;
            animation: none;
        }

        @keyframes blinkHint {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.2; }
        }

        .toolbar-row {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .btn-wa {
            flex: 1;
            padding: 10px 12px;
            border: none;
            border-radius: 8px;
            background: #16a34a;
            color: #fff;
            font-weight: 600;
            font-size: 12.5px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }

        .btn-tool {
            padding: 10px 12px;
            border: 1px solid #2b3546;
            border-radius: 8px;
            background: #18202c;
            color: #e5e7eb;
            font-weight: 600;
            font-size: 12.5px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .wa-panel {
            display: none;
            padding: 14px 20px;
            border-bottom: 1px solid var(--border);
            background: #121720;
        }

        .wa-panel.open { display: block; }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            margin-bottom: 10px;
        }

        .form-grid input, .form-grid select {
            width: 100%;
            padding: 9px 10px;
            background: #0b0f15;
            border: 1px solid #2b3546;
            border-radius: 7px;
            color: #fff;
            font-size: 13px;
        }

        .location-field {
            display: flex;
            gap: 6px;
            align-items: center;
        }

        .btn-loc-mini {
            padding: 9px 10px;
            border: none;
            border-radius: 7px;
            background: #b45309;
            color: #fff;
            font-weight: 600;
            font-size: 12px;
            white-space: nowrap;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }

        .btn-loc-mini:disabled {
            opacity: 0.7;
            cursor: not-allowed;
        }

        .results-area {
            padding: 14px 20px 24px;
            overflow-y: auto;
            flex: 1;
        }

        .firma-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-left: 4px solid #475569;
            border-radius: 10px;
            padding: 14px 16px;
            margin-bottom: 12px;
            cursor: pointer;
            transition: border-color 0.15s, transform 0.15s;
        }

        .firma-card.status-kapali { border-left-color: #dc2626; }
        .firma-card.status-isim { border-left-color: #eab308; }
        .firma-card.status-aktif { border-left-color: #16a34a; }
        .firma-card.status-yer { border-left-color: #2563eb; }

        .firma-card:hover, .firma-card.active {
            border-color: rgba(248, 113, 113, 0.7);
            transform: translateY(-1px);
        }

        .firma-name {
            font-size: 15px;
            font-weight: 700;
            margin-bottom: 6px;
        }

        .firma-info {
            font-size: 12.5px;
            color: #cbd5e1;
            margin-bottom: 4px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .firma-info i { color: #f87171; width: 15px; }

        .action-row {
            display: flex;
            gap: 8px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .btn {
            flex: 1;
            min-width: 95px;
            padding: 9px 10px;
            border: none;
            border-radius: 7px;
            color: #fff;
            font-weight: 600;
            font-size: 12px;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            cursor: pointer;
        }

        .btn-call { background: #15803d; }
        .btn-map { background: #1d4ed8; }
        .btn-loc-add { background: #b45309; }

        .right-panel {
            position: relative;
            height: calc(100vh - 32px);
            background: #0b0f14;
        }

        #map {
            width: 100%;
            height: 100%;
        }

        .map-hud {
            position: absolute;
            top: 14px;
            left: 14px;
            right: 14px;
            z-index: 500;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            pointer-events: none;
        }

        .hud-card {
            pointer-events: auto;
            background: rgba(15, 19, 26, 0.92);
            border: 1px solid var(--border);
            backdrop-filter: blur(8px);
            border-radius: 10px;
            padding: 10px 14px;
            font-size: 12.5px;
            color: #f3f4f6;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
        }

        .pin-marker {
            width: 24px;
            height: 24px;
            border-radius: 50% 50% 50% 0;
            transform: rotate(-45deg);
            border: 2.5px solid #ffffff;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.45);
        }

        #loading { color: #f87171; text-align: center; padding: 30px; font-weight: 600; }

        #toast {
            position: fixed;
            bottom: 18px;
            left: 18px;
            z-index: 9999;
            background: #111827;
            color: #fff;
            border: 1px solid #ef4444;
            padding: 11px 16px;
            border-radius: 9px;
            display: none;
            font-size: 13px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
        }

        @media (max-width: 900px) {
            .workspace {
                grid-template-columns: 1fr;
                height: auto;
            }
            .left-panel, .right-panel {
                height: auto;
                border-right: none;
            }
            .right-panel {
                height: 360px;
                order: -1;
                border-bottom: 1px solid var(--border);
            }
            .results-area { max-height: 60vh; }
        }
    </style>
</head>
<body>
<div class="app-shell">
    <div class="status-bar">
        <i class="fas fa-satellite-dish"></i> AOSB ACİL DURUM İHBAR HATTI: 0322 3943946 &bull; VARDİYA AMİRİ: MURAT ORTAÇ
    </div>

    <div class="workspace">
        <div class="left-panel">
            <div class="panel-header">
                <h1><i class="fas fa-fire-extinguisher"></i> AOSB Firmalar</h1>
            </div>

            <div class="search-area">
                <div class="search-box" id="searchBox">
                    <i class="fas fa-search"></i>
                    <input type="text" id="arama" oninput="aramaYap()" aria-label="Firma ara">
                    <span class="search-blink-hint">Firma aramak için buraya yazınız</span>
                </div>
                <div class="toolbar-row">
                    <button class="btn-wa" type="button" onclick="whatsappGonder()">
                        <i class="fab fa-whatsapp"></i> Yeni Firma kaydı için admine mesaj gönder
                    </button>
                    <button class="btn-tool" type="button" onclick="toggleWaPanel()"><i class="fas fa-pen"></i></button>
                    <button class="btn-tool" type="button" onclick="verileriGetir()"><i class="fas fa-sync"></i></button>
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
                    <input type="text" id="w_adres" placeholder="Adres">
                    <input type="text" id="w_tel" placeholder="Telefon">
                    <div class="location-field">
                        <input type="text" id="w_konum" placeholder="Konum" oninput="syncWaPinFromInput()">
                        <button class="btn-loc-mini" type="button" onclick="waKonumCek(this)">
                            <i class="fas fa-crosshairs"></i> Konum Çek
                        </button>
                    </div>
                    <input type="text" id="w_personel" placeholder="Gönderen" value="Murat ORTAÇ">
                </div>
                <button class="btn-wa" type="button" onclick="whatsappGonder(true)">
                    <i class="fab fa-whatsapp"></i> WhatsApp'ta Aç
                </button>
            </div>

            <div id="loading"><i class="fas fa-sync fa-spin"></i> Veriler yükleniyor...</div>
            <div id="liste" class="results-area"></div>
        </div>

        <div class="right-panel">
            <div class="map-hud">
                <div class="hud-card" id="selectedInfo">Haritada görüntülemek için bir firma seçin.</div>
            </div>
            <div id="map"></div>
        </div>
    </div>
</div>

<div id="toast"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
    const EXEC_URL = "https://script.google.com/macros/s/AKfycbySAqn7oXc4jK1OCVAFEzlFICUQWue8lrIV6kWcEpLgmq4HxYGGx6X9LuZkHDFy9SWr/exec";
    const MODULE_KEY = "Firmalar";
    const ADMIN_WA_PHONE = "905323943946";

    let firmaVerileri = [];
    let map, markersLayer, waMarkerLayer;
    let activeIndex = null;

    function initMap() {
        map = L.map("map").setView([37.04, 35.47], 13);
        L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
            maxZoom: 19,
            attribution: "&copy; OpenStreetMap"
        }).addTo(map);
        markersLayer = L.layerGroup().addTo(map);
        waMarkerLayer = L.layerGroup().addTo(map);
    }

    function parseCoords(loc) {
        const str = String(loc || "").trim();
        const m = str.match(/(-?\d{1,2}\.\d+)\s*,\s*(-?\d{1,3}\.\d+)/);
        if (!m) return null;
        const lat = parseFloat(m[1]);
        const lng = parseFloat(m[2]);
        if (Number.isNaN(lat) || Number.isNaN(lng)) return null;
        return [lat, lng];
    }

    function getStatusStyle(durum) {
        const norm = normalizeTr(durum);
        if (norm.includes("kapali")) {
            return { color: "#dc2626", cardClass: "status-kapali" };
        }
        if (norm.includes("isim degist")) {
            return { color: "#eab308", cardClass: "status-isim" };
        }
        if (norm.includes("aktif")) {
            return { color: "#16a34a", cardClass: "status-aktif" };
        }
        if (norm.includes("yer degist")) {
            return { color: "#2563eb", cardClass: "status-yer" };
        }
        return { color: "#475569", cardClass: "" };
    }

    function createColoredPin(color) {
        return L.divIcon({
            className: "",
            html: `<div class="pin-marker" style="background:${color};"></div>`,
            iconSize: [24, 24],
            iconAnchor: [12, 24],
            popupAnchor: [0, -22]
        });
    }

    function setWaPin(coords, pan = true) {
        waMarkerLayer.clearLayers();
        if (!coords) return;
        const firmaAdi = document.getElementById("w_ad").value.trim() || "Yeni Firma Konumu";
        const marker = L.marker(coords, { icon: createColoredPin("#9333ea") })
            .bindPopup(`<strong>${escapeHtml(firmaAdi)}</strong><br>Geçici Konum: ${coords.join(", ")}`)
            .addTo(waMarkerLayer);
        marker.openPopup();
        document.getElementById("selectedInfo").innerHTML =
            `<strong>${escapeHtml(firmaAdi)}</strong> — Geçici pin: ${coords.join(", ")}`;
        if (pan) {
            map.setView(coords, 16);
        }
    }

    function syncWaPinFromInput() {
        const coords = parseCoords(document.getElementById("w_konum").value);
        if (!coords) {
            waMarkerLayer.clearLayers();
            return;
        }
        setWaPin(coords, false);
    }

    function notify(msg) {
        const t = document.getElementById("toast");
        t.textContent = msg;
        t.style.display = "block";
        clearTimeout(window._toastTimer);
        window._toastTimer = setTimeout(() => { t.style.display = "none"; }, 3000);
    }

    function toggleWaPanel() {
        document.getElementById("waPanel").classList.toggle("open");
    }

    async function waKonumCek(btnEl) {
        const inputEl = document.getElementById("w_konum");
        const prev = btnEl.innerHTML;
        btnEl.disabled = true;
        btnEl.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Çekiliyor...';
        try {
            const coordsStr = await konumAl();
            inputEl.value = coordsStr;
            const coords = parseCoords(coordsStr);
            if (coords) {
                setWaPin(coords, true);
            }
            notify(`Konum eklendi ve haritada işaretlendi: ${coordsStr}`);
        } catch (err) {
            notify(err.message || "Konum alınamadı.");
        } finally {
            btnEl.disabled = false;
            btnEl.innerHTML = prev;
        }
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
        window.open(`https://wa.me/${ADMIN_WA_PHONE}?text=${encodeURIComponent(mesaj)}`, "_blank", "noopener,noreferrer");
    }

    function normalizeTr(metin) {
        return String(metin || "")
            .replace(/İ/g, "i").replace(/I/g, "i")
            .toLocaleLowerCase("tr-TR")
            .replace(/ç/g, "c").replace(/ğ/g, "g").replace(/ı/g, "i")
            .replace(/ö/g, "o").replace(/ş/g, "s").replace(/ü/g, "u")
            .replace(/\s+/g, " ").trim();
    }

    function buildMapsHref(loc) {
        const val = String(loc || "").trim();
        if (!val) return "";
        if (/^https?:\/\//i.test(val)) return val;
        return `https://www.google.com/maps?q=${encodeURIComponent(val)}`;
    }

    function escapeHtml(str) {
        return String(str || "")
            .replace(/&/g, "&amp;").replace(/</g, "&lt;")
            .replace(/>/g, "&gt;").replace(/"/g, "&quot;");
    }

    async function verileriGetir() {
        const loading = document.getElementById("loading");
        loading.style.display = "block";
        loading.innerHTML = '<i class="fas fa-sync fa-spin"></i> Veriler yükleniyor...';
        try {
            const res = await fetch(`${EXEC_URL}?action=bootstrap`, { cache: "no-store" });
            const text = await res.text();
            if (!res.ok) {
                throw new Error(`HTTP ${res.status}`);
            }
            let payload;
            try {
                payload = JSON.parse(text);
            } catch {
                throw new Error(`JSON değil: ${text.slice(0, 120)}`);
            }
            if (payload && payload.ok === false) {
                throw new Error(payload.message || "Apps Script hata döndürdü.");
            }

            const rawList = (payload && payload.modules && Array.isArray(payload.modules[MODULE_KEY]))
                ? payload.modules[MODULE_KEY]
                : (Array.isArray(payload && payload.rows) ? payload.rows : []);

            firmaVerileri = rawList.map(row => ({
                rowIndex: row._rowIndex,
                siraNo: String(row["SIRA NO"] || "").trim(),
                vardiya: String(row["DURUM"] || row["VARDİYA"] || "").trim(),
                ad: String(row["YENİ ADI"] || row["FİRMA ADI"] || "").trim(),
                eskiAd: String(row["FİRMA ADI"] || "").trim(),
                adr: String(row["ADRES"] || "").trim(),
                tel: String(row["TELEFON"] || "").trim(),
                loc: String(row["KONUM"] || "").trim(),
                tarih: String(row["KAYIT TARİHİ"] || "").trim(),
                saat: String(row["SAAT"] || "").trim(),
                personel: String(row["KAYIT EDEN PERSONEL"] || "").trim()
            })).filter(f => f.ad !== "");

            loading.style.display = "none";
            aramaYap();
        } catch (err) {
            console.error(err);
            loading.textContent = `Bağlantı hatası: ${err.message || err}`;
        }
    }

    function renderMarkers(veriler) {
        markersLayer.clearLayers();
        const bounds = [];
        veriler.forEach((f, idx) => {
            const coords = parseCoords(f.loc);
            if (!coords) return;
            const style = getStatusStyle(f.vardiya);
            const marker = L.marker(coords, { icon: createColoredPin(style.color) })
                .bindPopup(`<strong>${escapeHtml(f.ad)}</strong><br>${escapeHtml(f.adr || "")}${f.vardiya ? `<br>Durum: ${escapeHtml(f.vardiya)}` : ""}`)
                .on("click", () => selectFirma(idx, false));
            marker.addTo(markersLayer);
            bounds.push(coords);
        });
        if (bounds.length && activeIndex === null && waMarkerLayer.getLayers().length === 0) {
            map.fitBounds(bounds, { padding: [40, 40], maxZoom: 15 });
        }
    }

    function selectFirma(idx, pan = true) {
        activeIndex = idx;
        const f = firmaVerileri[idx];
        document.querySelectorAll(".firma-card").forEach((el, i) => {
            el.classList.toggle("active", i === idx);
        });
        if (!f) return;

        const info = document.getElementById("selectedInfo");
        const coords = parseCoords(f.loc);
        info.innerHTML = `<strong>${escapeHtml(f.ad)}</strong> — ${coords ? coords.join(", ") : "Konum kaydı yok"}`;
        if (coords && pan) {
            map.setView(coords, 16);
        }
    }

    function listeyiGoster(veriler) {
        const liste = document.getElementById("liste");
        liste.innerHTML = "";
        if (!veriler.length) {
            liste.innerHTML = `<div style="color:#9ca3af;text-align:center;padding:24px;">Kayıtlı firma bulunamadı.</div>`;
            renderMarkers([]);
            return;
        }

        veriler.forEach((f, idx) => {
            const mapHref = buildMapsHref(f.loc);
            const telHref = f.tel.replace(/[^\d+]/g, "");
            const style = getStatusStyle(f.vardiya);
            const card = document.createElement("div");
            card.className = `firma-card ${style.cardClass}`.trim() + (activeIndex === idx ? " active" : "");
            card.onclick = () => selectFirma(idx, true);

            const locBtn = mapHref
                ? `<a href="${escapeHtml(mapHref)}" target="_blank" rel="noopener noreferrer" class="btn btn-map" onclick="event.stopPropagation()"><i class="fas fa-location-arrow"></i> Harita</a>`
                : `<button type="button" class="btn btn-loc-add" onclick="event.stopPropagation(); konumCek(${Number(f.rowIndex || 0)}, this)"><i class="fas fa-crosshairs"></i> Konum Çek</button>`;

            const metaTime = [f.tarih, f.saat].filter(Boolean).join(" ");

            card.innerHTML = `
                <div class="firma-name">${f.siraNo ? `${escapeHtml(f.siraNo)} - ` : ""}${escapeHtml(f.ad)}</div>
                <div class="firma-info"><i class="fas fa-map-marker-alt"></i> ${escapeHtml(f.adr || "Adres belirtilmemiş")}</div>
                ${f.vardiya ? `<div class="firma-info"><i class="fas fa-layer-group"></i> Durum: ${escapeHtml(f.vardiya)}</div>` : ""}
                ${metaTime ? `<div class="firma-info"><i class="fas fa-clock"></i> ${escapeHtml(metaTime)}</div>` : ""}
                <div class="action-row">
                    ${telHref ? `<a href="tel:${escapeHtml(telHref)}" class="btn btn-call" onclick="event.stopPropagation()"><i class="fas fa-phone"></i> Ara</a>` : ""}
                    ${locBtn}
                </div>
            `;
            liste.appendChild(card);
        });

        renderMarkers(veriler);
    }

    function aramaYap() {
        activeIndex = null;
        const inputEl = document.getElementById("arama");
        const boxEl = document.getElementById("searchBox");
        boxEl.classList.toggle("has-value", inputEl.value.trim().length > 0);

        const q = normalizeTr(inputEl.value);
        if (!q) {
            listeyiGoster(firmaVerileri);
            return;
        }
        const terms = q.split(" ").filter(Boolean);
        const filtered = firmaVerileri.filter(f => {
            const hay = normalizeTr(`${f.siraNo} ${f.ad} ${f.eskiAd} ${f.adr} ${f.vardiya} ${f.personel}`);
            return terms.every(t => hay.includes(t));
        });
        listeyiGoster(filtered);
    }

    function konumAl() {
        return new Promise((resolve, reject) => {
            if (!navigator.geolocation) {
                reject(new Error("GPS desteklenmiyor."));
                return;
            }
            navigator.geolocation.getCurrentPosition(
                pos => resolve(`${pos.coords.latitude.toFixed(6)},${pos.coords.longitude.toFixed(6)}`),
                err => reject(new Error(err.message || "Konum alınamadı.")),
                { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }
            );
        });
    }

    async function konumCek(rowIndex, btnEl) {
        if (!rowIndex) return;
        const prev = btnEl.innerHTML;
        btnEl.disabled = true;
        btnEl.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Çekiliyor...';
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
                const [lat, lng] = coords.split(",").map(Number);
                map.setView([lat, lng], 16);
                await verileriGetir();
            } else {
                notify((data && data.message) || "Kaydedilemedi.");
                btnEl.disabled = false;
                btnEl.innerHTML = prev;
            }
        } catch (err) {
            notify(err.message || "Konum hatası.");
            btnEl.disabled = false;
            btnEl.innerHTML = prev;
        }
    }

    initMap();
    verileriGetir();
</script>
</body>
</html>
