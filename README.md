<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>CityBus Tracker (PWA)</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    html,body,#map { height:100%; margin:0; padding:0; }
    #topbar { position: absolute; z-index: 2000; left:8px; top:8px; background:rgba(255,255,255,0.95);
             padding:8px 12px; border-radius:8px; box-shadow:0 2px 6px rgba(0,0,0,0.2); font-family:sans-serif;}
    .bus-item { font-size:13px; margin-top:6px; }
  </style>

  <!-- Leaflet CSS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    integrity="sha384-something" crossorigin=""/>
</head>
<body>
  <div id="map"></div>
  <div id="topbar">
    <strong>CityBus Live</strong><br>
    <small id="status">Connecting...</small>
    <div id="list"></div>
  </div>

  <!-- Firebase App (modular) -->
  <script type="module">
  // ==== CONFIGURE: paste your Firebase config here ====
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "SENDER_ID",
    appId: "APP_ID"
  };
  // ====================================================

  import { initializeApp } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js";
  import { getDatabase, ref, onValue } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-database.js";

  // init firebase
  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);

  // init Leaflet map
  const L = (await import('https://unpkg.com/leaflet@1.9.4/dist/leaflet-src.esm.js')).default;
  const map = L.map('map').setView([21.1458,79.0882], 13); // default center (change as needed)

  // OpenStreetMap tiles (read tile policy if production). Good for prototyping. 
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map);

  const markers = {}; // busId -> marker

  const listEl = document.getElementById('list');
  const statusEl = document.getElementById('status');

  // listen to /buses
  const busesRef = ref(db, 'buses');
  onValue(busesRef, (snapshot) => {
    const data = snapshot.val() || {};
    statusEl.textContent = 'Connected — ' + Object.keys(data).length + ' buses';
    listEl.innerHTML = '';

    // update or add markers
    Object.entries(data).forEach(([busId, b]) => {
      const lat = parseFloat(b.lat);
      const lng = parseFloat(b.lng);
      if (!isFinite(lat) || !isFinite(lng)) return;

      const popupHtml = `
        <strong>${busId}</strong><br>
        ETA: ${b.eta||'—'}<br>
        Occupancy: ${b.occupancy||'N/A'}<br>
        Updated: ${new Date(b.timestamp||0).toLocaleTimeString()}
      `;

      if (!markers[busId]) {
        const m = L.marker([lat, lng], {title: busId}).addTo(map).bindPopup(popupHtml);
        markers[busId] = m;
      } else {
        markers[busId].setLatLng([lat, lng]).setPopupContent(popupHtml);
      }

      // add to small list
      const div = document.createElement('div');
      div.className = 'bus-item';
      div.innerHTML = `<strong>${busId}</strong> — ${lat.toFixed(4)}, ${lng.toFixed(4)} <small>· ${b.occupancy||'—'}</small>`;
      listEl.appendChild(div);
    });

    // remove missing markers
    Object.keys(markers).forEach(id=>{
      if (!data[id]) {
        map.removeLayer(markers[id]);
        delete markers[id];
      }
    });
  }, (err)=> {
    statusEl.textContent = 'Realtime DB error';
    console.error(err);
  });

  // optional: request and show current location of user
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(pos=>{
      const lat = pos.coords.latitude, lng = pos.coords.longitude;
      map.setView([lat,lng], 14, {animate:true});
    }, ()=>{/*ignore*/});
  }
  </script>
</body>
</html>
