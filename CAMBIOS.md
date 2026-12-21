# Registro de cambios – Keo Optimizado

## 20 de diciembre de 2026 (tercera ronda)

### Eclipse (perfil High + ajustes que casi no se notan)
Archivo: shaderpacks/Eclipse-Shader-Unstable.zip.txt
- Neblina general 1.0 → 0.5 y bruma lejana 1.0 → 0.5 (menos fog, a pedido).
- Neblina del borde de chunks: OFF (además tapaba el paisaje de Voxy).
- Luz de colores dentro de la neblina: OFF.
- Muestras de neblina volumétrica 8 → 6.
- Sombra del terreno sobre las nubes: OFF.
- Simulación de ondas del agua: 60 → 30 fps, distancia 2 → 1.
- Rayos de oclusión ambiental 4 → 3.
- Resolución de sombras 2560 → 2048.
- Resultado medido: ~69 FPS a mediodía despejado con todo el modpack.

### Mods nuevos
- Icy's Better Horses (+ Modonomicon; GeckoLib ya estaba).
- Horsing Around (hambre visible montando, teletransportar animales).
- InteractiveStuff (versión Fabric, funciona con Connector).

### Texturas nuevas
- **Move Those Hands 1.3.2** en lugar de Punchy refined (archivo bajado por el usuario, revisado: solo animaciones json y sonidos).
- **CutMark: espada y pala 3D**, adaptadas a 1.21.1 a partir del pack original (revisado: solo modelos/texturas; el .lua es de Hold My Items y no se usa). Las piezas con giros no permitidos en 1.21.1 se giran con el sistema de NeoForge para que queden idénticas.
- **Fresh Skeleton Physics 1.2.0** (versión de 1.21.2–1.21.8 adaptada a 1.21.1) con las texturas de esqueleto de Faithful 32x, para que no choque con las de Mobs Refreshed. El Wither sigue siendo el de Boss Refreshed.

### Subtle Effects de vuelta
- Reinstalado (1.15.3). Probado con F5 de pie y montado: ya no se cierra (el choque era con algo que ya salió, probablemente Punchy refined, Fast Sounds o Enchanted Timber).

### Pruebas de rendimiento (Eclipse High, mediodía despejado, base ~70 FPS)
Sube al apagar: Eclipse +77 · KJ Foliage + Rustling juntos +46 (KJ solo ~+17, Rustling solo ~+15) · Fresh Animations (EMF/ETF) ~+21 · Let it snow/Atmospherics/FWA/Living Wind juntos ~+20 · texturas 3D ~+14 · Voxy ~+13 · mods de cámara ~+12 · Essential ~+9.
Sin efecto medible: Subtle Effects, Sound Physics, Presence Footsteps, Continuity/CIT.
No se quitó nada.

### KJ Foliage quitado (a pedido); Rustling Leaves se queda
- Con Eclipse High: de ~70 a ~95 FPS en el mismo lugar.
- Comparación de Voxy (sin KJ, 512 chunks): Voxy nuevo + SeedGen ~94 (dos pruebas: 88 y 100), Voxy nuevo sin SeedGen ~105, Voxy viejo + World Gen V2 ~87, Voxy viejo solo ~89. Las diferencias están dentro de lo que varía entre pruebas: el Voxy nuevo no es el culpable. Se deja el actual.

### 21-dic: vuelta al Voxy viejo (a pedido)
- Voxy 0.6.0 + Voxy Panel + Voxy SeedGen → Voxy 0.2.14 + Voxy World Gen V2 2.4.2 (la combinación del modpack original).
- Distancia de Voxy: 512 chunks. Configs viejas restauradas (voxy-client.toml, voxy-config.json, voxy-server.toml, voxyworldgenv2.json).
- Probado: abre y F5 funciona. Copia del Voxy nuevo en keo_backup_v11/quitados/voxy_nuevo.

### 21-dic: Voxy SeedGen en vez de World Gen V2 (a pedido)
- Voxy 0.2.14 se queda. Voxy World Gen V2 → Voxy SeedGen 0.3.1 (acepta Voxy 0.2 en adelante). Config: 2 hilos, estructuras, árboles y agua.
- SUBIDO SIN PROBAR por pedido del usuario (tenía Valorant abierto). Copia de World Gen V2 en keo_backup_v11/quitados/wgv2.

### NO publicados en el GitHub
Move Those Hands, CutMark y Fresh Skeleton Physics (adaptado) son obra ajena sin permiso para redistribuir: no se suben al GitHub público. Están en la carpeta del Escritorio "Texturas para tu novia" para pasárselos a mano (van en su carpeta resourcepacks).
Lista en keo-pack-tools/no_subir.txt.

### Immersive Ride
- Instalado (1.0.2, bajado por el usuario desde CurseForge; revisado: solo código del mod, sin dependencias).
- Probado montado a caballo con F5: sin cierres.
- El enlace directo de CurseForge no funciona, así que NO llega solo a la novia: está en "Texturas para tu novia" (va en su carpeta mods).

---

## 20 de diciembre de 2026 (segunda ronda)

### Vueltos a poner (a pedido)
- **KJ Foliage**, con ajustes más livianos (ver abajo).
- **Rustling Leaves**, con ajustes más livianos (ver abajo).

### Mediciones justas (siempre a mediodía, despejado, shaders BSL, mundo recién copiado)
Las mediciones de la primera ronda variaban por la hora y la lluvia; estas son comparables entre sí.
| Situación | FPS promedio |
|---|---|
| Sin KJ ni Rustling | 121 |
| KJ con su viento propio + Rustling (como estaba) | ~71 |
| KJ sin viento propio, sin Rustling | 70 |
| KJ liviano sin viento, sin Rustling | 86 |
| KJ liviano + Rustling liviano | 74 |
| Lo mismo + sombras en 8 (**configuración final**) | **84** (72–84 según la prueba) |

Combinaciones revisadas:
- **Viento de KJ Foliage**: cuesta ~32 FPS porque reemplaza el viento del shader y anima cada mata. **Apagado**: el pasto lo mueve el shader (BSL).
- **Rustling Leaves + Popping Leaves**: los dos soltaban hojas al romper; bajado a 6 hojas por bloque.
- **Fancy World Animations**: casi 0 FPS. Se queda.
- **Let it snow, Continuity, Sound Physics, Presence Footsteps**: juntos ~7 FPS (dentro del margen de error). Se quedan.
- **Fast Sounds y RSLS** cambian lo mismo: se dejó **RSLS** (más completo, del autor de C2ME).

### Ajustes
- KJ Foliage: viento propio OFF, densidad 0.85 → 0.5, modo denso OFF, distancia 64 → 32, detalle cercano 16 → 8.
- Rustling Leaves: máximo de hojas en el aire 8000 → 3000, radio 32 → 24, hojas en el suelo visibles 128 → 64 bloques, sombras de hojas OFF (el shader ya pone las suyas), hojas al romper 14 → 6.
- **Voxy: 768 → 512 chunks** (a pedido).
- Sombras de shaders: 12 → 8.

### Mods / texturas
- Quitado **Fast Sounds**, puesto **Raise Sound Limit Simplified (RSLS)**.
- Nueva textura: **Drigo 3D Lantern's x Punchy** (linterna 3D en la mano).
- **Move Those Hands** y **Cutmark**: NO instalados. Ya no están en Modrinth ni CurseForge, solo en páginas que resuben archivos ajenos (millida.net, zonacraft.net, skinmc). Además Cutmark solo es para 1.21.11 en adelante (habría que adaptarlo como se hizo con Fresh Flowers).

---

## 20 de diciembre de 2026 (madrugada)

### Problemas que se arreglaron
| Problema | Causa | Solución |
|---|---|---|
| El juego se cerraba al presionar F5 | **Subtle Effects** (choca con la forma en que se dibuja al jugador en tercera persona) | Quitado |
| Bajó de ~200 a ~56 FPS con shaders | Varias cosas sumadas (ver tabla de abajo); además Chunky y SeedGen generando terreno a la vez | Quitados los mods más caros y ajustes recomendados |
| Grand Teleport 1.0.1 impedía abrir el juego | Esa versión trae un número de versión mal escrito | Se usa la 1.0.0 |

### Mediciones (mismo mundo, con shaders BSL, promedio en primera persona)
| Situación | FPS |
|---|---|
| Al empezar (todo instalado) | 51 |
| Sin KJ Foliage | +30 aprox. |
| Sin Voxy SeedGen | +15 aprox. |
| Sin Rustling Leaves | +20 aprox. |
| Sin Fancy World Animations | +12 aprox. (se dejó instalado) |
| **Final, con todo lo nuevo + ajustes recomendados** | **190 (208 en tercera persona)** |

### Mods quitados (copia guardada por si se quieren volver a poner)
- **Subtle Effects**: cerraba el juego con F5.
- **KJ Foliage**: costaba ~35 FPS sin importar los ajustes (probé densidad y distancia más bajas y no mejoró).
- **Rustling Leaves**: ~20 FPS; Living Wind ya mueve las hojas.
- **Enchanted Timber**: a pedido (tala normal).
- **Supplementaries**: a pedido (no se instaló).
- **Tidy Pockets**: no se instaló, Inventory Profiles Next ya hace lo mismo.
- **Leaves Be Gone**: desactivado, Popping Leaves hace lo mismo.

### Ajustes cambiados
- Distancia de renderizado: 16 → **12** (Voxy dibuja lo lejano, no se nota).
- Distancia de sombras de shaders: 16 → **12**.
- Voxy SeedGen: 5 → **2** núcleos del procesador.
- Fzzy Config actualizado a 0.7.7.

### Mods nuevos
- Módulo 1: 3D Skin Layers, Not Enough Animations, Lootr, Ping Wheel, Traveler's Titles, Continuity, Controlling + Searchables, Smooth Swapping, Smooth Gui, Immersive Hotbar, Neruina (+Configurable).
- Sonido: Presence Footsteps, Sound Physics Remastered, **Fast Sounds** (optimiza el sonido).
- Estructuras: 8 de YUNG's (Dungeons, Strongholds, Nether Fortresses, Ocean Monuments, Witch Huts, Bridges, Extras, End Island), Ribbits, Structory.
- Comforts.
- De Profet: Profet's Veinminer + Enchanted Veinminer, Let it snow!, Country Roads (beta), Popping Leaves, Harvest Sweep, Hot Air Balloons.
- Cámara: Handycam, Cinematic Respawn, Ji AFK Cinematic, Countered's Smooth F5, Grand Teleport (animación estilo GTA V).
- Otros: Visual Workbench, PatPat, Pick Up Notifier, InvMove, Elytra Contrails.

### Texturas nuevas (ya ordenadas)
- Fresh Animations actualizado a 1.11.2 + FA Details + FA Emissive.
- Mobs Refreshed + su parche para Fresh Animations, Boss Refreshed.
- Liam's 3D Experience (orbes de experiencia en 3D).
- Cozy Beds.

### Pendiente
- **Cutmark Texture Pack** y **Move Those Hands**: no los encontré con esos nombres en CurseForge ni Modrinth. Falta el enlace.
- Optimización del terreno: ya estaban todos los recomendados (C2ME, Fast Noise, Structure Layout Optimizer, Lithium, Saturn). No hace falta agregar más.
