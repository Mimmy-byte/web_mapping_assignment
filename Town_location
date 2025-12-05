<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Nearest Town</title>

    <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />

    <style>
        html, body {
            height: 100%;
            margin: 0;
            padding: 0;
        }

        #map {
            height: 500px !important;
            width: 100%;
            background: lightgrey;
        }

        .container {
            padding: 20px;
        }
    </style>
</head>

<body>

<div class="container">
    <h2>Nearest Town Finder</h2>

    <label>Latitude: <input type="text" id="lat"></label><br><br>
    <label>Longitude: <input type="text" id="lon"></label><br><br>
    <button onclick="findTown()">Find Nearest Town</button>

    <p id="result" style="font-weight:bold;"></p>
</div>

<div id="map"></div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>

<script>
    // Initialize map
    var map = L.map('map').setView([0, 0], 2);

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '© OpenStreetMap contributors'
    }).addTo(map);

    var marker;

    function findTown() {
        var lat = parseFloat(document.getElementById("lat").value);
        var lon = parseFloat(document.getElementById("lon").value);

        if (isNaN(lat) || isNaN(lon)) {
            document.getElementById("result").innerText = "Invalid coordinates.";
            return;
        }

        // ✅ FIXED FETCH URL
        fetch('https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lon}&format=json')
            .then(res => res.json())
            .then(data => {
                let town = data.address?.town || data.address?.city || data.address?.village || "Unknown";

                document.getElementById("result").innerText = "Nearest town: " + town;

                if (marker) map.removeLayer(marker);
                marker = L.marker([lat, lon]).addTo(map)
                    .bindPopup(town)
                    .openPopup();

                map.setView([lat, lon], 12);
            });
    }
</script>

</body>
</html>
