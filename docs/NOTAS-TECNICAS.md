# Notas técnicas

[English](TECHNICAL-NOTES.md) | **Español**

Cómo funciona StabledDonkey por dentro, qué se probó y qué se descartó. Todo se refiere a RDR2 Story Mode PC **1.0.1491.50**. Los scripts del juego se consultaron decompilados (Halen84/RDR3-Decompiled-Scripts, carpeta 1491.50) y los natives en alloc8or/rdr3-nativedb-data.

## Idea general

El juego ya trae casi todo lo necesario para un burro "caballo":
- el catálogo (`catalog_sp.ymt`) tiene el item `HORSE_DONKEY` (`0xEF006BE0`, modelo `A_C_Donkey_01`);
- los scripts conocen `BREED_DONKEY`, la clase "Otro" y la relación `HORSE_DONKEY` ↔ `A_C_DONKEY_01`.

Lo que impide usarlo son unos pocos datos del modelo y unos chequeos explícitos en los scripts. El mod corrige ambos **en memoria**, sin tocar archivos del juego. Por eso el burro real se guarda en el establo y vuelve tal cual al cargar la partida: no hay ningún caballo sustituto.

## 1. Datos del modelo (`src/native/ModelInfoPatch.cpp`)

En `metapeds.ymt`, caballo, mula y burro difieren en campos del `CPedModelInfo` (0x380 bytes en esta versión). El módulo obtiene los objetos vivos del burro, la mula y el Tennessee Walker. Para eso usa la firma de lookup de modelos de RDR2Playground y verifica que el objeto contenga el hash del modelo. Luego **descubre los offsets comparándolos**: no hay offsets fijos en el código. Un campo solo se escribe si hay exactamente un candidato y el valor actual es el esperado.

| Campo (metapeds) | Caballo | Burro (original) | Offset hallado |
|---|---|---|---|
| `0x9ED31CFA` tipo de animal | `AT_HORSE` | `AT_DONKEY` | 0x31C |
| `0x7BA672C7` | `HORSE` | `DONKEY` | 0x310 |
| `0x3CF2AF47` | `HORSE` | `default` | 0x188 |
| `0xB6F6DE8E` (3 floats) | 25/50/100 | 0/0/0 | 0x360 |
| `0xF45D226F` (byte) | 1 | 0 | 0x36C |
| `MotionTaskDataSetName`, `TaskDataName` | `HORSE` | `DONKEY` | 0x2BC, 0x2D4 |
| `DecisionMakerName` | `0xC87F6A22` | `0x98D8BAF4` | 0x2D8 |
| `0x3207FDF6`, `0xC4E3A8E3`, `0x2799400B` | caballo | burro | 0x120, 0x2DC, 0x314 |

Las tareas y el DecisionMaker hicieron que se pudiera acariciar montado. El conjunto completo de la tabla es la configuración probada en juego. Con él el burro se mueve, suena y se anima con normalidad.

## 2. Chequeos de los scripts (`src/native/ScriptPatch.cpp`)

- `player_horse`: `func_392` (`switch` con `A_C_DONKEY_01`) y `func_393` (mulas) hacen que el script ignore vínculo, cuidados y estadísticas de esos animales.
- `shop_horse_shop_sp`: `GET_ENTITY_MODEL(montura) == A_C_DONKEY_01` ×3 → `TF_SHOP_HORSE_KICK_OUT_DONKEY` ("no puedes guardar un burro").

El módulo localiza cada script en memoria por un texto único (`DEAD_HORSE_SADDLE_SWAP_LONG_LOOT_ANIM_DATA`, `TF_SHOP_HORSE_KICK_OUT_DONKEY`). Después cambia solo dos formas de bytecode: los `switch` pequeños hechos solo de hashes de burro o mula, y las comparaciones agrupadas dentro del script del establo. El hash se sustituye por un marcador (`0x5D0D0001`…). Los demás usos del hash del burro (raza, catálogo) quedan intactos.

Opcodes reales de PC 1491.50 (distintos de las tablas públicas de consola): `SWITCH`=0x3C con conteo u16, `LOCAL_U8_LOAD`=0x66, `PUSH_CONST_U32`=0x37, `IEQ`=0x0B.

Detalles prácticos:
- El escaneo solo recorre memoria privada. La memoria mapeada o write-combined (GPU) es lentísima de leer y colgaba el escaneo. La pasada rápida tarda unos 20 s tras cargar.
- ScriptHook reinicia el `ScriptMain` del mod al cargar una partida, y el juego recarga sus scripts con los chequeos originales. Por eso `ScriptPatch::Reset()` vuelve a escanear en cada carga, y además se reescanea si un sitio parcheado cambia.

## 3. Botones de cuidado (`src/native/CarePrompts.cpp`)

A pie, el motor muestra **en gris** acariciar, cepillar y alimentar en el burro, y el cepillo del menú TAB también sale gris. Las interacciones en sí funcionan: `IS_ANIMAL_INTERACTION_POSSIBLE` = 1 y `TASK_ANIMAL_INTERACTION` se ejecuta.

Qué se descartó como causa del gris:
- Modos de prompt por ped o globales (`_GET_PLAYER_UI_PROMPT_FOR_PED_IS_ENABLED`): todos en 0.
- Propiedad de la montura (`_SET_PLAYER_OWNS_MOUNT`): se asigna, pero no cambia nada.
- Los datos del `CPedModelInfo` en los que el burro difiere de caballo y mula: valores simples, hashes de animación, audio, layout, IK y las referencias a fichas compartidas (0x1E0, 0x1F8, 0x200). Ninguno quita el gris. Solo quedaron sin probar la escala (0.67) y unos punteros propios del burro, que no tiene sentido cambiar.

Conclusión: el filtro está en el código del motor. Parchear el ejecutable se descartó por fragilidad y compatibilidad.

Solución: botones propios.
- A pie, dentro del menú de clic derecho del burro, con las teclas del caballo: `INPUT_INTERACT_LOCKON_ANIMAL` (G), `INPUT_INTERACT_HORSE_BRUSH` (B) y `INPUT_INTERACT_HORSE_FEED` (R). Los grises del juego se ocultan en ese burro con `_MODIFY_PLAYER_UI_PROMPT_FOR_PED(..., PP_MODE_HIDE)`.
- Cepillar y alimentar escriben la petición de la máquina de uso de objetos de `player_horse` (`Global_1900372`: [0] estado, 1 = libre; [1] item; [2] ped; [5] petición). Son las mismas escrituras que hace el manejador vanilla del prompt (`func_788`). Así el juego valida, lanza la animación, gasta el objeto y aplica limpieza, núcleos y vínculo.
- Acariciar usa `TASK_ANIMAL_INTERACTION` con `INTERACTION_POSITIVESHORT`.
- Comida: la misma lista que `player_horse` `func_789`. Primero 11 comidas de caballo (heno, galletas de avena, manzana…) y, si no queda ninguna, 26 hierbas (ginseng, salvia, menta…), todas aceptadas por su comprobación `func_724`. Hasta la v0.5.0 el mod solo tenía las 11 primeras y el botón desaparecía cuando solo quedaban hierbas.
- Textos de los botones: etiquetas del propio juego, leídas con `DOES_TEXT_LABEL_EXIST` (`0x73C258C68D6F55B6`) y `_GET_LABEL_TEXT_2` (`0x3429670F9B9EF2D3`); si faltan, texto en inglés. Comprobado en español (idioma 11 de `GET_CURRENT_LANGUAGE`): `INTERACT_HORSE` "Acariciar", `BRUSH_HORSE` "Cepillar", `FEED_HORSE` "Alimentar", `CALM_HORSE` "Tranquilizar", `REMOVE_SADDLE` "Quitar silla", `MOUNT_HORSE` "Montar caballo", `BREED_DONKEY` "Burro", `BREED_MULE` "Mula", `BREED_MULE_PAINTED` "Mula (manchada)". En inglés, `INTERACT_HORSE` es "Pat" (visto en los scripts decompilados); los demás textos en inglés no están comprobados. No hay etiqueta de "cepillar burro"; montado se usa `BRUSH_HORSE`.
- Montado, "Cepillar" usa `INPUT_CONTEXT_X`, porque los controles `INPUT_INTERACT_*` no existen montado. Solo aparece con suciedad ≥ 25 (atributo 16), el burro quieto y sin misión.

- Los botones a pie se activan con una pulsación simple, como los del juego: `_UI_PROMPT_SET_STANDARD_MODE` (`0xCC6656799977741B`, modo de soltar false = se completa al pulsar) y `_UI_PROMPT_HAS_STANDARD_MODE_COMPLETED` (`0xC92AC953F0A982AE`). "Cepillar" montado es de mantener 0,5 s (`_UI_PROMPT_SET_HOLD_MODE`) para no activarlo sin querer al montar.

Repetir acciones (v0.7.0). Hasta la v0.6.0 los botones quedaban en gris tras cada acción hasta volver a fijar al animal. Se creía que el motor soltaba el objetivo fijado durante la animación. Las pruebas de la v0.7.0 demostraron que no: `GET_PLAYER_INTERACTION_TARGET_ENTITY` devuelve el animal todo el tiempo. La causa era la condición del propio mod: `_IS_ANIMAL_INTERACTION_RUNNING` sigue en true desde la primera acción mientras se mantiene el fijado, y el mod esperaba a que volviera a false. Ahora los botones solo esperan 2,5 s (cubre la caricia) y, en cepillar y alimentar, a que la máquina de uso de objetos vuelva a estar libre (1); después se recrean, porque un botón del menú de fijado queda en gris una vez usado. Las casillas de uso de objetos se leen como enteros de 32 bits: durante el cepillado se vieron restos en los bits altos (`0x271'00000005`). También se probaron y descartaron los flags de configuración `PCF_ForceInteractionLockonOnTargetPed` (297) y `PCF_DisableInteractionLockonOnTargetPed` (301), que `player_horse` `func_343` pone (true / false) en la montura del jugador. Caballos, burro y mulas ya los tienen así, y forzarlos no cambia nada.

## Probado en juego (v0.2.0)

- Vínculo natural con toast de XP; ficha "Mostrar información" y estadísticas en `Personaje → Caballo`.
- Establo: entra, guarda y devuelve el burro real con nombre, cola y ficha, también tras cerrar el juego.
- Montado: acariciar (G), alimentar y "Cepillar".
- A pie: acariciar, cepillar (limpia) y alimentar (gasta la comida); vínculo +1 cepillando o alimentando y +5 acariciando.
- Un burro salvaje (Rampage) se puede montar, gana vínculo, aparece en el mapa y responde al silbido.

## Mulas (v0.3.0 a v0.5.0)

- La mula es casi un caballo en `metapeds`. Solo cambian el tipo de animal (`AT_MULE`), `0x7BA672C7` (vacío), `0x3CF2AF47`, los floats, el flag y `0x2FC486F7`. `ModelInfoPatch` les aplica los mismos campos base que al burro (no los exclusivos del burro).
- `player_horse` `func_393` bloqueaba su vínculo y cuidados; `ScriptPatch` lo neutraliza igual que `func_392`.
- Con vínculo, los botones originales a pie (acariciar, cepillar, alimentar) **funcionan en la mula**. Por eso el gris del burro es propio del burro (muy probablemente su esqueleto, `META_Base_Donkey_01`; la mula usa el de caballo) y no de los datos que compartimos.
- A veces esos botones de la mula salen grises (también con el gancho de la v0.1, y varía entre cargas). La causa no está identificada; en el diagnóstico, la mula aparecía como caballo temporal sin dueño registrado y sin modos de prompt activos. Desde la v0.4.0 la mula usa los botones del mod (`CareMuleOnFoot`).
- El cepillo del menú TAB sale gris en burro y mula y no en el caballo. Se probó darles la referencia de raza del caballo (`0xAAD9DD0F`, offset 0x370): no lo activa y hace que la ficha muestre las estadísticas del Tennessee Walker. Descartado; se usa "Cepillar" montado.
- **Establo (v0.4.0):**
  - Cada hueco del establo guarda el **modelo**. El item se calcula al vuelo con las funciones modelo → item (`shop_horse_shop_sp` `func_1318`, `player_horse` `func_542` y otras copias), y el menú oculta las filas cuyo item no es válido. No existe un item `HORSE_MULE`, así que en el juego original la mula se guarda sin fila ni título.
  - Esas funciones empiezan con `if (modelo == A_C_HORSE_MP_MANGY_BACKUP) return HORSE_BREED_MANGY_BACKUP;`, un caballo exclusivo del multijugador. En bytecode: `37 <0x30331B80> 15 08 00 37 <0x215F7CAE> 50 01 01` (el `if` usa el código combinado comparar-y-saltar `0x15`, no `IEQ`). El mod reescribe las dos constantes: mula → `HORSE_DONKEY`. Se aplicó en 6 sitios.
  - Resultado probado (mula pintada, 2026-11-26): fila y precio en el establo (título "Burro", raza "Mula"), montura principal, silbido, mapa y persistencia al cargar, fuera y dentro del establo.
  - En la v0.4.0 solo cabía un modelo (la mula normal).
  - El `switch` que sigue a esa comprobación está **ordenado por valor** (con signo), así que no se puede renombrar un caso sin romper el orden. Se probó reconstruir la tabla sacrificando un caballo real, y se descartó por su coste.
  - Tampoco se redirige el caso por defecto (`return 0`): los caballos de la banda (Bill, Charles, Dutch…), varios caballos especiales y el de multijugador tampoco tienen item, y el juego los deja fuera del establo a propósito. Con ese cambio se podrían guardar como "burro".
  - **v0.5.0 (probado 2026-11-26):** las 18 bytes del caso de multijugador se reescriben como un `switch` de dos casos: `66 00 | 3C 02 00 | <mula> <salto> | <mula pintada> <salto> | 13` (NOP). Los dos casos saltan al cuerpo ya existente del caso del burro (`37 <HORSE_DONKEY> 50 01 01`); el resto de modelos sigue al `switch` original sin cambios. La pila queda igual que antes.
  - Los saltos del `switch` cuentan desde el **final de cada entrada** (confirmado en el log: un solo criterio hace que los ~81 casos caigan en `37 xxxx 50 01 01`; el mod lo detecta en cada carga). `NOP` = `0x13` viene de la tabla de opcodes de maybegreat48/GTA-V-Script-Decompiler (`ShuffledOpcodes`, juego RDR2), que coincide con todos los opcodes ya vistos en memoria.
  - Resultado: mula pintada con fila en el establo, nombre y crin/cola cambiados en la tienda, montura principal, silbido, mapa y persistencia al cargar, fuera y dentro del establo; la mula normal y el burro siguen igual. En la test1 se escribió en 6 de 7 sitios. El séptimo (siempre en una dirección acabada en `…FE56`, a 0x3E56 de un bloque de 16 KB) no se reconoce y conserva el cambio de la v0.4.0 (solo mula normal). El log de la test2 dio el motivo: con la base correcta, los casos 0–78 de 81 caen en `return const`, pero el caso 79 (`A_C_HORSE_APPALOOSA_BLANKET`) salta 3 bytes fuera del patrón de los demás cuerpos. Desde la test3 se toleran hasta 2 casos así si el caso del burro es exacto (es el único que se usa), y el log muestra los bytes del caso raro. Resultado de la test3 (probado 2026-11-26): ese caso empieza con `68 02 00` (J +2), salta dos `13` (NOP) y llega a un `37 xxxx 50 01 01` normal, es decir, relleno del compilador (probablemente un límite de página de código). Con eso se escriben los 7 sitios (`both_mules` 7–8, `mule_only=0`).
  - La comprobación de mula del propio script del establo (`func_2186`) se deja intacta. Está en la misma región de memoria que el texto marcador del establo, a diferencia de las de `player_horse`.
- **Desinstalar (probado 2026-11-26):** partida con la mula como montura principal y un burro, la mula pintada y un caballo en el establo. Sin el mod, el menú "Gestionar caballos" sale vacío (hipótesis: el script del establo no sabe pintar esos huecos y aborta la lista completa). La mula principal aparece, sus interacciones originales funcionan sin dar vínculo, su ficha es de animal común y el vínculo baja a nivel 1. Al reinstalar el mod todo vuelve a funcionar (salvo la mula pintada, como antes de la v0.5.0).
- Cuando el jugador se queda sin montura principal, `player_horse` usa un caballo por defecto (`func_970`: Tennessee Walker castaño). No es cosa del mod.
- "Quitar silla" (H, `INPUT_SADDLE_TRANSFER`) es un botón del motor sin native ni tarea equivalente. No aparece ni con la mula como montura principal, así que no depende del esqueleto. Desde la v0.8.0 el mod tiene sus propios botones (ver "Silla").

## SuperDonkMode (v0.6.0, `src/native/SuperDonk.cpp`)

- Las estadísticas de un caballo son rangos de atributos (`ePedAttribute`: 0 salud, 1 energía, 5 velocidad, 6 aceleración). Los scripts nunca fijan el rango base de esas cuatro: el motor lo toma de la raza. Las sillas suman rangos de **bonificación** a velocidad y aceleración, y `player_horse` reescribe esos rangos de bonificación de la montura del jugador según su equipo en cada actualización (`func_662`–`func_664`). Por eso el mod fija el rango **base** (`SET_ATTRIBUTE_BASE_RANK`, `0x5DA12E025D47D4E5`) y el equipo se sigue sumando encima.
- El establo muestra cada estadística como rango base + 1 sobre 10 (`shop_horse_shop_sp`, `"HorseSpeedValue"`). Rangos de fábrica del propio juego, leídos en el juego con `GET_DEFAULT_ATTRIBUTE_RANK` (`0x958DD43D41F89A47`): Árabe blanco salud 4, energía 4, velocidad 5, aceleración 5; Turkmeno bayo oscuro 6, 4, 5, 4 (rango máximo 9). Sumando 1 coinciden con las guías publicadas (5/5/6/6 y 7/5/6/5). Burro y mulas: 0 en las cuatro.
- El mod revisa una vez por segundo el burro o la mula que se monta y el último montado, y vuelve a fijar los rangos si no coinciden.
- Probado en el juego (2026-11-26):
  - Caballos y mulas: salud máxima y energía máxima = 60 + 20 × rango (caballo normal de rango 2: 100 / 100; mula con aumento de rango 6 / 4: 180 / 140).
  - El menú TAB y "Mostrar información" muestran las estadísticas mejoradas; el establo y `Personaje → Caballo` muestran las de fábrica de la raza.
  - El burro acepta los cuatro rangos (velocidad y aceleración se aplican), pero su salud máxima (251) y su energía máxima (300) no cambian. Al galopar todos gastan unos 6,3 puntos de energía cada 5 s. Lo que cansa al animal es la energía normalizada (`_GET_PED_STAMINA_NORMALIZED`), cuyo rango oculto es de unos 60 en un caballo de rango 2, unos 100 en una mula de rango 4 y unos 104–107 en el burro **con o sin** el aumento. Es decir, la energía del burro está fija en más o menos un rango 4, y su salud supera la de cualquier rango de caballo (rango 9 = 240).
  - No hay native para fijar la energía máxima. `_SET_STAMINA_DEPLETION_MULTIPLIER` podría emular más energía en el burro, pero `player_horse` la reescribe en la montura del jugador según el equipo; se dejó fuera.

## Silla (v0.8.0, `src/native/SaddlePrompts.cpp`)

- En los caballos, "Quitar silla" y poner una silla cargada son botones del motor (`INPUT_SADDLE_TRANSFER`, etiquetas `REMOVE_SADDLE` y `PLACE_SADDLE`). El motor lanza la animación, crea el fardo (`P_CS_SADDLEBUNDLE01X`, cargable `CARRIABLE_SADDLE_BUNDLE`) y envía `EVENT_SADDLE_TRANSFER` {jugador, caballo, tipo, fardo, flags}; después `player_horse` `func_153` mueve la silla. El motor nunca los ofrece en el burro ni en las mulas.
- Descartado en pruebas (2026-11-27): montura con silla y montura activa, los 603 flags de configuración del ped, flags de carga (`9`, `13`; también copiados de un caballo), `META_HORSE_SADDLE_ONLY`, objetos de tienda del equipo, modos de prompt de `PP_HORSETRANSFER` (6) y las palabras de datos de modelo comunes a 9 razas de caballo (copiadas a las mulas). `RDR2.exe` no contiene constantes con los hashes del burro o la mula. No existe native para enviar eventos de script.
- Por eso el mod tiene sus propios botones de mantener (H) con las etiquetas del juego (`PLACE_SADDLE` se encontró leyendo con `GET_STRING_FROM_HASH_KEY` todos los hashes de claves de `global.gxt2`), y repite los scripts:
  - Quitar (montura principal, ranura 0): el fardo junto al jugador como hace el establo (`shop_horse_shop_sp` `func_799`), el equipo quitado por categoría (`func_468`), sin montura con silla, ranura de silla `-1` y flag de silla quitada `1`, el fardo en `Global_1900383.f_393`, `TASK_CARRIABLE(fardo, CARRIABLE_SADDLE_BUNDLE, jugador, 0, 0)`. Después el botón "Ensillar" del juego funciona en cualquier caballo, y una silla abandonada vuelve como en el juego.
  - Poner: la rama de equipar de `func_153`: fardo borrado, ranura de silla `0`, montura con silla, flag de carga 9, y el equipo del jugador leído del inventario (`SLOTID_CARRIED_HORSE_EQUIPMENT` → `SLOTID_HORSE_*`, `func_355`) y aplicado con `_APPLY_SHOP_ITEM_TO_PED` (`func_696`).
  - Montura temporal (ranura 1): primero lo que hace `func_116(1, 0)`. Intercambia los objetos de caballo de `SLOTID_ACTIVE_HORSE` y de la ranura 1 (`0xCE638816`) en el inventario del jugador (`func_408` → `func_722`: `_INVENTORY_SWAP_INVENTORY_ITEM`, `_INVENTORY_EQUIP_ITEM_WITH_GUID`), los datos de las ranuras (`Global_40.f_1095.f_1[0/1]`, 436 casillas cada una) y los peds de las ranuras (`Global_1900383[0/1]`, 45 casillas), fija la montura activa y la temporal, y borra los dos iconos del mapa, que `player_horse` vuelve a crear (`func_66`). No se escribe nada si falla alguna lectura o comprobación del inventario. No implementado: un animal fuera de las ranuras de caballo (`func_475` crearía un caballo nuevo).
  - Ranura 0 vacía (v1.0.0, sin montura principal, por ejemplo después de venderla): como en `func_408` → `func_721`, el objeto de la montura temporal se **mueve** en lugar de intercambiarse: `_INVENTORY_MOVE_INVENTORY_ITEM` (`0xDCCAA7C3BFD88862`) con el guid del objeto, el guid del personaje como padre, `SLOTID_ACTIVE_HORSE` y la cantidad (`INVENTORY_GET_INVENTORY_ITEM` data[11]). El juego no lo equipa después. Antes, el mod comprueba que el padre del objeto es el personaje, que cabe en `SLOTID_ACTIVE_HORSE` y que la ranura está vacía, y después del movimiento vuelve a leer las dos ranuras. Probado en juego (2026-11-28): burro, mula y mula pintada.
  - Armas en la silla (v1.0.0): los objetos de las armas guardadas en la silla se quedaban en el animal después de "Quitar silla". `_DELETE_WEAPON_OBJECTS_ON_HORSE` (`0xD4C6E24D955FF061`) los quita (solo los objetos visibles). `_GET_WEAPON_FROM_HORSE_HOLSTER` (`0xAFFD0CCF31F469B8`) se registra antes y después. Probado (2026-11-28): los objetos desaparecen. En la prueba de regresión de la v1.0.0 las armas no se perdieron al volver a ensillar. Hasta ahora no hace falta: `_ATTACH_WEAPON_TO_HORSE_HOLSTER` (`0x14FF0C2545527F9B`).
- Primero se comprueban los globales: las dos tablas de ranuras de caballo deben tener 7 entradas (`Global_1136`, `Global_1900383`); si no, los botones de silla quedan desactivados.
- Sin animación: `Interaction_StowSaddle` (`TASK_ANIMAL_INTERACTION`) y `TASK_PLACE_CARRIED_ENTITY_ON_MOUNT` no hacen nada con el fardo de la silla (la tarea termina al instante, estado 8).
- Probado en juego (2026-11-27): burro, mula y mula pintada; caballo ↔ burro y caballo ↔ mula pintada; temporal → principal con un caballo salvaje con vínculo; guardar y cargar.

## Stable Expansion (v1.0.0, `src/native/ScriptPatch.cpp`)

[Stable Expansion](https://www.nexusmods.com/reddeadredemption2/mods/10721) (1.0.x, código cerrado) se analizó a partir de sus archivos y sus logs (2026-11-28):
- Dos `.asi` (`StableExpansion.asi`, `StableExpansionRuntime.asi`). Engancha la máquina virtual de scripts y ejecuta sus propias copias de `shop_horse_shop_sp`, `player_horse` y `camp_shadybelle` (en sus logs: `shop_interpreter`, `program_capture`, `program_hash`, `program_native_validation`). Lleva unos 1,2 MB de bytecode de scripts dentro del `.rdata` de `StableExpansion.asi`, con hashes SHA-256 de los programas originales que valida. Guarda sus caballos extra en sus propios registros.
- Su copia del establo conserva la expulsión original: las tres comparaciones `GET_ENTITY_MODEL(...) == A_C_DONKEY_01`. En su `.rdata` hay exactamente un grupo con esa forma (`03 05 02 35 | 37 <burro> | 0B | 69`, tres en pocas decenas de bytes).
- Por qué la v0.8.0 no la alcanzaba: el mod solo parchea una comparación que está en la misma región de memoria que el texto marcador del establo (`TF_SHOP_HORSE_KICK_OUT_DONKEY`). La copia se ejecuta desde otra región privada, así que cuando Stable Expansion ponía su copia, el reescaneo dejaba la expulsión intacta.

Qué hace el mod:
- Al arrancar busca `StableExpansion.asi` con `GetModuleHandleW` y escribe en el log `Stable Expansion: loaded ...` o `not loaded (vanilla stable)`. Sin él, no cambia nada.
- Con él (y `StableExpansionCompat=1`), también se parchea una comparación del burro fuera de la región del establo, pero solo si tiene la forma exacta de la expulsión (la llamada a la native antes, `IAND` después), hay al menos tres juntas dentro de `CLUSTER_BYTES` y la tabla de opcodes quedó confirmada por la forma de los `switch`. Los helpers de la mula y los demás usos del burro se dejan como están.
- Cada una se registra con sus bytes (`Stable Expansion kick-out patched (script copy)`), más un resumen por escaneo (`kick-out compares seen=..., patched by the compat rule=...`).
- En la test3 se probó una variante que además parcheaba el bytecode dentro del `.rdata` de `StableExpansion.asi`, y se descartó: bastaba con las copias en memoria.

Probado en juego (2026-11-30, Stable Expansion 1.0.x): el primer escaneo parcheó las tres comparaciones originales y las tres de la copia. En las cargas siguientes la copia conserva nuestro parche, así que solo se ven y se parchean las tres originales. El burro entra al establo; el burro y la mula pintada se guardan, se recuperan y se conservan al cargar con su aspecto, también por encima del número de huecos del establo original (un segundo burro).

## Natives y globales usados

| Uso | Hash |
|---|---|
| `TASK_ANIMAL_INTERACTION` | `0xCD181A959CFDD7F4` |
| `GET_PLAYER_INTERACTION_TARGET_ENTITY` | `0x3EE1F7A8C32F24E1` |
| `_MODIFY_PLAYER_UI_PROMPT_FOR_PED` | `0xA3DB37EDF9A74635` |
| `_UI_PROMPT_*` (register, text, hold, standard, group, visible, enabled) | ver `CarePrompts.cpp` |
| `_INVENTORY_GET_INVENTORY_ITEM_COUNT_WITH_ITEMID` | `0xE787F05DFC977BDE` |
| `GET_ATTRIBUTE_BASE_RANK` (suciedad = 16) | `0x147149F2E909323C` |
| `GET_MISSION_FLAG` | `0xB15CD1CF58771DE1` |
| `DOES_TEXT_LABEL_EXIST` | `0x73C258C68D6F55B6` |
| `_GET_LABEL_TEXT_2` | `0x3429670F9B9EF2D3` |
| `GET_CURRENT_LANGUAGE` | `0xDB917DA5C6835FCC` |
| `SET_ATTRIBUTE_BASE_RANK` | `0x5DA12E025D47D4E5` |
| `GET_MAX_ATTRIBUTE_RANK` | `0x704674A0535A471D` |
| `GET_DEFAULT_ATTRIBUTE_RANK` | `0x958DD43D41F89A47` |
| `GET_PED_MAX_HEALTH` | `0x4700A416E8324EF3` |
| `_GET_PED_MAX_STAMINA` | `0xCB42AFE2B613EE55` |
| Global de uso de objetos de `player_horse` | `Global_1900372` |
| `TASK_CARRIABLE` | `0xF0B4F759F35CC7F5` |
| `_GET_SADDLE_HORSE_FOR_PLAYER` / `_SET_PED_AS_SADDLE_HORSE_FOR_PLAYER` | `0xB48050D326E9A2F3` / `0xD2CB0FB0FDCB473D` |
| `_SET_PED_ACTIVE_PLAYER_HORSE` / `SET_PED_AS_TEMP_PLAYER_HORSE` | `0x8FBF9EDB378CCB8C` / `0x227B06324234FB09` |
| `REMOVE_SHOP_ITEM_FROM_PED_BY_CATEGORY` / `_APPLY_SHOP_ITEM_TO_PED` | `0xDF631E4BCE1B1FC4` / `0xD3A7B003ED343FD9` |
| `INVENTORY_GET_GUID_FROM_ITEMID` | `0x886DFD3E185C8A89` |
| `_INVENTORY_SWAP_INVENTORY_ITEM` / `_INVENTORY_EQUIP_ITEM_WITH_GUID` | `0xF2753D691BCDA314` / `0x734311E2852760D0` |
| `IS_PED_CARRYING_SOMETHING` | `0xA911EE21EDF69DAF` |
| `_INVENTORY_MOVE_INVENTORY_ITEM` | `0xDCCAA7C3BFD88862` |
| `_DELETE_WEAPON_OBJECTS_ON_HORSE` / `_GET_WEAPON_FROM_HORSE_HOLSTER` | `0xD4C6E24D955FF061` / `0xAFFD0CCF31F469B8` |
| Globales de la silla (ranura, flag de quitada, fardo, ranuras de caballo) | `Global_4189`, `Global_4190`, `Global_1900776`, `Global_1137` (+436), `Global_1900384` (+45) |
