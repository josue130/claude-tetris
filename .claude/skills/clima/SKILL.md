---
name: clima
description: Obtiene el clima actual y el pronóstico de los próximos días para una ciudad (o la ubicación local por IP). Úsala cuando el usuario pida el clima, la temperatura, si va a llover o el pronóstico.
argument-hint: "[ciudad]"
allowed-tools: Bash(curl *)
---

# Clima

Consulta el clima con [wttr.in](https://wttr.in) (gratis, sin API key).

## Pasos

1. Ubicación: usa `$ARGUMENTS` si viene. Si está vacío, deja la ubicación vacía (wttr.in detecta por IP). Si el usuario quiere precisión, pídele la ciudad.
2. Reemplaza espacios por `+` en la ciudad (ej. `Mexico+City`). No envíes datos personales, solo la ciudad.
3. Ejecuta:

```bash
curl -s "https://wttr.in/<ciudad>?format=j1&lang=es"
```

4. Si falla o devuelve algo que no es JSON (ej. error 500), usa el respaldo Open-Meteo (abajo). Si también falla, reporta el error y sugiere otra ciudad. No inventes datos.

## Respaldo: Open-Meteo (sin API key)

Requiere ciudad (sin ciudad, pídela). Indica en la salida que usaste Open-Meteo.

1. Geocodifica y toma `results[0]` (`latitude`, `longitude`, `name`, `country`):

```bash
curl -s "https://geocoding-api.open-meteo.com/v1/search?name=<ciudad>&count=1&language=es"
```

2. Pronóstico:

```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=<lat>&longitude=<lon>&current=temperature_2m,apparent_temperature,relative_humidity_2m,wind_speed_10m,weather_code&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&forecast_days=3&timezone=auto"
```

Mapeo a formato de salida: `current.temperature_2m`, `apparent_temperature`, `relative_humidity_2m`, `wind_speed_10m` (km/h); `daily.*[0..2]` para min/max/lluvia.
Descripción desde `weather_code` (WMO): 0 despejado; 1–3 nublado parcial; 45/48 niebla; 51–57 llovizna; 61–67 lluvia; 71–77 nieve; 80–82 chubascos; 95–99 tormenta.

## Campos útiles del JSON

- `nearest_area[0].areaName[0].value` y `.country[0].value`: lugar detectado
- `current_condition[0]`: `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `precipMM`, `lang_es[0].value` (descripción)
- `weather[0..2]`: `date`, `mintempC`, `maxtempC`, `hourly[].chanceofrain`

## Formato de salida

Responde en español, conciso:

```
📍 <ciudad, país>
Ahora: <temp>°C (sensación <x>°C), <descripción>, humedad <x>%, viento <x> km/h
Hoy: <min>–<max>°C, lluvia <x>%
Mañana: <min>–<max>°C, lluvia <x>%
Pasado: <min>–<max>°C, lluvia <x>%
```

Para lluvia usa el máximo de `chanceofrain` del día. Añade una línea de consejo solo si aplica (paraguas, abrigo).
