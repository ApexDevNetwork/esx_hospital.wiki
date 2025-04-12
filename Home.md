# 🛠️ Configuración - `config.lua` (ADN Hospital)

Este documento describe todas las opciones disponibles en el archivo `config.lua` del recurso `adn_hospital`.

---

## 🗣️ Idioma

```lua
Config.Locale = 'en'
```

Define el idioma del script. Usa los archivos de localización dentro de locales/.
Valores posibles:
```lua
'en' – Inglés

'es' – Español
```
💵 Precio de la cura
```lua
Config.Price = 500
```
Precio que el jugador deberá pagar para ser curado completamente al interactuar con el NPC médico.

##📍 Zonas e indicadores
Tipo de marcador
```lua
Config.MarkerType = 1
```
Tipo de marcador que se dibuja sobre el suelo (basado en tipos de FiveM).
Ej: 1 es un cilindro simple.

Distancia de dibujo
```lua
Config.DrawDistance = 100.0
```
Distancia máxima desde la cual se puede ver el marcador.

Tamaño del marcador
```lua
Config.MarkerSize = {x = 2.0, y = 2.0, z = 1.0}
```
Escala del marcador en los ejes X, Y, Z.

Color del marcador
```lua
Config.MarkerColor = {r = 102, g = 102, b = 204}
```
Color RGB del marcador en el suelo.

## 🗺️ Blip del hospital (mapa)

```lua
Config.BlipHospital = {
	Sprite = 403,
	Color = 2,
	Display = 2,
	Scale = 1.0
}
```
Parámetros del icono del mapa (blip):

Sprite: Ícono del blip

Color: Color del ícono

Display: Tipo de visualización (2 = en mapa y minimapa)

Scale: Tamaño del blip

Mostrar solo a desempleados o bandas
```lua
Config.EnableUnemployedOnly = false
```
Si es true, los blips solo se mostrarán a jugadores con el trabajo unemployed o gang.

Mostrar blips en el mapa
```lua
Config.EnableBlips = true
```
Activa o desactiva por completo la creación de blips en el mapa.

Mostrar NPCs médicos
```lua
Config.EnablePeds = true
```
Si es true, se generarán NPCs médicos (s_m_m_doctor_01) en cada ubicación.

## 📌 Localizaciones
```lua
Config.Locations = {
	{ x = 341.64, y = -1399.43, z = 31.51, heading = 43.92 },
	...
}
```
Lista de puntos donde se colocarán marcadores, blips y NPCs. Cada punto define:

x, y, z: coordenadas

`heading`: dirección hacia la que mirará el NPC

⚙️ Zonas (generadas automáticamente)
```lua
Config.Zones = {}
```
No modificar manualmente.
Este campo es autogenerado por el script con base en Config.Locations.
