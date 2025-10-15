# -mobile-pedometer
<!DOCTYPE html>
  <html lang="en">
  <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Mobile Pedometer</title>
      <style>
          /* Mobile-first responsive layout */
          body {
              font-family: Arial, sans-serif;
              padding: 20px;
              max-width: 600px;
              margin: 0 auto;
          }

          .card {
              background: #f5f5f5;
              border-radius: 10px;
              padding: 20px;
              margin-bottom: 20px;
              box-shadow: 0 2px 5px rgba(0,0,0,0.1);
          }

          .data-row {
              display: flex;
              justify-content: space-between;
              margin: 10px 0;
          }
      </style>
  </head>
  <body>
      <div class="card">
          <h2>Pedometer</h2>
          <div class="data-row">
              <span>Steps:</span>
              <span id="stepCount">0</span>
          </div>
          <div class="data-row">
              <span>Distance (m):</span>
              <span id="distance">0</span>
          </div>
      </div>

      <div class="card">
          <h2>Location & Weather</h2>
          <div id="location">Fetching location...</div>
          <div id="weather">Loading weather...</div>
      </div>

      <script>
          //Pedometer core logic
          class Pedometer {
              constructor() {
                  this.stepCount = 0;
                  this.lastAcceleration = 0;
                  this.threshold = 10; //Adjust sensitivity
                  this.stepLength = 0.7; // Average step length (meters)

                  this.initMotionSensor();
              }

              initMotionSensor() {
                  if (typeof DeviceMotionEvent !== 'undefined' &&
                      typeof DeviceMotionEvent.requestPermission === 'function') {
                      this.handlePermission();
                  } else {
                      window.addEventListener('devicemotion', this.handleMotion.bind(this));
                  }
              }

              async handlePermission() {
                  try {
                      const permission = await DeviceMotionEvent.requestPermission();
                      if (permission === 'granted') {
                          window.addEventListener('devicemotion', this.handleMotion.bind(this));
                      }
                  } catch (error) {
                      console.error('Device motion permission error:', error);
                  }
              }

              handleMotion(event) {
                  const acceleration = event.accelerationIncludingGravity;
                  const delta = Math.abs(acceleration.y - this.lastAcceleration);

                  if (delta > this.threshold) {
                      this.stepCount++;
                      this.updateDisplay();
                  }

                  this.lastAcceleration = acceleration.y;
              }

              updateDisplay() {
                  document.getElementById('stepCount').textContent = this.stepCount;
                  document.getElementById('distance').textContent =
                      Math.round(this.stepCount * this.stepLength);
              }
          }

          //Geolocation and weather functions
          class GeoWeather {
              constructor() {
                  this.weatherAPI = 'https://api.open-meteo.com/v1/forecast';
                  this.initLocation();
              }

              async initLocation() {
                  if (!navigator.geolocation) return;

                  try {
                      const position = await new Promise((resolve, reject) => {
                          navigator.geolocation.getCurrentPosition(resolve, reject);
                      });

                      this.updateLocation(position);
                      this.fetchWeather(position.coords);
                  } catch (error) {
                      document.getElementById('location').textContent =
                          'Location access denied';
                  }
              }

              updateLocation(position) {
                  const { latitude, longitude } = position.coords;
                  document.getElementById('location').innerHTML = `
                      Lat: ${latitude.toFixed(4)}<br>
                      Lon: ${longitude.toFixed(4)}
                  `;
              }

              async fetchWeather(coords) {
                  try {
                      const url = `${this.weatherAPI}?latitude=${coords.latitude}&longitude=${coords.longitude}&current_weather=true`;
                      const response = await fetch(url);
                      const data = await response.json();

                      document.getElementById('weather').textContent =
                          `${data.current_weather.temperature}°C,
                          ${data.current_weather.weathercode}`;
                  } catch (error) {
                      document.getElementById('weather').textContent =
                          'Weather data unavailable';
                  }
              }
          }

          //Initialize application
          new Pedometer();
          new GeoWeather();
      </script>
  </body>
  </html>
