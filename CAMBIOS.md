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

### Instancia aparte "Keo Fabric" (21-dic, solo en tu PC, no subida al GitHub)
- Se creó una copia del modpack en Fabric 1.21.1 (199 mods). "Keo Optimizado" (NeoForge) no se tocó.
- Primer arranque falló por dos cosas, ya corregidas:
  - Quitado Chloride: en Fabric choca con Sodium Extra, Reese's Sodium Options y Cubes Without Borders, que hacen lo mismo.
  - C2ME cambiado de 0.4.0-alpha.0.30 a 0.3.0+alpha.0.153: la versión nueva pide Java 25 y Minecraft usa Java 21 (en NeoForge ya usabas la 0.3.0).
  - Quitado MineBoard (juegos de mesa): su versión de Fabric viene mal empaquetada y hace crashear el juego al abrir. Solo existe esa versión.
  - YUNG's Better Caves bajado de 3.1.7 a 3.1.6: el autor subió por error un archivo de desarrollo en la 3.1.7 que crashea el juego.
  - Sodium y sus complementos bajados a las mismas versiones de NeoForge (Sodium 0.6.13, Iris 1.8.8, Sodium Extra 0.6.0, Reese's 1.8.3, Sodium Options API 1.0.10, Sodium Leaf Culling 1.0.1): Voxy 0.2.14 está hecho para Sodium 0.6 y con el 0.8 crasheaba.
  - Desactivado Ixeris (optimización que separa la ventana del juego): en Fabric hacía que el juego se cerrara al crear la ventana.
  - Arreglados 13 atajos de teclado con Ctrl/Shift/Alt en options.txt: el formato de NeoForge hacía que Fabric no cargara las opciones.
  - Resultado: el juego abre hasta el menú (21-dic 18:12).
- Los archivos quitados están guardados en la carpeta temporal fabric_quitados.
- 21-dic: instancia "Keo Fabric" borrada a pedido (enviada a la Papelera de reciclaje).

### Instancia nueva "Keo Optimized" (21-dic, solo en tu PC)
- Modpack público Keo Optimized 2.0.0 (gokukeo, Modrinth) para Minecraft 26.4 Fabric: 19 mods de optimización y shaders. Huellas de todos los archivos verificadas.
- Instalado Java 25 de Microsoft en la carpeta de Java de Prism (26.4 lo necesita), solo para esta instancia.
- Le copié Eclipse con tu configuración y tus ajustes de video (12 chunks, pantalla completa, 260 FPS máx.).
- Prueba de FPS con Eclipse: unos 160-179 en primera persona.
- Voxy 0.2.21 + SeedGen (versión 26.3) probados a la fuerza en 26.4: crashea al abrir. Quitados.

### Optimización de Keo Optimizado (22-dic)
- ARREGLO IMPORTANTE: Voxy SeedGen hacía crashear el juego al dibujar el terreno lejano (está hecho para un Voxy más nuevo que el 0.2.14). Se volvió a Voxy World Gen V2 2.4.2, que sí funciona.
- Actualizados 8 mods de optimización sin tocar sus configuraciones (revisado archivo por archivo): ImmediatelyFast 1.6.15, ModernFix 5.28.0, Lithium 0.15.4, EMF 3.3.17, ETF 7.2.11, Fast Paintings 1.3.2, BadOptimizations 3.0.1, Ixeris 4.7.1.
- NO se actualizaron Sodium, Iris, Sodium Extra (rompen Voxy 0.2.14), C2ME (pide Java 25) ni ScalableLux (versión en pruebas).
- MoreCulling: probado y descartado. Las versiones nuevas piden Sodium 0.8 y las viejas crashean con Sodium 0.6.13.
- Eclipse (mismo preset High): sombras 2048 -> 1536, distancia de sombras 128 -> 96 bloques, filtro de sombras 13 -> 9 muestras, niebla de luz 6 -> 4 muestras.
- Java: ajustes de memoria para pausas más cortas (solo en tu PC, va en la configuración de la instancia de Prism).
- Quitado Let it Snow.
- FPS con Eclipse: antes 84 en primera persona y 101 en tercera; después 160 y 143 (con la ventana activa).

### Ajustes para la novia (22-dic)
- Ahora se publican los ajustes de los shaders: le llega Eclipse con la misma configuración optimizada que tú (sombras 1536, distancia 96, filtro 9, niebla de luz 4).
- Los ajustes de memoria de Java se agregaron al zip para importar en Prism (Keo-Optimizado-Prism.zip). Para su instancia ya creada hay que ponerlos a mano (instrucciones aparte).

### Semillas en la mano (22-dic)
- Probé un pack propio con la canasta de Fresh Flowers: se veía al revés y sin animaciones. Quitado.
- Instalado Fresh Seeds 1.3.2 (j0intekk, Modrinth), el que usa Katsu: semillas en bolsita 3D en la mano. Va justo encima de p1kl's y CutMark. Funciona en 1.21.1 gracias a Modefite.
- Subido al GitHub (22-dic). A la novia hay que ponérselo en su orden de texturas a mano (instrucciones en el Escritorio).

### Dos versiones de Eclipse (23-dic)
- "Eclipse Optimizado": High con los ajustes que casi no se notan (los de siempre). Queda elegido por defecto.
- "Eclipse High normal": el High tal cual viene, sin tocar nada.
- Las dos se eligen en Opciones > Video > Shaders. Subidas al GitHub con sus ajustes; a la novia le llegan solas.
- El archivo viejo "Eclipse-Shader-Unstable.zip" se cambió de nombre (copia de los ajustes en la carpeta temporal shaders_backup).

### Terreno lejano hasta 512 chunks (23-dic)
- Voxy World Gen V2: distancia de generación 64 → 512 chunks (el máximo del mod). Antes solo generaba unos 1.000 bloques alrededor; ahora llega hasta donde Voxy dibuja (512).
- Solo en tu PC por ahora (no subido al GitHub). Copia del ajuste anterior en la carpeta temporal (voxyworldgenv2.json.antes).

### Arreglo: la novia no podía entrar a tu mundo de Essential (23-dic)
- Causa: ella tenía Essential 1.3.10.8 y tú 1.5.3 (fijado). Al entrar, tu Essential le mandaba un mensaje que su versión no entiende y la sacaba ("Conexión perdida").
- Ahora el GitHub lleva tu ajuste de Essential (versión fija 1.5.3 y cargador 1.8.3): a ella se le pone la misma versión sola al abrir el juego.
- El radio de 512 del terreno lejano sigue solo en tu PC (a ella le llega 64).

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
