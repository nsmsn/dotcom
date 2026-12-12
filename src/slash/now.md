---
title: Now
description: Current status, activity, weather, books, and music.
---

# Now

<div class="container-small">
<script async src="https://status.lol/nsmsn.js?time&link" ></script>
</div>

&nbsp;

Currently:

- working with an awesome digital experience team
- raising a preschooler with [Eleanor](https://eleanoraldrich.com)
- enjoying the final year of my thirties 🎢

&nbsp;

## 📍 ABQ NM USA
<script>
  const apiKey = '1b98106d1e9ae98f5a526a0f18b73062';
  const cityId = '5454711';
  const apiUrl = `https://api.openweathermap.org/data/2.5/weather?id=${cityId}&appid=${apiKey}&units=imperial`;

  fetch(apiUrl)
    .then(response => response.json())
    .then(data => {
      const temp = Math.round(data.main.temp); // Round temperature to nearest whole number
      const description = data.weather[0].description;
      const city = data.name;
      // Determine the icon
            let icon = '';
            if (description.includes('sun') || description.includes('clear')) {
                icon = '☀️';
            } else if (description.includes('cloud')) {
                icon = '☁️';
            } else if (description.includes('snow')) {
                icon = '❄️'; 
            } else if (description.includes('fog')) {
                icon = '🌫️';        
            } else if (description.includes('wind')) {
                icon = '🪁';
            } else if (description.includes('rain') || description.includes('shower')) {
                icon = '🌧️';
            } else if (description.includes('dust')) {
                icon = '░░';
            }
      document.getElementById('weather').innerHTML = `${icon} <strong>Weather in ${city}:</strong> ${temp}°F, ${description}`;
    })
    .catch(error => console.error('Error fetching weather data:', error));
</script>
<div id="weather"></div>
<small>(<a href="https://openweathermap.org/city/5454711">Forecast by OpenWeather</a>)</small>

<p class="padding-top">The <a href="https://en.wikipedia.org/wiki/Albuquerque%2C_New_Mexico)">Duke City</a> has been home since 2023.</p> 


&nbsp;

## 📚 Reading

- [After Black Lives Matter](https://app.thestorygraph.com/books/a726fb89-bb72-4bcf-9c82-40c334006b3d) by Cedric Johnson
- [Here Where We Live Is Our Country: The Story of the Jewish Bund ](https://app.thestorygraph.com/books/0235cbf4-e8ea-496b-89c8-0c04f276aa37) by Molly Crabapple
- [Capital, Volume 1](https://app.thestorygraph.com/books/9260f7ea-2e06-4e00-90d6-0b9e69f11bd1) by Karl Marx 
- [A Companion to Marx's Capital](https://app.thestorygraph.com/books/597e3e5b-f02b-4d88-9411-9906cb71439d) by David Harvey

&nbsp;

## 🎧 Listening

<a href="https://libre.fm/user/nsmsn/"><img src="https://libre.fm/user/nsmsn/now" alt="Libre.fm recent tracks" loading="lazy" style="width: 100%; max-width: 320px; height: auto;"></a>

Music I listen to throughout the day is captured with [Libre.fm](https://libre.fm/user/nsmsn) and [Last.fm](https://www.last.fm/user/nsmsn).
&nbsp;

<small>
This page uses a few third-party widgets and APIs to display my current status, weather, and music.<br />
<em>Last manually updated December 11, 2026.</em>
</small>

&nbsp;

<small>
Inspired by Derek Sivers’ <a href="https://nownownow.com/about">nownownow.com</a>. This page has its own <a href="https://nownownow.com/p/Mu02">profile</a>, too.
</small>

&nbsp;