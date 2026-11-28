<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AlaTropik Pro — Vuelos, Hoteles, Coches y Restaurantes</title>
  <style>
    :root {
      --bg-page: #f6efe4;
      --green-dark: #0f4c3a;
      --green-mid: #165e49;
      --green-pill: #236854;
      --orange: #f47b20;
      --orange-hover: #df6912;
      --card-bg: #fcfaf6;
      --field-bg: #f3ede2;
      --text-dark: #132a24;
      --text-muted: #64726d;
      --border-soft: #e3dcd0;
      --accent-soft: #f7dec8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: #181a19;
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-shell {
      width: 100%;
      max-width: 440px;
      background: var(--bg-page);
      min-height: 100vh;
      padding-bottom: 86px;
      color: var(--text-dark);
      position: relative;
    }

    /* Header */
    header {
      background: var(--green-dark);
      color: #fff;
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      position: sticky;
      top: 0;
      z-index: 30;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .brand-logo {
      width: 36px;
      height: 36px;
      border-radius: 11px;
      background: var(--orange);
      display: grid;
      place-items: center;
      font-size: 17px;
      font-weight: 800;
    }

    .brand-title {
      font-weight: 800;
      font-size: 15px;
      line-height: 1.1;
    }

    .brand-sub {
      font-size: 9.5px;
      letter-spacing: 1.2px;
      color: #a4d8c7;
      font-weight: 700;
    }

    .header-controls {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    select.top-select {
      background: var(--green-pill);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 999px;
      padding: 6px 10px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }

    /* Hero */
    .hero-wrap {
      padding: 12px 14px 4px;
    }

    .hero-card {
      background: radial-gradient(circle at 88% 12%, rgba(235, 178, 86, 0.52), transparent 45%),
                  linear-gradient(160deg, var(--green-mid) 0%, var(--green-dark) 100%);
      border-radius: 26px;
      padding: 18px 15px 16px;
      color: #fff;
      box-shadow: 0 12px 26px rgba(15, 76, 58, 0.18);
    }

    .hero-top-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      background: rgba(255, 255, 255, 0.13);
      border: 1px solid rgba(255, 255, 255, 0.18);
      padding: 5px 11px;
      border-radius: 999px;
      font-size: 10.5px;
      font-weight: 700;
      letter-spacing: 0.7px;
    }

    .b2b-pill {
      background: var(--orange);
      color: #fff;
      font-size: 10.5px;
      font-weight: 800;
      padding: 5px 10px;
      border-radius: 999px;
    }

    h1 {
      font-size: 29px;
      line-height: 1.08;
      font-weight: 800;
      margin-bottom: 8px;
    }

    h1 span {
      color: var(--orange);
    }

    .hero-desc {
      font-size: 13px;
      line-height: 1.42;
      color: #d7ebe4;
      margin-bottom: 14px;
    }

    /* Search Card */
    .search-box {
      background: var(--card-bg);
      color: var(--text-dark);
      border-radius: 22px;
      padding: 13px;
    }

    .vertical-tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin-bottom: 12px;
    }

    .v-tab {
      border: 1px solid var(--border-soft);
      background: var(--field-bg);
      color: var(--text-muted);
      border-radius: 12px;
      padding: 8px 4px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
    }

    .v-tab.active {
      background: var(--green-dark);
      color: #fff;
      border-color: var(--green-dark);
    }

    .field {
      background: var(--field-bg);
      border-radius: 14px;
      padding: 9px 12px;
      display: flex;
      flex-direction: column;
      gap: 2px;
      margin-bottom: 8px;
    }

    .field label {
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.8px;
      color: var(--text-muted);
    }

    .field input,
    .field select {
      border: none;
      background: transparent;
      font-size: 14px;
      font-weight: 700;
      color: var(--text-dark);
      width: 100%;
      outline: none;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .b2b-box {
      background: #eef6f2;
      border: 1px dashed var(--green-mid);
      border-radius: 12px;
      padding: 9px 11px;
      margin: 4px 0 10px;
      font-size: 11.5px;
      color: var(--green-dark);
      display: none;
    }

    .b2b-box.visible {
      display: block;
    }

    .btn-search {
      width: 100%;
      background: var(--orange);
      color: #fff;
      border: none;
      border-radius: 15px;
      padding: 13px;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-search:hover {
      background: var(--orange-hover);
    }

    .disclaimer {
      margin-top: 10px;
      font-size: 11.5px;
      color: #cde3dc;
    }

    /* Sections */
    .section {
      padding: 16px 14px 8px;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 8px;
      margin-bottom: 4px;
    }

    .section h2 {
      font-size: 19px;
      color: var(--green-dark);
    }

    .sub {
      font-size: 12.5px;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .results-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .item-card {
      background: var(--card-bg);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 13px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .item-title {
      font-weight: 800;
      font-size: 14.5px;
    }

    .item-meta {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .item-comm {
      font-size: 11px;
      color: var(--green-mid);
      font-weight: 700;
      margin-top: 4px;
    }

    .item-right {
      text-align: right;
      flex-shrink: 0;
    }

    .item-price {
      font-size: 16px;
      font-weight: 800;
      color: var(--green-dark);
      display: block;
    }

    .save-btn {
      margin-top: 6px;
      border: 1px solid var(--border-soft);
      background: var(--field-bg);
      color: var(--text-dark);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .save-btn.saved {
      background: var(--accent-soft);
      border-color: var(--orange);
      color: var(--green-dark);
    }

    /* Bottom Nav */
    nav.bottom-nav {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 440px;
      background: var(--card-bg);
      border-top: 1px solid var(--border-soft);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      padding: 8px 6px 10px;
      z-index: 30;
    }

    .nav-item {
      border: none;
      background: transparent;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
    }

    .nav-item.active {
      color: var(--green-dark);
      font-weight: 800;
    }

    .nav-icon {
      width: 42px;
      height: 26px;
      border-radius: 13px;
      display: grid;
      place-items: center;
      font-size: 14px;
    }

    .nav-item.active .nav-icon {
      background: var(--accent-soft);
      color: var(--green-dark);
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header>
      <div class="brand">
        <div class="brand-logo">✈</div>
        <div>
          <div class="brand-title">AlaTropik Pro</div>
          <div class="brand-sub">VIAJES · B2B AEROLÍNEAS & AGENCIAS</div>
        </div>
      </div>

      <div class="header-controls">
        <select id="profileMode" class="top-select" aria-label="Perfil">
          <option value="traveler" selected>Viajero</option>
          <option value="agency">Agencia B2B</option>
          <option value="airline">Aerolínea</option>
        </select>
        <select id="currency" class="top-select" aria-label="Moneda">
          <option value="EUR" selected>EUR</option>
          <option value="USD">USD</option>
          <option value="COP">COP</option>
          <option value="MXN">MXN</option>
        </select>
      </div>
    </header>

    <div id="view-search">
      <div class="hero-wrap">
        <div class="hero-card">
          <div class="hero-top-row">
            <div class="badge">🌐 MULTI-SERVICIO GLOBAL</div>
            <div class="b2b-pill" id="modeBadge">TARIFA PÚBLICA</div>
          </div>

          <h1>Reserva y cotiza <span>todo en un lugar.</span></h1>
          <p class="hero-desc">Vuelos, hoteles, coches y restaurantes con tarifas netas y comisiones para agencias y aerolíneas.</p>

          <form class="search-box" id="searchForm">
            <div class="vertical-tabs" role="tablist">
              <button type="button" class="v-tab active" data-vertical="flights">✈<span>Vuelos</span></button>
              <button type="button" class="v-tab" data-vertical="hotels">🏨<span>Hoteles</span></button>
              <button type="button" class="v-tab" data-vertical="cars">🚗<span>Coches</span></button>
              <button type="button" class="v-tab" data-vertical="restaurants">🍽<span>Restaurantes</span></button>
            </div>

            <div id="dynamicFields"></div>

            <div class="b2b-box" id="b2bBox">
              <strong>Canal Corporativo / B2B activo:</strong> muestra margen neto estimado, comisión de agencia (8%–14%) y código de convenio.
            </div>

            <button type="submit" class="btn-search" id="submitBtn">🔍 Buscar vuelos</button>
          </form>

          <div class="disclaimer">✨ Datos de demostración listos para conectar a APIs reales (GDS/NDC, hoteles, coches y reservas).</div>
        </div>
      </div>

      <section class="section">
        <div class="section-head">
          <h2 id="resultsTitle">Opciones disponibles</h2>
        </div>
        <p class="sub" id="resultsSubtitle">Tarifas de referencia actualizadas</p>
        <div class="results-list" id="resultsList"></div>
      </section>
    </div>

    <div id="view-saved" class="section" style="display:none;">
      <h2>Guardadas</h2>
      <p class="sub">Itinerarios, alojamientos, coches y mesas guardados en esta sesión</p>
      <div class="results-list" id="savedList"></div>
    </div>

    <div id="view-b2b" class="section" style="display:none;">
      <h2>Portal Aerolíneas y Agencias</h2>
      <p class="sub">Herramientas clave para conectar inventario, grupos y comisiones</p>
      <div class="results-list">
        <div class="item-card">
          <div>
            <div class="item-title">Agencias de viajes (B2B)</div>
            <div class="item-meta">Cotización multi-tramo (vuelo + hotel + coche), comisiones netas y descarga de itinerario para clientes.</div>
          </div>
        </div>
        <div class="item-card">
          <div>
            <div class="item-title">Aerolíneas (NDC / Tarifas Partner)</div>
            <div class="item-meta">Promoción de rutas directas, tarifas corporativas, grupos y paquetes con hoteles y traslados.</div>
          </div>
        </div>
      </div>
    </div>

    <nav class="bottom-nav">
      <button class="nav-item active" data-nav="view-search" type="button">
        <div class="nav-icon">🔍</div>
        <span>Buscar</span>
      </button>
      <button class="nav-item" data-nav="view-saved" type="button">
        <div class="nav-icon">🔖</div>
        <span id="savedCountLabel">Guardadas (0)</span>
      </button>
      <button class="nav-item" data-nav="view-b2b" type="button">
        <div class="nav-icon">🏢</div>
        <span>Agencias</span>
      </button>
    </nav>
  </div>

  <script>
    const rates = { EUR: 1, USD: 1.08, COP: 4650, MXN: 21.5 };
    let currentVertical = "flights";
    let savedIds = new Set();

    const catalog = {
      flights: [
        { id: "fl1", title: "BOG → MEX · Aeroméxico", meta: "Directo · 4h 55m · Clase Económica", eur: 340, comm: "10% comisión agencia · Net: 306 EUR" },
        { id: "fl2", title: "MAD → BOG · Avianca", meta: "Directo · 10h 15m · Tarifa Flexible B2B", eur: 510, comm: "12% comisión agencia · Cupo grupo" },
        { id: "fl3", title: "MEX → CUN · Volaris", meta: "Directo · 2h 25m · Equipaje incluido", eur: 98, comm: "8% comisión agencia · Tarifa Partner" }
      ],
      hotels: [
        { id: "ht1", title: "Gran Hotel Reforma · CDMX", meta: "4★ · Desayuno incluido · Cancelación gratis", eur: 115, comm: "14% comisión agencia · Tarifa neta B2B" },
        { id: "ht2", title: "Hotel Boutique Chapinero · Bogotá", meta: "4★ · Centro de negocios · Traslado", eur: 89, comm: "15% comisión agencia · Bloqueo grupos" }
      ],
      cars: [
        { id: "cr1", title: "SUV Compacto · Hertz / Avis", meta: "Recogida aeropuerto · Kilometraje ilimitado", eur: 46, comm: "11% comisión agencia · Seguro básico" },
        { id: "cr2", title: "Sedán Ejecutivo · Budget", meta: "Automático · Aire acondicionado · Entrega hotel", eur: 38, comm: "10% comisión agencia · Tarifa corporativa" }
      ],
      restaurants: [
        { id: "rs1", title: "Casa Maíz & Brasa · Polanco", meta: "Cocina contemporánea · Mesa para 2–8 pax", eur: 42, comm: "Convenio grupos y cenas corporativas" },
        { id: "rs2", title: "Mirador de la Sabana · Bogotá", meta: "Gastronomía local · Menú degustación", eur: 34, comm: "Reserva preferente para agencias" }
      ]
    };

    function formatPrice(eur) {
      const curr = document.getElementById("currency").value;
      const val = Math.round(eur * (rates[curr] || 1));
      return `${val.toLocaleString("es-ES")} ${curr}`;
    }

    function renderFields() {
      const box = document.getElementById("dynamicFields");
      const btn = document.getElementById("submitBtn");

      if (currentVertical === "flights") {
        btn.textContent = "🔍 Buscar vuelos";
        box.innerHTML = `
          <div class="grid-2">
            <div class="field"><label>DESDE</label><input id="fOrigin" value="Bogotá (BOG)" /></div>
            <div class="field"><label>HACIA</label><input id="fDest" value="Ciudad de México (MEX)" /></div>
          </div>
          <div class="grid-2">
            <div class="field"><label>IDA</label><input type="date" value="2026-12-26" /></div>
            <div class="field"><label>PASAJEROS</label><select><option>1 pasajero</option><option>2 pasajeros</option><option>Grupo (10+)</option></select></div>
          </div>`;
      } else if (currentVertical === "hotels") {
        btn.textContent = "🏨 Buscar hoteles";
        box.innerHTML = `
          <div class="field"><label>DESTINO O ZONA</label><input id="fDest" value="Ciudad de México" /></div>
          <div class="grid-2">
            <div class="field"><label>CHECK-IN</label><input type="date" value="2026-12-26" /></div>
            <div class="field"><label>HABITACIONES</label><select><option>1 habitación · 2 adultos</option><option>2 habitaciones</option><option>Bloque grupo (5+)</option></select></div>
          </div>`;
      } else if (currentVertical === "cars") {
        btn.textContent = "🚗 Buscar coches";
        box.innerHTML = `
          <div class="field"><label>LUGAR DE RECOGIDA</label><input id="fDest" value="Aeropuerto El Dorado (BOG)" /></div>
          <div class="grid-2">
            <div class="field"><label>RECOGIDA</label><input type="date" value="2026-12-26" /></div>
            <div class="field"><label>CATEGORÍA</label><select><option>Económico</option><option>SUV</option><option>Van / Grupo</option></select></div>
          </div>`;
      } else {
        btn.textContent = "🍽 Buscar restaurantes";
        box.innerHTML = `
          <div class="field"><label>CIUDAD O BARRIO</label><input id="fDest" value="Polanco, Ciudad de México" /></div>
          <div class="grid-2">
            <div class="field"><label>FECHA</label><input type="date" value="2026-12-26" /></div>
            <div class="field"><label>COMENSALES</label><select><option>2 personas</option><option>4 personas</option><option>Mesa grupo (8+)</option></select></div>
          </div>`;
      }
    }

    function renderResults() {
      const mode = document.getElementById("profileMode").value;
      const isB2B = mode !== "traveler";
      document.getElementById("modeBadge").textContent =
        mode === "agency" ? "AGENCIA B2B" : mode === "airline" ? "AEROLÍNEA PARTNER" : "TARIFA PÚBLICA";
      document.getElementById("b2bBox").classList.toggle("visible", isB2B);

      const list = document.getElementById("resultsList");
      const items = catalog[currentVertical] || [];

      list.innerHTML = items.map(item => {
        const isSaved = savedIds.has(item.id);
        return `
          <div class="item-card">
            <div>
              <div class="item-title">${item.title}</div>
              <div class="item-meta">${item.meta}</div>
              ${isB2B ? `<div class="item-comm">💼 ${item.comm}</div>` : ""}
            </div>
            <div class="item-right">
              <span class="item-price">${formatPrice(item.eur)}</span>
              <button type="button" class="save-btn ${isSaved ? "saved" : ""}" onclick="toggleSave('${item.id}')">
                ${isSaved ? "✓ Guardado" : "+ Guardar"}
              </button>
            </div>
          </div>`;
      }).join("");
    }

    function toggleSave(id) {
      if (savedIds.has(id)) savedIds.delete(id);
      else savedIds.add(id);
      document.getElementById("savedCountLabel").textContent = `Guardadas (${savedIds.size})`;
      renderResults();
      renderSaved();
    }

    function renderSaved() {
      const allItems = Object.values(catalog).flat();
      const savedItems = allItems.filter(i => savedIds.has(i.id));
      const container = document.getElementById("savedList");
      if (!savedItems.length) {
        container.innerHTML = `<div class="item-card"><div class="item-meta">Aún no has guardado ningún elemento.</div></div>`;
        return;
      }
      container.innerHTML = savedItems.map(item => `
        <div class="item-card">
          <div>
            <div class="item-title">${item.title}</div>
            <div class="item-meta">${item.meta}</div>
          </div>
          <div class="item-right">
            <span class="item-price">${formatPrice(item.eur)}</span>
            <button type="button" class="save-btn saved" onclick="toggleSave('${item.id}')">Quitar</button>
          </div>
        </div>`).join("");
    }

    document.querySelectorAll(".v-tab").forEach(tab => {
      tab.addEventListener("click", () => {
        document.querySelectorAll(".v-tab").forEach(t => t.classList.remove("active"));
        tab.classList.add("active");
        currentVertical = tab.dataset.vertical;
        renderFields();
        renderResults();
      });
    });

    document.getElementById("searchForm").addEventListener("submit", e => {
      e.preventDefault();
      const destInput = document.getElementById("fDest");
      const lugar = destInput ? destInput.value : "";
      document.getElementById("resultsSubtitle").textContent =
        lugar ? `Mostrando resultados para "${lugar}"` : "Tarifas de referencia actualizadas";
      renderResults();
    });

    document.getElementById("currency").addEventListener("change", () => {
      renderResults();
      renderSaved();
    });

    document.getElementById("profileMode").addEventListener("change", renderResults);

    document.querySelectorAll(".nav-item").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".nav-item").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        const targetId = btn.dataset.nav;
        ["view-search", "view-saved", "view-b2b"].forEach(id => {
          document.getElementById(id).style.display = id === targetId ? "block" : "none";
        });
      });
    });

    renderFields();
    renderResults();
    renderSaved();
  </script>
</body>
</html>
