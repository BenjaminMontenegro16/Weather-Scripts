# 🌤️ Weather CLI - Multi-City Edition

A simple Python CLI that fetches real-time weather data from the [OpenWeatherMap API](https://openweathermap.org/api) and gives you clothing suggestions based on the current temperature. Three cities, one repo.

---

## 📁 Project Structure

```
weather-cli/
├── weather_la.py        # Los Angeles, US (°F)
├── weather_ddm.py       # Dos de Mayo, AR (°C)
├── weather_posadas.py   # Posadas, AR (°C)
└── README.md
```

---

## 🏙️ Scripts

### `weather_la.py` — Los Angeles, US
Fetches temperature in **Fahrenheit** and gives clothing advice for LA weather.

| Range (°F) | Advice |
|---|---|
| ≥ 104 | Don't even try to go outside, it's boiling! |
| 86 – 102 | It's really hot, but you can still go outside :) |
| 68 – 84 | Really normal day, go out if you want! |
| 50 – 66 | It's a little cold, but you can still go outside! |
| 32 – 48 | It's incredibly cold, go really sheltered! |
| 14 – 30 | It's freezing, maybe it's snowing, go skiing |

---

### `weather_ddm.py` — Dos de Mayo, Misiones, AR
Fetches temperature in **Celsius**, responses in Spanish 🇦🇷

| Range (°C) | Advice |
|---|---|
| ≥ 40 | No salgas ni a gancho! |
| 30 – 39 | Esta re caliente, bermuda y remera, si o si! |
| 20 – 29 | Dia normalito, sali como quieras :) |
| 10 – 19 | Bastante frio che, sali con campera y pantalon |
| 0 – 9 | Esta reee frio, sali con un camperon! |
| -10 – -1 | Ola Polar si o si, trata de ni salir! |

---

### `weather_posadas.py` — Posadas, Misiones, AR
Same as above but for the capital of Misiones. Also in Spanish 🇦🇷

| Range (°C) | Advice |
|---|---|
| ≥ 40 | No se vio en años esto, quedate en casa con el aire! |
| 30 – 39 | Esta re caliente, bermuda y remera, si o si! |
| 20 – 29 | Dia normalito, sali como quieras :) |
| 10 – 19 | Bastante frio che, sali con campera y pantalon |
| 0 – 9 | Esta reee frio, sali con un camperon! |
| -10 – -1 | Ola Polar 100%, trata de ni salir! |

---

## ⚙️ Requirements

- Python 3.x
- `requests` library

Install the dependency:
```bash
pip install requests
```

---

## 🚀 Usage

Run any of the three scripts directly:

```bash
python weather_la.py
python weather_ddm.py
python weather_posadas.py
```

Example output:
```
La temperatura en Dos de Mayo es de: 28.4°C
Dia normalito, sali como quieras :)
```

---

## 🔑 API

This project uses the [OpenWeatherMap Current Weather API](https://openweathermap.org/current).  
You'll need a free API key from their website. Replace the `appid` value in each script with your own key.

```python
response = requests.get(
    "https://api.openweathermap.org/data/2.5/weather"
    "?q=YOUR_CITY&appid=YOUR_API_KEY&units=metric"
)
```

---

## 🛠️ Built With

- [Python](https://www.python.org/)
- [Requests](https://docs.python-requests.org/)
- [OpenWeatherMap API](https://openweathermap.org/api)
