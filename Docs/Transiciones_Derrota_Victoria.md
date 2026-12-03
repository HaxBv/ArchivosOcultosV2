# Transiciones por colisión: Derrota y Victoria

Guía para *Archivos Ocultos V2* (Unreal Engine 5.7, todo en Blueprints).

> Nota: los archivos `.uasset` / `.umap` son binarios y no se pueden editar desde fuera del editor.
> Estos pasos se hacen dentro de Unreal. La configuración del proyecto sí se puede tocar desde archivo
> (por ejemplo `Config/DefaultEngine.ini`), pero la lógica de Blueprint no.

---

## 0. Cómo está montado el proyecto (lo que ya existe)

| Elemento | Qué hace hoy |
|---|---|
| `BP_GM_ArchivosOcultos` | Game Mode de los niveles. Ya define `DefaultPawnClass = BP_Player`. |
| `BP_Player` | Personaje jugable. Tiene `IsSecretRoomUnlocked`, cámara, input, interacción. |
| `BP_Enemy` / `BP_Guard` | Enemigos. Tienen `Event ActorBeginOverlap` sin lógica de derrota. |
| `BP_Exit` | Trigger de final. Muestra mensaje y comprueba notas (`RequiresNotes`). No cambia de escena. |
| `BP_Trapdoor` | Ya hace `Open Level` a `LVL_02_Subsuelo`. |
| `MainMenu` | El botón *Play* ya hace `Open Level` a `LVL_01_Colegio`. |

**Idea clave:** no hace falta un único colisionador que lo adivine todo. En Unreal lo estándar es que
*cada objeto* reaccione a su propia colisión y avise al Game Mode:

```
Jugador toca ENEMIGO  ->  Game Mode -> Derrota  -> pantalla Game Over -> Reiniciar / Menú
Jugador toca SALIDA   ->  Game Mode -> Victoria -> pantalla Nivel superado -> Siguiente nivel
```

---

## 1. Lógica central en el Game Mode

Abre `Content/ArchivosOcultos/Core/BP_GM_ArchivosOcultos`.

### 1.1 Variables nuevas

| Nombre | Tipo | Valor por defecto |
|---|---|---|
| `bJuegoTerminado` | Boolean | `false` |
| `WBP_DerrotaClass` | Class → Widget (Class Reference) | `WBP_Derrota` |
| `WBP_VictoriaClass` | Class → Widget (Class Reference) | `WBP_Victoria` |

### 1.2 Custom Event `Derrota`

Crea un **Custom Event** llamado `Derrota` y conecta:

1. `Branch` con condición `bJuegoTerminado` → si **True**, no hagas nada (return).
2. Si **False**:
   - `Set bJuegoTerminado` = `true`.
   - `Get Player Controller` (Player Index `0`) → `Disable Input`.
   - `Set Show Mouse Cursor` = `true`.
   - `Create Widget` (Class = `WBP_DerrotaClass`, Owning Player = el Player Controller anterior).
   - `Add to Viewport`.
   - `Set Input Mode UI Only` (Player Controller = el mismo, Widget to Focus = el widget creado).

### 1.3 Custom Event `Victoria`

Exactamente igual que `Derrota`, pero creando `WBP_VictoriaClass`.

> El `bJuegoTerminado` evita que, si el enemigo te toca dos veces o entras a la salida mientras
> ya hay pantalla, se dupliquen widgets y se abran dos niveles.

---

## 2. Enemigo → Derrota

Hazlo en `BP_Enemy` y en `BP_Guard` (los dos).

### 2.1 Añadir un trigger de detección

El capsule del enemigo suele ser *Blocking*: dos cápsulas que bloquean **no** generan `Overlap`.
Por eso añade un componente dedicado:

1. En `BP_Enemy` → **Add Component → Sphere Collision** (nómbralo `DeteccionJugador`).
2. En Details:
   - `Sphere Radius` ≈ `70`.
   - `Collision Presets` = `Trigger`.
   - `Generate Overlap Events` = `true`.
3. Colócalo a la altura del cuerpo (Z ≈ 90).

### 2.2 Evento

En el Event Graph, selecciona `DeteccionJugador` → **On Component Begin Overlap**:

```
On Component Begin Overlap (DeteccionJugador)
  Other Actor
    -> Cast To BP_Player            (Cast Failed: no conectar nada)
    -> Get Game Mode
    -> Cast To BP_GM_ArchivosOcultos
    -> Derrota
```

Repite en `BP_Guard`.

> Alternativa: un solo trigger en `BP_Player` que detecte enemigos. Es válido, pero centralizar
> en el Game Mode deja el jugador limpio y sirve para cualquier enemigo futuro.

---

## 3. Objeto de salida → Victoria

Usa `BP_Exit` (ya está colocado en `LVL_01_Colegio`).

1. Selecciona `ExitCollision` y comprueba:
   - `Collision Presets` = `Trigger`.
   - `Generate Overlap Events` = `true`.
2. En su `On Component Begin Overlap` ya existe: `Cast To BP_Player`, la comprobación
   `IsSecretRoomUnlocked` / `RequiresNotes` y los `Print String`.
3. En la rama de **éxito** (cuando el jugador sí cumple la condición), después del mensaje,
   añade:

```
Get Game Mode -> Cast To BP_GM_ArchivosOcultos -> Victoria
```

Así la "condición de victoria" sigue siendo la que ya tenías (notas / sala secreta), y solo
cuando se cumple se muestra la pantalla y se pasa de nivel.

> Si prefieres una salida simple, duplica `BP_Trapdoor`: ya abre `LVL_02_Subsuelo`.
> Cambia su `LevelName` por el nivel que quieras.

---

## 4. Crear `WBP_Derrota`

1. Content Browser → clic derecho → **User Interface → Widget Blueprint** → `WBP_Derrota`.
2. En **Designer**:
   - `Canvas Panel` raíz.
   - `Image` estirada a toda la pantalla, color negro, `Alpha ≈ 0.75`.
   - `Vertical Box` centrada (anchors `0.5 / 0.5`, alignment `0.5 / 0.5`).
   - Dentro: `Text` → **"TE ATRAPARON"** (tamaño 48–64).
   - `Button` `BTN_Reintentar` → texto **"Reintentar"**.
   - `Button` `BTN_Menu` → texto **"Menú principal"**.
3. En el **Graph**:
   - Selecciona `BTN_Reintentar` → evento **On Clicked**:
     ```
     Get Current Level Name -> Open Level (by Name)
     ```
   - Selecciona `BTN_Menu` → **On Clicked**:
     ```
     Open Level (by Name) = MainMenu
     ```
4. **Compile + Save**.

## 5. Crear `WBP_Victoria`

Igual que la anterior, pero:

- Texto: **"¡NIVEL COMPLETADO!"**.
- Variable nueva en el widget: `NivelSiguiente` (tipo `Name`, default `LVL_02_Subsuelo`).
- `BTN_Siguiente` → **On Clicked**:
  ```
  Open Level (by Name) = NivelSiguiente
  ```
- `BTN_Menu` → `Open Level (by Name) = MainMenu`.
- **Compile + Save**.

> Si el nivel de victoria es el último, en vez de "Siguiente nivel" pon "Volver al menú".

---

## 6. Probar

1. Abre `LVL_01_Colegio`.
2. Comprueba que en **World Settings → GameMode Override** está `BP_GM_ArchivosOcultos`.
3. **Play**:
   - Camina hacia `BP_Guard` → debe salir `WBP_Derrota` y congelarse el input.
   - Pulsa *Reintentar* → se recarga el nivel.
   - Ve a `BP_Exit` cumpliendo la condición → debe salir `WBP_Victoria`.
   - Pulsa *Siguiente* → debe cargar `LVL_02_Subsuelo`.

### Errores típicos

| Síntoma | Causa / solución |
|---|---|
| El overlap no salta | Colisión en `Block` en vez de `Trigger`/`Overlap`. Cambia el preset. |
| El Cast a `BP_Player` falla | El pawn no es `BP_Player`. Revisa el Game Mode del mapa. |
| Se abren dos niveles | Falta el `Branch` con `bJuegoTerminado`. |
| El ratón no aparece | Falta `Set Show Mouse Cursor` o `Set Input Mode UI Only`. |
| El juego arranca en `Lvl_FirstPerson` | `Config/DefaultEngine.ini` sigue apuntando a la plantilla. Cambiar `GameDefaultMap` a `MainMenu`. |

---

## 7. Versión rápida (sin widgets)

Si solo quieres probar la condición ya mismo:

- Enemigo → `Cast To BP_Player` → `Print String` "DERROTA" → `Open Level (by Name)` con
  `Get Current Level Name`.
- Salida → `Cast To BP_Player` → `Print String` "VICTORIA" → `Open Level (by Name)` = `LVL_02_Subsuelo`.

Cuando funcione, sustituye los `Print String` por los widgets.
