# Registro de cambios – Keo Optimizado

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
