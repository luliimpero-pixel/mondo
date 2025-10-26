<!doctype html>
<html lang="it">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Mappa mondiale 2D – Stati cliccabili</title>
<style>
:root{--bg:#0b1020;--land:#e6e8ee;--sea:#0f1a3a;--hover:#7aa5ff;--stroke:#131c3a;--accent:#ffffff}
html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--sea),#0b1430);font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,sans-serif;color:#e9ecf1}
.wrap{max-width:1100px;margin:0 auto;padding:20px}
h1{font-size:20px;font-weight:600;margin:0 0 10px}
.bar{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
input[type="search"]{flex:1;min-width:240px;padding:10px 12px;border-radius:12px;border:1px solid #2a365a;background:#0f1a3a;color:#dfe6ff}
.btn{padding:10px 14px;border-radius:12px;border:1px solid #2a365a;background:#0f1a3a;color:#dfe6ff;cursor:pointer}
.card{margin-top:12px;padding:10px 12px;border:1px solid #233056;border-radius:14px;background:rgba(14,22,46,.6);backdrop-filter:blur(4px)}
svg{width:100%;height:auto;display:block;border-radius:16px;box-shadow:0 8px 30px rgba(0,0,0,.35)}
.country{fill:var(--land);stroke:var(--stroke);stroke-width:.5;vector-effect:non-scaling-stroke;cursor:pointer;transition:fill .15s ease}
.country:hover{fill:var(--hover)}
.graticule{fill:none;stroke:#223055;stroke-width:.5;opacity:.5}
.glow{filter:url(#glow)}
.tooltip{position:fixed;pointer-events:none;z-index:10;background:#0f1a3a;border:1px solid #2a365a;color:#e6ebff;padding:8px 10px;border-radius:10px;font-size:12px;opacity:0;transform:translateY(-4px);transition:opacity .12s ease, transform .12s ease}
.legend{font-size:12px;opacity:.85}
.notice{font-size:12px;opacity:.8;margin-top:6px}
a, a:visited{color:#cfe0ff}
</style>
</head>
<body>
<div class="wrap">
<h1>Mappa mondiale 2D – Stati cliccabili</h1>
<div class="bar">
<input id="search" type="search" placeholder="Cerca Stato (es. Italy, Deutschland, España, United States)" />
<button class="btn" id="reset">Reset</button>
</div>
<div class="card legend">Clicca uno Stato per aprire la relativa pagina prodotti. Modifica la funzione <code>linkFor(iso3)</code> per cambiare gli URL.</div>
<div id="map"></div>
<div class="notice">Dati confini: <a href="https://github.com/topojson/world-atlas" target="_blank" rel="noopener">world-atlas</a>. Proiezione: Natural Earth. Tutto in un unico file, può essere hostato e incorporato via iFrame in Google Sites.</div>
</div>
<div class="tooltip" id="tip"></div>


<!-- D3 + TopoJSON dai CDN -->
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script src="https://cdn.jsdelivr.net/npm/topojson-client@3"></script>
<script>
(async function(){
// ======== CONFIGURA QUI I LINK PER STATO ========
// Mappa ISO3 → URL prodotto. Se non presente, usa fallback.
const LINKS = {
// Esempi:
// "ITA": "https://tuodominio.com/prodotti?origine=italy",
// "GHA": "https://tuodominio.com/cacao/ghana",
// "CIV": "https://tuodominio.com/cacao/costa-d-avorio",
};
const DEFAULT_URL = (iso3, name) => `https://example.com/prodotti?origine=${iso3}`;
function linkFor(iso3, name){ return LINKS[iso3] || DEFAULT_URL(iso3, name); }


// ======== CARICAMENTO DATI ========
const atlasUrl = "https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json";
const namesUrl = "https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.tsv"; // id→name
const [topology, tsv] = await Promise.all([
fetch(atlasUrl).then(r=>r.json()),
fetch(namesUrl).then(r=>r.text())
]);


// Parse nomi e ISO3
const rows = tsv.trim().split(/\n+/).map(line=>{
const [id,name,iso3] = line.split("\t");
return {id:+id, name, iso3};
});
const byId = new Map(rows.map(r=>[r.id, r]));


const {feature} = topojson;
const countries = feature(topology, topology.objects.countries);


// ======== SVG ========
const width = 1000;
const height = 560;
const projection = d3.geoNaturalEarth1().fitSize([width, height], countries);
const path = d3.geoPath(projection);


const svg = d3.select('#map').append('svg')
.attr('viewBox', `0 0 ${width} ${height}`)
.attr('aria-label','Mappa mondiale 2D, Stati cliccabili');


// Effetto alone esterno
const defs = svg.append('defs');
const filter = defs.append('filter').attr('id','glow');
filter.append('feGaussianBlur').attr('stdDeviation', 6).attr('result','blur');
const feMerge = filter.append('feMerge');
feMerge.append('feMergeNode').attr('in','blur');
</html># mondo
