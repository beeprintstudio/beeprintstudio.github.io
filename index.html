<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Catálogo de Productos Sincronizado v4</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: #f8fafc; color: #1e293b; }
    
    /* Barra superior */
    header { background: #ffffff; border-bottom: 1px solid #e2e8f0; position: sticky; top: 0; z-index: 10; padding: 16px 24px; }
    .header-container { max-width: 1280px; margin: 0 auto; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 16px; }
    .title-group { display: flex; align-items: center; gap: 12px; }
    h1 { font-size: 1.4rem; font-weight: 700; color: #0f172a; }
    .badge { background: #d1fae5; color: #065f46; padding: 4px 10px; border-radius: 999px; font-size: 0.75rem; font-weight: 600; display: inline-flex; align-items: center; gap: 6px; transition: background 0.2s, color 0.2s; }
    .badge.syncing { background: #dbeafe; color: #1e40af; }
    .dot { width: 8px; height: 8px; background: #10b981; border-radius: 50%; }
    .badge.syncing .dot { background: #2563eb; animation: pulse 0.8s infinite; }
    @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
    
    /* Controles */
    .controls { display: flex; flex-wrap: wrap; gap: 10px; }
    input, select { padding: 8px 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 0.9rem; background: #fff; outline: none; }
    input:focus, select:focus { border-color: #2563eb; }
    input { min-width: 220px; }

    /* Contenedor principal */
    main { max-width: 1280px; margin: 0 auto; padding: 24px; }
    .status-bar { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; font-size: 0.85rem; color: #64748b; margin-bottom: 20px; }

    /* Cuadrícula de productos */
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 20px; }
    .card { background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; overflow: hidden; display: flex; flex-direction: column; transition: transform 0.15s, box-shadow 0.15s; cursor: pointer; }
    .card:hover { transform: translateY(-3px); box-shadow: 0 12px 20px -5px rgba(0,0,0,0.1); border-color: #cbd5e1; }
    
    .img-box { height: 210px; padding: 16px; display: flex; align-items: center; justify-content: center; border-bottom: 1px solid #f1f5f9; position: relative; background: #fff; }
    .img-box img { max-width: 100%; max-height: 100%; object-fit: contain; }
    .cat-tag { position: absolute; top: 10px; left: 10px; background: rgba(15, 23, 42, 0.85); color: #fff; font-size: 0.7rem; padding: 4px 8px; border-radius: 6px; }

    .card-body { padding: 16px; flex: 1; display: flex; flex-direction: column; }
    .sku { font-family: monospace; font-size: 0.75rem; color: #94a3b8; margin-bottom: 4px; }
    .prod-title { font-size: 1rem; font-weight: 700; color: #0f172a; margin-bottom: 8px; line-height: 1.3; }
    .prod-desc { font-size: 0.8rem; color: #475569; margin-bottom: 12px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
    
    .specs { margin-top: auto; padding-top: 10px; border-top: 1px solid #f1f5f9; font-size: 0.78rem; color: #64748b; line-height: 1.5; }
    .detail-cta { margin-top: 14px; padding: 8px 12px; background: #f1f5f9; color: #0f172a; text-align: center; border-radius: 8px; font-size: 0.82rem; font-weight: 600; transition: background 0.15s, color 0.15s; }
    .card:hover .detail-cta { background: #0f172a; color: #ffffff; }
    .error-msg { background: #fee2e2; color: #991b1b; padding: 16px; border-radius: 8px; grid-column: 1 / -1; }

    /* Paginación */
    .pagination { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 8px; margin-top: 36px; padding-top: 20px; border-top: 1px solid #e2e8f0; }
    .page-btn { padding: 8px 14px; border: 1px solid #cbd5e1; background: #fff; color: #334155; border-radius: 8px; font-size: 0.88rem; font-weight: 500; cursor: pointer; transition: all 0.15s; }
    .page-btn:hover:not(:disabled) { background: #f1f5f9; border-color: #94a3b8; }
    .page-btn.active { background: #0f172a; color: #fff; border-color: #0f172a; font-weight: 600; }
    .page-btn:disabled { opacity: 0.4; cursor: not-allowed; }
    .page-dots { color: #94a3b8; padding: 0 4px; font-size: 0.9rem; }

    /* Modal de detalle */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.65); backdrop-filter: blur(3px); z-index: 50; align-items: center; justify-content: center; padding: 20px; }
    .modal-overlay.open { display: flex; }
    .modal-box { background: #fff; border-radius: 16px; max-width: 920px; width: 100%; max-height: 90vh; overflow-y: auto; position: relative; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.25); animation: modalFadeIn 0.2s ease-out; }
    @keyframes modalFadeIn { from { opacity: 0; transform: scale(0.97); } to { opacity: 1; transform: scale(1); } }
    
    .modal-close { position: absolute; top: 16px; right: 16px; width: 36px; height: 36px; border-radius: 50%; border: 1px solid #e2e8f0; background: #fff; font-size: 1.2rem; color: #475569; cursor: pointer; display: flex; align-items: center; justify-content: center; z-index: 10; transition: all 0.15s; }
    .modal-close:hover { background: #0f172a; color: #fff; border-color: #0f172a; }

    .modal-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; padding: 28px; }
    @media (max-width: 768px) { .modal-grid { grid-template-columns: 1fr; padding: 20px; } }

    .modal-gallery { display: flex; flex-direction: column; gap: 12px; }
    .main-img-wrap { height: 320px; border: 1px solid #e2e8f0; border-radius: 12px; padding: 16px; display: flex; align-items: center; justify-content: center; background: #fff; }
    .main-img-wrap img { max-width: 100%; max-height: 100%; object-fit: contain; }
    .thumbs-row { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px; }
    .thumb-btn { width: 64px; height: 64px; flex-shrink: 0; border: 2px solid #e2e8f0; border-radius: 8px; padding: 4px; background: #fff; cursor: pointer; display: flex; align-items: center; justify-content: center; }
    .thumb-btn.active { border-color: #0f172a; }
    .thumb-btn img { max-width: 100%; max-height: 100%; object-fit: contain; }

    .modal-info { display: flex; flex-direction: column; }
    .modal-badges { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 10px; }
    .m-badge { background: #f1f5f9; color: #334155; font-size: 0.75rem; font-weight: 600; padding: 4px 10px; border-radius: 6px; }
    .modal-sku { font-family: monospace; font-size: 0.85rem; color: #64748b; margin-bottom: 6px; }
    .modal-title { font-size: 1.5rem; font-weight: 800; color: #0f172a; line-height: 1.25; margin-bottom: 12px; }
    .modal-desc { font-size: 0.9rem; color: #475569; line-height: 1.6; margin-bottom: 20px; }

    .modal-specs-table { border-top: 1px solid #e2e8f0; }
    .spec-row { display: flex; justify-content: space-between; gap: 16px; padding: 10px 0; border-bottom: 1px solid #f1f5f9; font-size: 0.88rem; }
    .spec-label { font-weight: 600; color: #334155; flex-shrink: 0; }
    .spec-val { color: #64748b; text-align: right; }
    #btn-actualizar { padding: 8px 14px; border: 1px solid #cbd5e1; border-radius: 8px; background: #fff; font-size: 0.9rem; cursor: pointer; }
    #btn-actualizar:hover { border-color: #2563eb; color: #2563eb; }
    #btn-actualizar:disabled { opacity: .5; cursor: wait; }
    .chk { display: inline-flex; align-items: center; gap: 6px; font-size: 0.85rem; color: #475569; cursor: pointer; }
    .chk input { min-width: 0; width: auto; }
    .precio { font-size: 1.15rem; font-weight: 700; color: #065f46; margin: 6px 0 8px; }
    .precio small { font-size: .7rem; font-weight: 600; color: #64748b; }
    .precio.sin { font-size: .85rem; font-weight: 500; color: #94a3b8; }
    .modal-precio { font-size: 1.5rem; font-weight: 700; color: #065f46; margin: 4px 0 10px; }
    .modal-precio small { font-size: .8rem; font-weight: 600; color: #64748b; }
    .modal-precio.sin { font-size: .95rem; font-weight: 500; color: #94a3b8; }
    .btn-precio { display: inline-flex; align-items: center; justify-content: center; min-width: 26px; height: 26px; padding: 0 9px; margin: 6px 0 8px; border: 1px solid #cbd5e1; border-radius: 999px; background: #fff; color: #475569; font-size: .8rem; font-weight: 700; cursor: pointer; }
    .btn-precio:hover { border-color: #065f46; color: #065f46; }
    .btn-precio.abierto { background: #d1fae5; border-color: #6ee7b7; color: #065f46; font-size: .9rem; }
    .btn-precio.abierto small { font-size: .65rem; font-weight: 600; margin-left: 4px; color: #047857; }
    .modal-precio .btn-precio { height: 32px; font-size: 1rem; }
    .dlg-precio { display: none; position: fixed; inset: 0; z-index: 120; background: rgba(15,23,42,.55); align-items: center; justify-content: center; padding: 20px; }
    .dlg-precio.open { display: flex; }
    .dlg-caja { background: #fff; border-radius: 12px; padding: 20px; width: 100%; max-width: 340px; box-shadow: 0 20px 40px -10px rgba(0,0,0,.35); }
    .dlg-caja h3 { font-size: 1rem; margin-bottom: 10px; }
    .dlg-caja input { width: 100%; min-width: 0; }
    .dlg-err { color: #b91c1c; font-size: .8rem; min-height: 1.1em; margin: 6px 0; }
    .dlg-acciones { display: flex; justify-content: flex-end; gap: 8px; }
    .dlg-acciones button { padding: 8px 14px; border-radius: 8px; border: 1px solid #cbd5e1; background: #fff; cursor: pointer; font-size: .9rem; }
    .dlg-acciones button.primario { background: #0f172a; border-color: #0f172a; color: #fff; }
    .warn-msg { color: #b45309; }

    /* Zoom de imagen en el detalle */
    .main-img-wrap { position: relative; overflow: hidden; cursor: zoom-in; }
    .main-img-wrap img { transition: transform .15s ease-out; will-change: transform; }
    .zoom-hint { position: absolute; right: 10px; bottom: 10px; background: rgba(15,23,42,.8); color: #fff; font-size: .72rem; padding: 4px 8px; border-radius: 6px; pointer-events: none; }

    .visor { display: none; position: fixed; inset: 0; z-index: 100; background: rgba(2,6,23,.94); flex-direction: column; user-select: none; }
    .visor.open { display: flex; }
    .visor-barra { display: flex; align-items: center; justify-content: center; gap: 8px; padding: 10px 14px; color: #fff; position: relative; z-index: 2; }
    .visor-barra button { min-width: 38px; height: 38px; padding: 0 12px; border-radius: 8px; border: 1px solid rgba(255,255,255,.25); background: rgba(255,255,255,.08); color: #fff; font-size: 1.1rem; cursor: pointer; }
    .visor-barra button:hover { background: rgba(255,255,255,.2); }
    #visor-nivel { min-width: 56px; text-align: center; font-size: .85rem; }
    #visor-cerrar { position: absolute; right: 14px; top: 10px; font-size: 1.4rem; }
    .visor-escena { flex: 1; min-height: 0; position: relative; overflow: hidden; display: flex; align-items: center; justify-content: center; touch-action: none; cursor: zoom-in; }
    .visor-escena.ampliado { cursor: grab; }
    .visor-escena.arrastrando { cursor: grabbing; }
    .visor-escena img { max-width: 100%; max-height: 100%; object-fit: contain; transition: transform .12s ease-out; will-change: transform; -webkit-user-drag: none; }
    .visor-escena.arrastrando img { transition: none; }
    .visor-nav { position: absolute; top: 50%; transform: translateY(-50%); z-index: 2; width: 44px; height: 64px; border: none; border-radius: 8px; background: rgba(255,255,255,.12); color: #fff; font-size: 2rem; cursor: pointer; }
    .visor-nav:hover { background: rgba(255,255,255,.25); }
    .visor-nav.prev { left: 12px; } .visor-nav.next { right: 12px; }
    .visor-pie { text-align: center; color: #cbd5e1; font-size: .8rem; padding: 8px; }
  </style>
</head>
<body>

  <header>
    <div class="header-container">
      <div class="title-group">
        <h1>Catálogo Promocional</h1>
        <span id="sync-badge" class="badge"><span class="dot"></span> <span id="sync-text">Sincronizado</span></span>
      </div>
      <div class="controls">
        <input type="text" id="buscador" placeholder="Buscar por nombre, SKU o material...">
        <select id="filtro-categoria">
          <option value="">Todas las categorías</option>
        </select>
        <select id="filtro-subcategoria" title="Subcategoría">
          <option value="">Todas las subcategorías</option>
        </select>
        <select id="por-pagina" title="Productos por página">
          <option value="20" selected>Mostrar 20 por vista</option>
          <option value="40">Mostrar 40 por vista</option>
          <option value="60">Mostrar 60 por vista</option>
          <option value="99999">Mostrar todos</option>
        </select>
        <label class="chk" title="Oculta productos repetidos (mismo id o mismo SKU)"><input type="checkbox" id="chk-dups" checked> Ocultar duplicados</label>
        <button id="btn-actualizar" type="button" title="Volver a descargar el catálogo">↻ Actualizar</button>
      </div>
    </div>
  </header>

  <main>
    <div class="status-bar">
      <span id="contador">Cargando productos...</span>
      <span id="ultima-actualizacion"></span>
    </div>
    
    <div id="grid-productos" class="grid"></div>
    
    <nav id="paginacion" class="pagination" aria-label="Paginación"></nav>
  </main>

  <!-- Modal de Detalle de Producto -->
  <div id="modal-detalle" class="modal-overlay" role="dialog" aria-modal="true">
    <div class="modal-box">
      <button class="modal-close" id="btn-cerrar-modal" aria-label="Cerrar">&times;</button>
      <div class="modal-grid">
        <div class="modal-gallery">
          <div class="main-img-wrap">
            <img id="modal-img-principal" src="" alt="">
            <span id="zoom-hint" class="zoom-hint">🔍 Clic para ampliar</span>
          </div>
          <div id="modal-miniaturas" class="thumbs-row"></div>
        </div>
        <div class="modal-info">
          <div id="modal-badges" class="modal-badges"></div>
          <div id="modal-sku" class="modal-sku"></div>
          <h2 id="modal-titulo" class="modal-title"></h2>
          <div id="modal-precio" class="modal-precio"></div>
          <p id="modal-descripcion" class="modal-desc"></p>
          <div id="modal-especificaciones" class="modal-specs-table"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Cuadro para pedir el texto que desbloquea los precios -->
  <div id="dlg-precio" class="dlg-precio" role="dialog" aria-modal="true" aria-label="Ver precios">
    <div class="dlg-caja">
      <h3>Ingresa el texto para ver precios</h3>
      <input type="password" id="dlg-texto" autocomplete="off" placeholder="Texto">
      <div id="dlg-err" class="dlg-err"></div>
      <div class="dlg-acciones">
        <button type="button" id="dlg-cancelar">Cancelar</button>
        <button type="button" id="dlg-ok" class="primario">Ver</button>
      </div>
    </div>
  </div>

  <!-- Visor con zoom -->
  <div id="visor" class="visor" role="dialog" aria-modal="true" aria-label="Zoom de imagen">
    <div class="visor-barra">
      <button type="button" id="visor-menos" aria-label="Alejar">−</button>
      <span id="visor-nivel">100%</span>
      <button type="button" id="visor-mas" aria-label="Acercar">+</button>
      <button type="button" id="visor-reset" aria-label="Restablecer">Restablecer</button>
      <button type="button" id="visor-cerrar" aria-label="Cerrar">&times;</button>
    </div>
    <button type="button" class="visor-nav prev" id="visor-prev" aria-label="Anterior">‹</button>
    <div class="visor-escena" id="visor-escena"><img id="visor-img" src="" alt="" draggable="false"></div>
    <button type="button" class="visor-nav next" id="visor-next" aria-label="Siguiente">›</button>
    <div class="visor-pie" id="visor-pie"></div>
  </div>

  <script>
    const PROJECT_REF = 'jcfesibdlujctmscdigp';
    const API_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImpjZmVzaWJkbHVqY3Rtc2NkaWdwIiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODk5OTMzMDYsImV4cCI6MjEwNTU2OTMwNn0.62o7BMuj_eIG30pAags2UXSYiKxaiimk8uVmDqSvveI';
    // Texto que hay que escribir para ver los precios. CÁMBIALO por el que quieras definir.
    const TEXTO_PRECIOS = 'DEFINIR';
    const BASE_URL = `https://${PROJECT_REF}.supabase.co/rest/v1/products`;
    const COLUMNAS = 'id,sku,name,description,price,currency,category,sub_category,color,material,print_area,print_methods,images,pieces_per_box';
    const PRIMER_LOTE = 100; // primer bloque pequeño para mostrar productos de inmediato
    const LOTE = 1000;       // Supabase devuelve como máximo 1000 filas por petición
    const PARALELO = 3;      // bloques que se piden a la vez

    let todosLosProductos = [];
    let crudos = [];
    let cargandoMas = false;
    let totalServidor = null;
    let infoDups = { id: 0, sku: 0 };
    let porId = new Map();
    let paginaActual = 1;
    let productosPorPagina = 20;
    let timerBusqueda = null;
    let controladorFetch = null;
    let modalImgs = [];
    let modalIdx = 0;
    let modalProd = null;
    let preciosVisibles = false;
    try { preciosVisibles = sessionStorage.getItem('precios_ok') === '1'; } catch (_) {}

    const $ = (id) => document.getElementById(id);

    // ---------- Utilidades ----------
    const esc = (v) => String(v ?? '').replace(/[&<>"']/g, c => (
      { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]
    ));

    const normalizar = (s) => String(s ?? '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase();

    function formatearValor(val) {
      if (val === null || val === undefined) return '';
      if (Array.isArray(val)) return val.filter(Boolean).join(', ');
      if (typeof val === 'object') return Object.values(val).filter(Boolean).join(', ');
      return String(val);
    }

    function obtenerListaImagenes(images) {
      let lista = images;
      if (typeof lista === 'string') {
        try { const j = JSON.parse(lista); if (Array.isArray(j)) lista = j; } catch (_) {}
      }
      if (Array.isArray(lista)) return lista.filter(u => typeof u === 'string' && /^https?:\/\//i.test(u));
      if (typeof lista === 'string' && /^https?:\/\//i.test(lista)) return [lista];
      return [];
    }

    // ---------- Precios (ocultos tras un botón $) ----------
    function precioNumero(p) {
      const n = Number(p.price);
      return Number.isFinite(n) && n > 0 ? n : null;
    }

    const monedaDe = (p) => String(p.currency || 'MXN').toUpperCase();

    function precioTexto(p) {
      const n = precioNumero(p);
      if (n === null) return '';
      try {
        return new Intl.NumberFormat('es-MX', { style: 'currency', currency: monedaDe(p), currencyDisplay: 'narrowSymbol' }).format(n);
      } catch (_) {
        return n.toFixed(2);
      }
    }

    function precioBoton(p) {
      if (!preciosVisibles) {
        return '<button type="button" class="btn-precio" title="Ver precio" aria-label="Ver precio">$</button>';
      }
      const t = precioTexto(p);
      return t
        ? `<button type="button" class="btn-precio abierto" title="Clic para ocultar precios">${esc(t)} <small>${esc(monedaDe(p))}</small></button>`
        : '<button type="button" class="btn-precio abierto" title="Clic para ocultar precios">Por cotizar</button>';
    }

    function pintarPrecioModal() {
      const mp = $('modal-precio');
      mp.className = 'modal-precio';
      mp.innerHTML = modalProd ? precioBoton(modalProd) : '';
    }

    function fijarPrecios(visibles) {
      preciosVisibles = visibles;
      try { sessionStorage.setItem('precios_ok', visibles ? '1' : '0'); } catch (_) {}
      renderizarProductos();
      if ($('modal-detalle').classList.contains('open')) pintarPrecioModal();
    }

    function pedirTextoPrecios() {
      $('dlg-texto').value = '';
      $('dlg-err').textContent = '';
      $('dlg-precio').classList.add('open');
      $('dlg-texto').focus();
    }

    function cerrarDialogoPrecios() { $('dlg-precio').classList.remove('open'); }

    function confirmarTextoPrecios() {
      if ($('dlg-texto').value === TEXTO_PRECIOS) {
        cerrarDialogoPrecios();
        fijarPrecios(true);
      } else {
        $('dlg-err').textContent = 'Texto incorrecto.';
        $('dlg-texto').select();
      }
    }

    function alPulsarPrecio() {
      if (preciosVisibles) fijarPrecios(false); else pedirTextoPrecios();
    }

    // ---------- Descarga: primer lote pequeño + el resto en paralelo ----------
    async function pedirRango(desde, hasta, signal) {
      const r = await fetch(`${BASE_URL}?select=${COLUMNAS}&order=name.asc,id.asc`, {
        method: 'GET',
        signal,
        headers: {
          'apikey': API_KEY,
          'Authorization': `Bearer ${API_KEY}`,
          'Accept': 'application/json',
          'Range-Unit': 'items',
          'Range': `${desde}-${hasta}`,
          'Prefer': 'count=exact'
        }
      });
      if (r.status === 416) return { filas: [], total: null }; // rango fuera de la tabla
      if (!r.ok) throw new Error(`Error HTTP ${r.status}: ${r.statusText}`);

      let total = null;
      const cr = r.headers.get('Content-Range'); // ej. "0-99/1234"
      if (cr && cr.includes('/')) {
        const t = Number(cr.split('/')[1]);
        if (Number.isFinite(t)) total = t;
      }
      return { filas: await r.json(), total };
    }

    async function cargarTodo(signal, onParcial) {
      const lotes = new Map(); // desde -> filas
      const unir = () => [...lotes.entries()].sort((a, b) => a[0] - b[0]).flatMap(([, f]) => f);

      // 1) Primer lote pequeño: se muestra casi al instante
      const primero = await pedirRango(0, PRIMER_LOTE - 1, signal);
      lotes.set(0, primero.filas);
      const total = primero.total;
      onParcial(unir(), total, false);

      // 2) El resto, en bloques grandes y varios a la vez
      if (primero.filas.length >= PRIMER_LOTE) {
        if (total !== null) {
          const trabajos = [];
          for (let d = PRIMER_LOTE; d < total; d += LOTE) trabajos.push(d);
          let i = 0;
          const obrero = async () => {
            while (i < trabajos.length) {
              const d = trabajos[i++];
              const r = await pedirRango(d, d + LOTE - 1, signal);
              lotes.set(d, r.filas);
              onParcial(unir(), total, false);
            }
          };
          await Promise.all(Array.from({ length: Math.min(PARALELO, trabajos.length) }, obrero));
        } else {
          // Sin total conocido: en serie hasta que un bloque venga incompleto
          let d = PRIMER_LOTE;
          while (true) {
            const r = await pedirRango(d, d + LOTE - 1, signal);
            lotes.set(d, r.filas);
            onParcial(unir(), null, false);
            if (r.filas.length < LOTE) break;
            d += LOTE;
          }
        }
      }

      const productos = unir();
      onParcial(productos, total, true);
      return { productos, total };
    }

    async function obtenerProductos() {
      if (controladorFetch) controladorFetch.abort();
      controladorFetch = new AbortController();

      const badge = $('sync-badge');
      const syncText = $('sync-text');
      const btn = $('btn-actualizar');
      const esPrimera = crudos.length === 0;

      badge.classList.add('syncing');
      syncText.textContent = 'Actualizando...';
      btn.disabled = true;
      cargandoMas = true;
      if (esPrimera) $('contador').textContent = 'Cargando productos...';

      try {
        await cargarTodo(controladorFetch.signal, (parcial, total, fin) => {
          if (esPrimera || fin) {
            // En la primera carga se muestra lo que va llegando; al refrescar, se cambia al final
            crudos = parcial;
            totalServidor = total;
            cargandoMas = !fin;
            aplicarDatos(!fin);
          } else {
            $('ultima-actualizacion').textContent = `Actualizando... ${parcial.length}${total ? ' de ' + total : ''}`;
          }
        });
        syncText.textContent = 'Sincronizado';
      } catch (error) {
        cargandoMas = false;
        if (error.name === 'AbortError') return;
        console.error('Error al obtener datos:', error);
        $('contador').textContent = 'Error de conexión';
        syncText.textContent = 'Error';
        $('paginacion').innerHTML = '';
        if (esPrimera || crudos.length === 0) {
          $('grid-productos').innerHTML =
            `<div class="error-msg"><strong>No se pudieron cargar los datos:</strong> ${esc(error.message)}</div>`;
        } else {
          $('ultima-actualizacion').innerHTML =
            `<span class="warn-msg">No se pudo actualizar (${esc(error.message)}). Se muestran los datos anteriores.</span>`;
          renderizarProductos();
        }
      } finally {
        badge.classList.remove('syncing');
        btn.disabled = false;
      }
    }

    // Quita repetidos: primero por id (mismo registro leído dos veces) y luego por SKU
    // (misma pieza guardada en varias filas). Se conserva la fila con más información.
    function quitarDuplicados(lista) {
      const vistos = new Set();
      const unicosId = lista.filter(p => {
        const k = String(p.id);
        if (vistos.has(k)) return false;
        vistos.add(k);
        return true;
      });

      const puntaje = (p) => obtenerListaImagenes(p.images).length * 2 +
        ['description', 'price', 'material', 'print_area', 'print_methods', 'color', 'pieces_per_box', 'sub_category']
          .filter(c => formatearValor(p[c]) !== '').length;
      const clave = (p) => {
        const sku = normalizar(p.sku).trim();
        return sku ? 'sku:' + sku : 'nom:' + normalizar(p.name).trim() + '|' + normalizar(p.category).trim();
      };

      const mejor = new Map();
      for (const p of unicosId) {
        const k = clave(p);
        const previo = mejor.get(k);
        if (!previo || puntaje(p) > puntaje(previo)) mejor.set(k, p);
      }
      const resultado = unicosId.filter(p => mejor.get(clave(p)) === p);
      return { resultado, dupId: lista.length - unicosId.length, dupSku: unicosId.length - resultado.length };
    }

    function aplicarDatos(cargando = false) {
      const ocultar = $('chk-dups').checked;
      if (ocultar) {
        const r = quitarDuplicados(crudos);
        todosLosProductos = r.resultado;
        infoDups = { id: r.dupId, sku: r.dupSku };
      } else {
        todosLosProductos = crudos;
        infoDups = { id: 0, sku: 0 };
      }

      porId = new Map();
      for (const p of todosLosProductos) {
        porId.set(String(p.id), p);
        p._busqueda = normalizar([
          p.name, p.sku, p.description, p.material, p.category, p.sub_category,
          formatearValor(p.color), formatearValor(p.print_methods)
        ].map(formatearValor).join(' '));
      }

      actualizarCategorias();
      actualizarSubcategorias();
      renderizarProductos();

      if (cargando) {
        $('ultima-actualizacion').textContent =
          `Cargando... ${crudos.length}${totalServidor ? ' de ' + totalServidor : ''}`;
        return;
      }
      const ahora = new Date().toLocaleTimeString('es-MX', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      let msg = `${todosLosProductos.length} productos`;
      const ocultos = infoDups.id + infoDups.sku;
      if (ocultos) msg += ` (${ocultos} repetidos ocultos: ${infoDups.id} por id, ${infoDups.sku} por SKU/nombre)`;
      else if (!ocultar) msg += ` (duplicados visibles)`;
      msg += ` · Última actualización: ${esc(ahora)}`;
      if (totalServidor !== null && totalServidor !== crudos.length) {
        msg += ` <span class="warn-msg">⚠ La base reporta ${totalServidor} filas y se leyeron ${crudos.length}.</span>`;
      }
      $('ultima-actualizacion').innerHTML = msg;
    }

    // ---------- Filtros ----------
    function llenarSelect(select, etiquetaTodas, valores) {
      const actual = select.value;
      select.innerHTML = '';
      const op0 = document.createElement('option');
      op0.value = ''; op0.textContent = etiquetaTodas;
      select.appendChild(op0);
      for (const v of valores) {
        const op = document.createElement('option');
        op.value = v; op.textContent = v; // textContent/value: sin riesgo con comillas
        select.appendChild(op);
      }
      select.value = valores.includes(actual) ? actual : '';
    }

    function actualizarCategorias() {
      const cats = [...new Set(todosLosProductos.map(p => p.category).filter(Boolean))]
        .sort((a, b) => a.localeCompare(b, 'es'));
      llenarSelect($('filtro-categoria'), 'Todas las categorías', cats);
    }

    function actualizarSubcategorias() {
      const cat = $('filtro-categoria').value;
      const subs = [...new Set(
        todosLosProductos.filter(p => !cat || p.category === cat).map(p => p.sub_category).filter(Boolean)
      )].sort((a, b) => a.localeCompare(b, 'es'));
      llenarSelect($('filtro-subcategoria'), 'Todas las subcategorías', subs);
    }

    function filtrarProductos() {
      const texto = normalizar($('buscador').value).trim();
      const palabras = texto ? texto.split(/\s+/) : [];
      const cat = $('filtro-categoria').value;
      const sub = $('filtro-subcategoria').value;

      return todosLosProductos.filter(p =>
        (!cat || p.category === cat) &&
        (!sub || p.sub_category === sub) &&
        palabras.every(w => p._busqueda.includes(w))
      );
    }

    // ---------- Render ----------
    function renderizarProductos() {
      const filtrados = filtrarProductos();
      const totalProductos = filtrados.length;
      const totalPaginas = Math.max(1, Math.ceil(totalProductos / productosPorPagina));
      if (paginaActual > totalPaginas) paginaActual = totalPaginas;

      const inicio = (paginaActual - 1) * productosPorPagina;
      const fin = inicio + productosPorPagina;
      const productosPagina = filtrados.slice(inicio, fin);

      const sufijo = cargandoMas ? ' · cargando el resto...' : '';
      $('contador').textContent = (totalProductos === 0
        ? 'Mostrando 0 productos'
        : `Mostrando ${inicio + 1}–${Math.min(fin, totalProductos)} de ${totalProductos} productos (Página ${paginaActual} de ${totalPaginas})`) + sufijo;

      const grid = $('grid-productos');
      if (productosPagina.length === 0) {
        grid.innerHTML = '<p>No se encontraron productos con esos filtros.</p>';
        $('paginacion').innerHTML = '';
        return;
      }

      grid.innerHTML = productosPagina.map(prod => {
        const imgs = obtenerListaImagenes(prod.images);
        const imgUrl = imgs[0] || '';
        const tecnicas = formatearValor(prod.print_methods);
        const material = formatearValor(prod.material);

        return `
          <article class="card" data-id="${esc(prod.id)}">
            <div class="img-box">
              ${imgUrl ? `<img src="${esc(imgUrl)}" alt="${esc(prod.name)}" loading="lazy">` : '<span>Sin imagen</span>'}
              ${prod.category ? `<span class="cat-tag">${esc(prod.category)}</span>` : ''}
            </div>
            <div class="card-body">
              <div class="sku">SKU: ${esc(prod.sku || 'N/A')}</div>
              <h2 class="prod-title">${esc(prod.name || 'Sin nombre')}</h2>
              <div>${precioBoton(prod)}</div>
              <p class="prod-desc">${esc(prod.description)}</p>
              <div class="specs">
                ${material ? `<div><strong>Material:</strong> ${esc(material)}</div>` : ''}
                ${tecnicas ? `<div><strong>Técnica:</strong> ${esc(tecnicas)}</div>` : ''}
                ${prod.pieces_per_box ? `<div><strong>Piezas/caja:</strong> ${esc(prod.pieces_per_box)}</div>` : ''}
              </div>
              <div class="detail-cta">Ver ficha y fotos</div>
            </div>
          </article>`;
      }).join('');

      renderizarPaginacion(totalPaginas);
    }

    function renderizarPaginacion(totalPaginas) {
      const cont = $('paginacion');
      if (totalPaginas <= 1) { cont.innerHTML = ''; return; }

      let html = `<button class="page-btn" data-page="${paginaActual - 1}" ${paginaActual === 1 ? 'disabled' : ''}>← Anterior</button>`;
      const rango = 2;
      for (let i = 1; i <= totalPaginas; i++) {
        if (i === 1 || i === totalPaginas || (i >= paginaActual - rango && i <= paginaActual + rango)) {
          html += `<button class="page-btn ${i === paginaActual ? 'active' : ''}" data-page="${i}">${i}</button>`;
        } else if (i === paginaActual - rango - 1 || i === paginaActual + rango + 1) {
          html += `<span class="page-dots">...</span>`;
        }
      }
      html += `<button class="page-btn" data-page="${paginaActual + 1}" ${paginaActual === totalPaginas ? 'disabled' : ''}>Siguiente →</button>`;
      cont.innerHTML = html;
    }

    function cambiarPagina(n) {
      paginaActual = n;
      renderizarProductos();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // ---------- Modal ----------
    function abrirModal(idProducto) {
      const prod = porId.get(String(idProducto));
      if (!prod) return;

      const imgs = obtenerListaImagenes(prod.images);
      modalImgs = imgs;
      modalIdx = 0;
      modalProd = prod;
      $('zoom-hint').style.display = imgs.length ? '' : 'none';
      const imgPrincipal = $('modal-img-principal');
      const miniaturas = $('modal-miniaturas');

      if (imgs.length > 0) {
        imgPrincipal.src = imgs[0];
        imgPrincipal.alt = prod.name || 'Producto';
        imgPrincipal.style.display = 'block';
        miniaturas.innerHTML = imgs.length > 1 ? imgs.map((url, idx) => `
          <button class="thumb-btn ${idx === 0 ? 'active' : ''}" data-url="${esc(url)}">
            <img src="${esc(url)}" alt="Vista ${idx + 1}">
          </button>`).join('') : '';
      } else {
        imgPrincipal.removeAttribute('src');
        imgPrincipal.style.display = 'none';
        miniaturas.innerHTML = '<span style="font-size:0.85rem;color:#94a3b8;">Sin imágenes disponibles</span>';
      }

      const badges = [];
      if (prod.category) badges.push(`<span class="m-badge">${esc(prod.category)}</span>`);
      if (prod.sub_category) badges.push(`<span class="m-badge">${esc(prod.sub_category)}</span>`);
      $('modal-badges').innerHTML = badges.join('');

      pintarPrecioModal();

      $('modal-sku').textContent = `SKU: ${prod.sku || 'N/A'}`;
      $('modal-titulo').textContent = prod.name || 'Sin nombre';
      $('modal-descripcion').textContent = prod.description || 'Sin descripción disponible.';

      const filas = [
        { label: 'Colores disponibles', valor: formatearValor(prod.color) },
        { label: 'Área de impresión', valor: formatearValor(prod.print_area) },
        { label: 'Técnicas de impresión', valor: formatearValor(prod.print_methods) },
        { label: 'Material', valor: formatearValor(prod.material) },
        { label: 'Piezas por caja', valor: formatearValor(prod.pieces_per_box) }
      ].filter(f => f.valor !== '');

      $('modal-especificaciones').innerHTML = filas.length > 0
        ? filas.map(f => `
            <div class="spec-row">
              <span class="spec-label">${esc(f.label)}</span>
              <span class="spec-val">${esc(f.valor)}</span>
            </div>`).join('')
        : '<p style="font-size:0.85rem;color:#94a3b8;padding-top:10px;">Sin especificaciones adicionales.</p>';

      $('modal-detalle').classList.add('open');
      document.body.style.overflow = 'hidden';
    }

    function cerrarModal() {
      $('modal-detalle').classList.remove('open');
      document.body.style.overflow = '';
    }

    // ---------- Zoom de imágenes ----------
    function sincronizarModal(idx) {
      modalIdx = idx;
      if (!modalImgs[idx]) return;
      $('modal-img-principal').src = modalImgs[idx];
      document.querySelectorAll('#modal-miniaturas .thumb-btn').forEach((b, i) => b.classList.toggle('active', i === idx));
    }

    // Zoom al pasar el mouse sobre la imagen del detalle (solo equipos con mouse)
    (function () {
      const wrap = document.querySelector('.main-img-wrap');
      const img = $('modal-img-principal');
      const conMouse = window.matchMedia('(hover: hover)').matches;
      if (conMouse) {
        wrap.addEventListener('mousemove', (e) => {
          const r = wrap.getBoundingClientRect();
          img.style.transformOrigin = `${((e.clientX - r.left) / r.width) * 100}% ${((e.clientY - r.top) / r.height) * 100}%`;
          img.style.transform = 'scale(2)';
        });
        wrap.addEventListener('mouseleave', () => { img.style.transform = ''; });
      }
      wrap.addEventListener('click', () => { if (modalImgs.length) abrirVisor(modalIdx); });
    })();

    // Visor a pantalla completa: rueda, botones, doble clic, arrastre y pellizco
    const visor = $('visor'), escena = $('visor-escena'), visorImg = $('visor-img');
    const ZOOM_MAX = 8;
    const vz = { s: 1, x: 0, y: 0, i: 0 };
    const punteros = new Map();
    let pinchDist = 0, movido = false;

    const visorAbierto = () => visor.classList.contains('open');

    function acotar() {
      const r = escena.getBoundingClientRect();
      const mx = Math.max(0, (visorImg.offsetWidth * vz.s - r.width) / 2);
      const my = Math.max(0, (visorImg.offsetHeight * vz.s - r.height) / 2);
      vz.x = Math.min(mx, Math.max(-mx, vz.x));
      vz.y = Math.min(my, Math.max(-my, vz.y));
      if (vz.s <= 1) { vz.x = 0; vz.y = 0; }
    }

    function aplicarZoom() {
      acotar();
      visorImg.style.transform = `translate(${vz.x}px, ${vz.y}px) scale(${vz.s})`;
      $('visor-nivel').textContent = Math.round(vz.s * 100) + '%';
      escena.classList.toggle('ampliado', vz.s > 1);
    }

    function zoomEn(factor, cx, cy) {
      const r = escena.getBoundingClientRect();
      const px = (cx ?? r.left + r.width / 2) - (r.left + r.width / 2);
      const py = (cy ?? r.top + r.height / 2) - (r.top + r.height / 2);
      const ns = Math.min(ZOOM_MAX, Math.max(1, vz.s * factor));
      const k = ns / vz.s;
      vz.x = px - (px - vz.x) * k;
      vz.y = py - (py - vz.y) * k;
      vz.s = ns;
      aplicarZoom();
    }

    function resetZoom() { vz.s = 1; vz.x = 0; vz.y = 0; aplicarZoom(); }

    function mostrarEnVisor(i) {
      const n = modalImgs.length;
      if (!n) return;
      vz.i = (i + n) % n;
      visorImg.src = modalImgs[vz.i];
      $('visor-pie').textContent = n > 1 ? `${vz.i + 1} / ${n}` : '';
      $('visor-prev').style.display = $('visor-next').style.display = n > 1 ? '' : 'none';
      resetZoom();
    }

    function abrirVisor(i) {
      visor.classList.add('open');
      mostrarEnVisor(i);
    }

    function cerrarVisor() {
      visor.classList.remove('open');
      sincronizarModal(vz.i); // el detalle queda en la última imagen vista
    }

    $('visor-mas').addEventListener('click', () => zoomEn(1.5));
    $('visor-menos').addEventListener('click', () => zoomEn(1 / 1.5));
    $('visor-reset').addEventListener('click', resetZoom);
    $('visor-cerrar').addEventListener('click', cerrarVisor);
    $('visor-prev').addEventListener('click', () => mostrarEnVisor(vz.i - 1));
    $('visor-next').addEventListener('click', () => mostrarEnVisor(vz.i + 1));

    escena.addEventListener('wheel', (e) => {
      e.preventDefault();
      zoomEn(e.deltaY < 0 ? 1.2 : 1 / 1.2, e.clientX, e.clientY);
    }, { passive: false });

    escena.addEventListener('dblclick', (e) => {
      if (vz.s > 1) resetZoom(); else zoomEn(2.5, e.clientX, e.clientY);
    });

    escena.addEventListener('pointerdown', (e) => {
      escena.setPointerCapture(e.pointerId);
      punteros.set(e.pointerId, { x: e.clientX, y: e.clientY });
      movido = false;
      if (punteros.size === 2) {
        const [a, b] = [...punteros.values()];
        pinchDist = Math.hypot(a.x - b.x, a.y - b.y);
      }
      if (vz.s > 1) escena.classList.add('arrastrando');
    });

    escena.addEventListener('pointermove', (e) => {
      const previo = punteros.get(e.pointerId);
      if (!previo) return;
      const nuevo = { x: e.clientX, y: e.clientY };
      if (Math.hypot(nuevo.x - previo.x, nuevo.y - previo.y) > 2) movido = true;

      if (punteros.size === 2) {
        punteros.set(e.pointerId, nuevo);
        const [a, b] = [...punteros.values()];
        const d = Math.hypot(a.x - b.x, a.y - b.y);
        if (pinchDist > 0) zoomEn(d / pinchDist, (a.x + b.x) / 2, (a.y + b.y) / 2);
        pinchDist = d;
      } else if (vz.s > 1) {
        vz.x += nuevo.x - previo.x;
        vz.y += nuevo.y - previo.y;
        punteros.set(e.pointerId, nuevo);
        aplicarZoom();
      } else {
        punteros.set(e.pointerId, nuevo);
      }
    });

    const soltar = (e) => {
      // Con la captura del puntero, e.target siempre es la escena: se mira qué hay realmente bajo el cursor
      const eraClicSobreFondo = punteros.size === 1 && !movido && e.type === 'pointerup' &&
        document.elementFromPoint(e.clientX, e.clientY) === escena;
      punteros.delete(e.pointerId);
      pinchDist = 0;
      if (!punteros.size) escena.classList.remove('arrastrando');
      if (eraClicSobreFondo) cerrarVisor();
    };
    escena.addEventListener('pointerup', soltar);
    escena.addEventListener('pointercancel', soltar);

    window.addEventListener('resize', () => { if (visorAbierto()) aplicarZoom(); });

    // ---------- Eventos (delegación, sin onclick en línea) ----------
    $('grid-productos').addEventListener('click', (e) => {
      if (e.target.closest('.btn-precio')) { alPulsarPrecio(); return; }
      const card = e.target.closest('.card');
      if (card) abrirModal(card.dataset.id);
    });

    $('paginacion').addEventListener('click', (e) => {
      const btn = e.target.closest('[data-page]');
      if (btn && !btn.disabled) cambiarPagina(Number(btn.dataset.page));
    });

    $('modal-miniaturas').addEventListener('click', (e) => {
      const btn = e.target.closest('.thumb-btn');
      if (!btn) return;
      const idx = modalImgs.indexOf(btn.dataset.url);
      sincronizarModal(idx >= 0 ? idx : 0);
    });

    $('modal-precio').addEventListener('click', (e) => { if (e.target.closest('.btn-precio')) alPulsarPrecio(); });
    $('dlg-ok').addEventListener('click', confirmarTextoPrecios);
    $('dlg-cancelar').addEventListener('click', cerrarDialogoPrecios);
    $('dlg-precio').addEventListener('click', (e) => { if (e.target.id === 'dlg-precio') cerrarDialogoPrecios(); });
    $('dlg-texto').addEventListener('keydown', (e) => {
      if (e.key === 'Enter') confirmarTextoPrecios();
      if (e.key === 'Escape') { e.stopPropagation(); cerrarDialogoPrecios(); }
    });

    $('btn-cerrar-modal').addEventListener('click', cerrarModal);
    $('modal-detalle').addEventListener('click', (e) => { if (e.target.id === 'modal-detalle') cerrarModal(); });

    document.addEventListener('keydown', (e) => {
      if ($('dlg-precio').classList.contains('open')) return;
      if (visorAbierto()) {
        if (e.key === 'Escape') cerrarVisor();
        else if (e.key === 'ArrowLeft') mostrarEnVisor(vz.i - 1);
        else if (e.key === 'ArrowRight') mostrarEnVisor(vz.i + 1);
        else if (e.key === '+' || e.key === '=') zoomEn(1.5);
        else if (e.key === '-') zoomEn(1 / 1.5);
        else if (e.key === '0') resetZoom();
        return;
      }
      if (e.key === 'Escape') cerrarModal();
    });

    // Filtros: todo en memoria, sin volver a descargar
    $('buscador').addEventListener('input', () => {
      clearTimeout(timerBusqueda);
      timerBusqueda = setTimeout(() => { paginaActual = 1; renderizarProductos(); }, 150);
    });

    $('filtro-categoria').addEventListener('change', () => {
      paginaActual = 1;
      actualizarSubcategorias();
      renderizarProductos();
    });

    $('filtro-subcategoria').addEventListener('change', () => { paginaActual = 1; renderizarProductos(); });

    $('por-pagina').addEventListener('change', (e) => {
      productosPorPagina = Number(e.target.value);
      paginaActual = 1;
      renderizarProductos();
    });

    $('chk-dups').addEventListener('change', () => { paginaActual = 1; aplicarDatos(); });

    // Solo se vuelve a descargar al pedirlo
    $('btn-actualizar').addEventListener('click', obtenerProductos);

    // Carga inicial
    obtenerProductos();
  </script>
</body>
</html>
