# Track-location-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IP Location Tracker</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 20px; }
        #location { margin-top: 20px; font-size: 18px; }
    </style>
</head>
<body>
    <h1>IP-Based Location Tracker</h1>
    <p>This page estimates your location based on your IP address.</p>
    <button onclick="getLocation()">Track My Location</button>
    <div id="location"></div>

    <script>
        async function getLocation() {
            try {
                const response = await fetch('https://ipapi.co/json/');
                const data = await response.json();
                document.getElementById('location').innerHTML = `
                    <p><strong>IP Address:</strong> ${data.ip}</p>
                    <p><strong>City:</strong> ${data.city}</p>
                    <p><strong>Region:</strong> ${data.region}</p>
                    <p><strong>Country:</strong> ${data.country_name}</p>
                    <p><strong>Latitude:</strong> ${data.latitude}</p>
                    <p><strong>Longitude:</strong> ${data.longitude}</p>
                `;
            } catch (error) {
                document.getElementById('location').innerHTML = '<p>Error fetching location data.</p>';
            }
        }
    </script>
</body>
</html>
