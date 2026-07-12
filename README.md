<!DOCTYPE html>
<html>
<head>
    <title>Weather Dashboard</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #e3f2fd;
            text-align: center;
            padding: 30px;
        }

        .container {
            background: white;
            max-width: 400px;
            margin: auto;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 0 10px gray;
        }

        input {
            padding: 10px;
            width: 70%;
            border-radius: 5px;
            border: 1px solid gray;
        }

        button {
            padding: 10px;
            background: #1976d2;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #0d47a1;
        }

        #weather {
            margin-top: 20px;
            font-size: 18px;
        }

        .error {
            color: red;
        }
    </style>
</head>

<body>

<div class="container">
    <h1>Weather Dashboard</h1>

    <input type="text" id="city" placeholder="Enter city name">
    <button onclick="getWeather()">Search</button>

    <div id="weather"></div>
</div>


<script>
async function getWeather() {

    let city = document.getElementById("city").value;
    let weatherBox = document.getElementById("weather");

    if(city === "") {
        weatherBox.innerHTML = 
        "<p class='error'>Please enter city name</p>";
        return;
    }

    const apiKey = "YOUR_API_KEY";

    const url =
    `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;

    try {

        let response = await fetch(url);

        if(!response.ok) {
            throw new Error("City not found");
        }

        let data = await response.json();

        weatherBox.innerHTML = `
            <h2>${data.name}</h2>
            <p>Temperature: ${data.main.temp} °C</p>
            <p>Humidity: ${data.main.humidity}%</p>
            <p>Weather: ${data.weather[0].description}</p>
            <p>Wind Speed: ${data.wind.speed} m/s</p>
        `;

    }

    catch(error) {

        weatherBox.innerHTML =
        `<p class="error">${error.message}</p>`;
    }
}
</script>

</body>
</html>