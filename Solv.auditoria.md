# Solución de la auditoría — cambios realizados y segunda auditoría

**Fecha:** 28 de noviembre de 2026
**Base:** `AUDITORIA.md` (primera auditoría)
**Enfoque pedido:** robustez del programa y de la base de datos, y después una segunda auditoría más profunda con pruebas de todo el proceso.

---

## 1. Resumen

| | Antes | Después |
|---|---|---|
| Bugs de la primera auditoría | 12 confirmados | **12 corregidos**, cada uno con su prueba |
| Bugs nuevos de la segunda auditoría | — | **6 encontrados y corregidos** (sección 4) |
| Pruebas automáticas | 16 (1 fallando) | **266**, todas pasan en PostgreSQL, SQLite y la imagen Docker |
| Errores de TypeScript | 62 | **0** (y el build ahora los verifica) |
| Instalación nueva | arrancaba **sin tablas** | crea el esquema sola al arrancar |
| Restricciones en la base de datos | solo llaves y unicidad | + valores permitidos, fechas válidas y resultados únicos |

**Probado también con una copia de tus datos reales:** restauré el backup en un PostgreSQL aparte, arranqué la imagen nueva y corrí el mantenimiento. La migración se aplicó sola y no se perdió ningún dato (31 participantes y 5.938 respuestas antes y después). Las gráficas quedaron con categorías unificadas y no hubo ningún error 500. Después recorrí la interfaz en el navegador: digité un participante completo, revisé las 6 pestañas de Resultados de las 3 empresas, el modal individual y el Dashboard, sin errores en la consola.

> **Tu base de datos `bateria_db` no se ha modificado.** Los cambios se aplican cuando reconstruyas los contenedores (sección 6). Antes de empezar hice un backup en `backups/backup_pre_cambios_2026-11-28.sql`.

---

## 2. Cambios en el backend (y por qué)

### 2.1 Motor de cálculo

| Cambio | Archivos | Por qué |
|---|---|---|
| **Respuestas faltantes = dato perdido** (BUG-01). Cada dimensión aplica el mínimo de ítems del manual: tolera 1 faltante en Liderazgo, Relaciones sociales, Relación con colaboradores, Demandas ambientales y Vivienda; en las demás no se tolera ninguno. Si no se cumple, la dimensión, su dominio y el total quedan como **"No calculable"** (NULL). El estrés exige los 31 ítems. | `calculations/intralaboral.py`, `extralaboral.py`, `estres.py` | Antes una pregunta sin responder se calificaba como "Nunca" (4 puntos en los ítems directos), lo que inventaba puntajes de riesgo alto. Es la regla de invalidación de la sección 0 del `.md` oficial. |
| **Valores no válidos = dato perdido**, nunca 0. "Casi nunca" ya no se acepta en el estrés. | `calculations/likert.py` | Antes cualquier texto desconocido valía 0 sin aviso. "Casi nunca" no es una opción del cuestionario de estrés (que tiene 4 opciones). |
| **Redondeo half-up** (6,25 → 6,3) en todo el motor. | `calculations/rounding.py` (nuevo) | Lo exige el manual. Python `round()` usa redondeo bancario (6,25 → 6,2). |
| `classify_risk` devuelve "No calculable" si no hay puntaje y **lanza un error** si el puntaje está fuera de 0–100. | `calculations/risk_levels.py` | El manual dice que un puntaje fuera de rango es un error de cálculo, no un dato válido. Antes se "ajustaba" en silencio. |
| **El cálculo usa solo las preguntas de la forma actual** del participante y solo preguntas activas. **Borra y reinserta** todos los resultados en una sola transacción. | `calculations/calculator.py` | BUG-08: al cambiar de A a B se mezclaban respuestas (los números 1–97 existen en ambas formas) y quedaban resultados viejos de Forma A dentro del dashboard de B. |
| **Bloqueo de fila por participante** (`SELECT … FOR UPDATE`) al guardar y al calcular. | `calculator.py`, `endpoints/answers.py` | Bug nuevo (sección 4): dos guardados simultáneos del mismo participante terminaban en error 500 en PostgreSQL. |
| El total general solo se calcula si el intralaboral y el extralaboral son válidos. | `calculator.py` | El manual lo exige. |

### 2.2 Validación de datos de entrada

| Cambio | Archivos | Por qué |
|---|---|---|
| **Cada respuesta se valida antes de guardarla**: escala 0–4 o etiquetas (intra/extra), 0–3 (estrés), Sí/No (filtros), opción exacta de la ficha, números en rango (año de nacimiento 1930 a año actual − 14, horas 1–24, personas a cargo 0–30, años 0–80). Si una sola falla, **no se guarda nada** y el mensaje dice qué pregunta falló. | `services/respuestas.py` (nuevo), `endpoints/answers.py` | BUG-02 y BUG-11: antes se aceptaba cualquier texto, y escribir la edad (35) en lugar del año dejaba la edad en 1991. |
| Las opciones de la ficha se guardan con el **texto oficial exacto** ("soltero (A)" → "Soltero (a)"). | `services/respuestas.py` | Evita categorías duplicadas en las gráficas. |
| Pregunta inexistente → **422** con la lista, no 500. | `endpoints/answers.py` | BUG-03. |
| Un valor vacío **borra** la respuesta (el digitador limpió el campo). | `endpoints/answers.py` | Antes se guardaba "" como respuesta. |
| Schemas estrictos con `Literal`: estados de empresa, evaluación y participante, y forma A/B. También fechas coherentes, campos obligatorios sin solo espacios y email vacío permitido. | `schemas/*.py` | Valores mal escritos ya no llegan a la base (causa del BUG-05). |

### 2.3 Reglas de negocio y errores claros

| Cambio | Por qué |
|---|---|
| **"Completado" lo decide el backend** (`services/completitud.py`): se acepta solo con las 4 secciones completas y respetando los filtros. Si falta algo, las respuestas **se guardan igual** y se responde qué falta por sección. Un participante completado al que se le borra una respuesta vuelve a "en progreso". No se puede crear ni editar un participante como "completado" sin encuestas. | BUG-12: antes la validación solo existía en el navegador. |
| Nuevo `GET /participants/{id}/completitud`: faltantes por sección y **advertencia si la forma no coincide con la pregunta 14** de la ficha (tipo de cargo). | Recomendación de arquitectura n.º 2: un "Operario" digitado como Forma A recibía el cuestionario y los baremos equivocados. |
| Empresa **"inactivo"** bloquea nuevas evaluaciones (backend y frontend). | BUG-05: el código comparaba con "inactiva", que nunca existió. |
| Borrar una empresa con evaluaciones → **409** con mensaje claro. | BUG-06: antes era un error 500. |
| El participante debe pertenecer a la misma empresa que su evaluación. | Antes se podía crear inconsistente. |
| Listados con límite por defecto de 10.000 y nuevo `GET /participants/count`. | BUG-07: con más de 100 trabajadores "desaparecían" participantes. |
| `/summary` corregido; recalcular la evaluación informa qué participantes fallaron. | BUG-04 y errores que antes se ocultaban con `print`. |
| `GET /results/participant/{id}` **solo lee** (no recalcula en cada consulta). El Excel tampoco recalcula. | Un GET no debe escribir. Además es más rápido. |
| Los errores se registran con `logging` y ya no hay `except: pass`. | Antes un fallo de cálculo se ocultaba y el usuario veía "guardado". |

### 2.4 Reportes

| Cambio | Por qué |
|---|---|
| **El Excel usa los datos reales de la ficha**: ciudad y departamento (separados por coma), estrato, vivienda, personas a cargo, tipo de cargo, años en el cargo, horas, salario y año de nacimiento. Si un resultado no es calculable, escribe "No calculable". | BUG-10: antes escribía "Bogotá", estrato 3, 8 horas y salario "Fijo" a todos. |
| Dashboard y baremos por departamento **no cuentan los resultados "No calculable"** e ignoran resultados de otra forma. Los promedios por departamento usan redondeo half-up. | Bug nuevo (sección 4): un nivel vacío se contaba como "Sin riesgo". |

### 2.5 Base de datos

| Cambio | Archivos | Por qué |
|---|---|---|
| **La migración 001 crea el esquema completo** (idéntico al instalado). | `alembic/versions/001_initial_schema.py` | Bug nuevo: era un `pass`, así que una instalación nueva no tenía tablas. |
| **Migración 002**: normaliza valores antiguos, elimina resultados duplicados y agrega `CHECK` (estados, forma A/B, fecha fin ≥ inicio) y `UNIQUE` en resultados. | `alembic/versions/002_integridad_datos.py`, `models/*.py` | La base misma rechaza datos inválidos, aunque entren por otra vía. |
| **Migraciones automáticas al arrancar**: si la base no tiene control de versiones (como la tuya) la marca como 001 y aplica la 002. | `app/db/migrate.py` (nuevo), `Dockerfile` | Recomendación de arquitectura n.º 8 de la primera auditoría. |
| **Sin "fallback" a SQLite**; `DATABASE_URL` con `postgresql+psycopg2://` explícito. | `db/session.py`, `config.py`, `docker-compose.yml`, `.env.example` | Antes, si faltaba el driver, la app guardaba en silencio en un archivo dentro del contenedor y los datos se perdían. |
| **Las preguntas que ya no están en los JSON oficiales se desactivan** (`FA_90106`, `FA_90115` y también `FB_90089`). El cálculo ignora las inactivas. | `services/questionnaire_service.py` | Eran preguntas huérfanas con el mismo número que las preguntas filtro. |
| **Siembra de preguntas al arrancar** (no en la primera petición). | `main.py` | Bug nuevo: el Digitador pide 4 estructuras en paralelo y en una base nueva chocaban al insertar las mismas preguntas. |

### 2.6 Utilidades nuevas

- **`backup.ps1`**: backup con fecha, sin dañar tildes ni eñes (lo hace dentro del contenedor). Conserva los últimos 30 y se puede programar a diario.
- **`backend/scripts/mantenimiento.py`**: pone al día los datos existentes. Por defecto **solo simula**; `--aplicar` hace los cambios: desactiva preguntas huérfanas, re-sincroniza la demografía desde la ficha, recalcula todo e informa los "completados" a los que les faltan respuestas válidas.
- **`seed_demo_data.py` corregido**: genera datos demo válidos (filtros Sí/No y estrés sin "Casi nunca").

---

## 3. Cambios en el frontend (y por qué)

| Cambio | Por qué |
|---|---|
| `mensajeError()` en `services/api.ts`, usado en todas las pantallas. | Cuando el backend devuelve una lista de errores (422), React intentaba mostrar un objeto y **la pantalla se rompía**. |
| **Digitador**: "Guardar y Siguiente" **espera** el guardado y solo avanza si salió bien. Hay aviso al cerrar o salir con cambios sin guardar, un **resumen de lo que falta por sección** (con enlace a cada sección), la advertencia de forma vs. pregunta 14, ayuda y límites en el año de nacimiento, y el estado se relee del servidor tras guardar. | Antes cambiaba de pestaña sin esperar, los errores aparecían en otra sección y se podía perder trabajo al cerrar la pestaña. |
| **Formulario de participante**: solo cédula, nombres, apellidos y forma. Lo demográfico viene de la ficha. | Era la causa de las categorías duplicadas: enviaba "Soltero(a)", "M" y "Profesional", que no coinciden con las opciones de la ficha. |
| Evaluaciones: bloquea empresas con estado distinto de "activo". | BUG-05. |
| Dashboard inicial: usa `/participants/count`. | BUG-07. |
| Modal de resultados: muestra "No calculable" en gris. | Resultados NULL. |
| Los porcentajes de las gráficas **suman 100** (método del mayor residuo). | Antes 33 + 33 + 33 = 99. |
| **0 errores de TypeScript** y `npm run build` ahora ejecuta `tsc` antes de compilar. | Antes había 62 errores ocultos, porque el build no verificaba tipos. |

**Corrección a la primera auditoría:** la pestaña Estrés **ya ocultaba** las barras de subescalas cuando no hay datos, así que ahí no había que cambiar nada.

---

## 4. Segunda auditoría: qué se revisó y qué se encontró

### Pruebas nuevas
| Archivo | Qué cubre |
|---|---|
| `tests/test_auditoria2.py` (68 pruebas) | Reglas de invalidación (tolerancia de 1 ítem, 2 faltantes, filtros "No" y sin responder, valores inválidos, estrés con 31 ítems), redondeo half-up en 8 casos límite, **validación de 20 tipos de valores** reales y erróneos, lotes con un error que no guardan nada, normalización de opciones, borrado con valor vacío, completitud (incluida la regla de "completado"), advertencia de forma, reglas de negocio, 404 en todos los recursos, dashboard, Excel y resumen con resultados no calculables, que los GET no escriban, **4 guardados simultáneos**, **volumen de 150 participantes**, tildes y eñes, y digitación repetida comparada contra la referencia oficial. |
| `tests/test_migraciones.py` (solo PostgreSQL) | La instalación nueva produce **exactamente** el esquema de los modelos (comparación automática de Alembic). Una base antigua se actualiza sin perder datos, normalizando estados y eliminando duplicados. Las restricciones rechazan datos inválidos. |
| `test_motor_vs_documento_oficial.py` y `test_flujo_completo.py` | Ahora exigen **igualdad exacta** con el documento oficial (antes toleraban 0,1 por el redondeo). |

### Bugs nuevos encontrados (todos corregidos)
1. **Guardados simultáneos → error 500** (solo en PostgreSQL). Dos pestañas o un doble clic sobre el mismo participante hacían chocar el borrado y la inserción de resultados. Se corrigió con un bloqueo por participante y se verificó 5 veces seguidas con 4 guardados en paralelo.
2. **Instalación nueva sin tablas**: la migración inicial no hacía nada.
3. **Siembra de preguntas concurrente** en una base nueva (4 peticiones a la vez) → error de clave única.
4. **Una tercera pregunta huérfana**, `FB_90089`, que la primera auditoría no había detectado.
5. **El dashboard contaba los resultados sin nivel como "Sin riesgo"**, lo que maquillaba la distribución.
6. **Baremos por departamento podían promediar resultados de la forma anterior** tras un cambio de forma.
7. **Conflicto de guardado simultáneo sin capturar en SQLite** (encontrado al repetir las pruebas): los `flush` intermedios y el recálculo podían lanzar `IntegrityError` fuera del bloque que lo convierte en 409, y se respondía 500. Ahora todo el guardado y el recálculo responden 409 con un mensaje claro ("vuelva a guardar"). Verificado 6 veces seguidas. En PostgreSQL ya no ocurría gracias al bloqueo por participante.

### Resultados finales
| Entorno | Resultado |
|---|---|
| PostgreSQL 15 (temporal) | **266 pasan** |
| Imagen Docker del backend (Python 3.11, `requirements.txt` fijo) + PostgreSQL | **266 pasan** |
| SQLite | 263 pasan, 3 omitidas (las de migración requieren PostgreSQL) |
| TypeScript + build de producción | 0 errores, compila |
| Copia de tus datos reales + imagen nueva | migración, mantenimiento y todos los endpoints OK; sin errores 500 |
| Navegador (interfaz nueva contra la copia) | alta de participante, digitación completa de las 4 secciones, validación del año, advertencia de forma, "Completado", 6 pestañas de Resultados en 3 empresas, modal y Dashboard: **sin errores en la consola** |

**Rendimiento** (150 participantes, PostgreSQL): dashboard 0,3 s, baremos 0,1 s y Excel 1,1 s. Guardar las 4 secciones de un participante tarda menos de 1 s, mucho menos que lo que tarda una persona en digitar una encuesta.

---

### Revisión posterior en la app (reportado por el usuario)
8. **El digitador no mostraba las respuestas cargadas** (bug anterior a la auditoría). Los botones de opción
   comparan con el número de la escala (`"4"` = Siempre), pero las respuestas estaban guardadas como texto
   (`"Siempre"`, `"A veces"`), así que se veía "107 de 107 respondidas" sin ninguna opción marcada.
   - Migración `003_respuestas_escala_numerica`: convierte las respuestas de escala de texto a su número
     oficial. No pierde información y los resultados no cambian (verificado: mismos puntajes antes y después).
     Los valores no válidos (p. ej. "Casi nunca" en estrés) no se tocan.
   - El backend guarda siempre el número de la escala, aunque reciba el texto.
   - El digitador también reconoce respuestas en texto (protección adicional).
9. **Gráficas de estrés vacías sin explicación.** En las empresas demo (Acme y Tecnología), el estrés tiene
   respuestas "Casi nunca", que no es opción del cuestionario oficial de estrés (solo Siempre / Casi siempre /
   A veces / Nunca), así que es "No calculable" para todos y las gráficas salían en 0 sin decir por qué.
   Ahora el dashboard muestra cuántos participantes tienen estrés no calculable y el motivo.
   Con datos válidos (empresa asjdnijsnbdv) las gráficas de estrés A y B se muestran normalmente.

Pruebas tras estos cambios: 269 pasan en PostgreSQL; 265 pasan en SQLite (4 omitidas, requieren PostgreSQL).

### Tercera revisión: pendientes, barra de progreso y "Base Externa"
10. **Pendientes resueltos con el documento oficial** (`official_data/baremos_y_formulas_transformacion.md`,
    fuente de verdad):
    - Estrés, Tabla 4: el ítem 19 está en el grupo B y el 22 en el grupo C. El motor ya lo hacía así.
    - "Puede faltar 1": un ítem no respondido es "dato perdido (no se califica)" y el puntaje bruto es la
      "suma de las calificaciones de los ítems". El motor suma los respondidos con el mismo factor: correcto.
    - Sintomatología del estrés: el documento dice que los grupos de síntomas "son puramente descriptivos,
      no se baremizan por separado". No es una función faltante.
11. **Barra de progreso del Digitador**: contaba como respondida cualquier respuesta no vacía, aunque fuera
    inválida (p. ej. "A veces" en una pregunta filtro), y mostraba 100 % en un participante incompleto. Ahora
    solo cuenta las respuestas válidas, con la misma regla del backend, y avisa en pantalla qué valor guardado
    no es válido. La lógica quedó en `frontend/src/utils/respuestas.ts` y se probó con 14 casos.
12. **"Base Externa" clasificaba con baremos distintos a los oficiales.** Tenía una copia escrita a mano
    con 37 de 45 valores distintos al documento. Algunos eran diferencias de forma; otros, valores
    equivocados (total Forma A 18.9/26.0/31.6/38.1 en vez de 19.7/25.8/31.5/38.0; Retroalimentación A 14
    en vez de 10; Influencia extralaboral B 37.5 en vez de 31.3; total B 38.1 en vez de 38.7). Ahora pide
    los baremos al backend (`GET /results/baremos-oficiales`, los mismos del motor) y redondea igual que él.
13. **"Base Externa" mostraba el TOTAL GENERAL como "síntomas fisiológicos" del estrés**: leía la columna
    133 del Excel, que es el nivel del total general. Ya no lee esas columnas (no existen en el Excel).
14. **"Base Externa", otros arreglos**:
    - Error claro si el archivo no tiene el formato esperado (antes mostraba gráficas en cero).
    - Acepta `.XLSX` en mayúsculas y permite volver a cargar el mismo archivo.
    - Edad y antigüedad usan los mismos rangos que el dashboard de la app. Antes: 25 años caía en
      "26 A 30", un año de nacimiento vacío daba "31 o Más" y una antigüedad vacía se contaba como
      "Menos de un año".
    - Ya no se pierden quienes tienen 10 o más personas a cargo.
    - El área vacía cuenta como "No especificado", igual que en la app.
15. **Redondeo de promedios (backend)**: el promedio por departamento (21.4 + 39.3) / 2 = 30.35 exacto daba
    30.3 por un error de coma flotante (30.3499999…), cuando el redondeo oficial da 30.4. `round1` ahora
    descarta ese ruido. Se recalcularon las 3 evaluaciones y ningún resultado individual cambió; solo afecta
    promedios que caen justo en un límite.

**Verificación de "Base Externa":** se exportó el Excel de cada una de las 3 empresas de prueba y se cargó en
Base Externa. Coinciden con el dashboard de la app los niveles de riesgo de todas las dimensiones, dominios,
totales, extralaboral y estrés (55 grupos por empresa), y las 606 celdas de la tabla de baremos por
departamento.

Pruebas tras la tercera revisión: 268 pasan en SQLite (4 omitidas, requieren PostgreSQL); TypeScript sin errores.

## 5. Lo que encontrarás en tus datos actuales al actualizar

La simulación del mantenimiento sobre la copia de tu base indicó:
- Se corrigen desde la ficha 31 valores de sexo ("M" → "Masculino"), 1 de estado civil, 1 de nivel educativo y 26 de antigüedad.
- **Los 30 participantes "completado" quedan señalados como incompletos** con la validación nueva. Son datos demo generados por la versión anterior de `seed_demo_data.py`: las preguntas filtro se respondieron con "Casi siempre" en lugar de Sí/No y el estrés tiene "Casi nunca". Por eso su **estrés sale "No calculable"**, lo cual es correcto. Recomendación: **borrar las empresas demo** antes de digitar encuestas reales, o regenerarlas con el `seed_demo_data.py` corregido.
- Los participantes 23 a 32 (empresa "asjdnijsnbdv") tienen el mismo problema en las preguntas filtro.

---

## 6. Cómo aplicar los cambios a tu instalación

```powershell
# 1. Backup (ya hice uno, pero conviene uno justo antes)
powershell -ExecutionPolicy Bypass -File .\backup.ps1

# 2. Reconstruir y arrancar (aplica las migraciones y desactiva las preguntas huérfanas automáticamente)
docker-compose up --build -d
docker logs bateria_backend   # debe decir "Migraciones aplicadas"

# 3. Ver qué haría el mantenimiento (no cambia nada)
docker exec bateria_backend python -m scripts.mantenimiento

# 4. Aplicarlo
docker exec bateria_backend python -m scripts.mantenimiento --aplicar
```

Si algo saliera mal, el backup se restaura con `GUIA_BACKUP.md`.

---

## 7. Pendientes y decisiones a confirmar

1. ~~Ítems 19 y 22 del estrés~~: **resuelto**, coincide con el documento oficial (punto 10).
2. ~~Interpretación de "puede faltar 1"~~: **resuelto**, coincide con el documento oficial (punto 10).
3. ~~Ayuda de antigüedad~~: **resuelto (decisión del usuario, 2026-11-29): 0 = menos de un año**, como dice `ficha_datos_generales.json`. Así esas personas aparecen en la categoría "Menos de un año" de las gráficas. La indicación "escriba 1" de `Pendientes.md` queda descartada (no se modificó `official_data`).
4. **No implementado (opcional):** digitación con teclado (teclas 0–4 y avance automático), baremos en archivos JSON en lugar de código Python, y paginación visual de la tabla de participantes (el límite de 10.000 ya cubre el caso real).
5. **Archivos movidos, no borrados** (no hay git para recuperarlos): `backend/obsoletos/` contiene `seeds.py` (insertaba preguntas "[PREGUNTA DE PRUEBA]"), `reset_alembic.py` (borraba el control de versiones, ahora peligroso) e `insert_test_participants.py` (dependía de `seeds.py`). `frontend/obsoletos/` contiene `RiskStackedBarChart.tsx` (código muerto con un bug de porcentajes) y `storage.ts` (importaba módulos inexistentes). Puedes borrar ambas carpetas cuando quieras.

---

## 8. Archivos modificados

**Backend:** `app/main.py`, `app/core/config.py`, `app/db/session.py`, `app/db/migrate.py` (nuevo), `app/models/{company,evaluation,participant,result}.py`, `app/schemas/{answer,company,evaluation,participant,result}.py`, `app/api/endpoints/{answers,companies,evaluations,participants,questions,results}.py`, `app/calculations/{calculator,intralaboral,extralaboral,estres,likert,risk_levels,dashboard_stats,baremos_stats}.py`, `app/calculations/rounding.py` (nuevo), `app/services/questionnaire_service.py`, `app/services/{respuestas,completitud}.py` (nuevos), `app/reports/excel_exporter.py`, `alembic/env.py`, `alembic/versions/001_initial_schema.py`, `alembic/versions/002_integridad_datos.py` (nuevo), `scripts/mantenimiento.py` (nuevo), `seed_demo_data.py`, `Dockerfile`.
**Pruebas:** `tests/test_auditoria2.py` y `tests/test_migraciones.py` (nuevos); `test_flujo_completo.py`, `test_motor_vs_documento_oficial.py` y `test_excel_export.py` actualizados.
**Frontend:** `services/api.ts`, `pages/{Digitador,Participants,Dashboard,Evaluations,Companies,Results}.tsx`, `components/ParticipantResultsModal.tsx`, `utils/dashboardUtils.ts`, `package.json` y correcciones de tipos en `components/{Dashboard,CombinedDashboard,ExtralaboralDashboard,StressDashboard,Layout}.tsx`, `components/charts/*`, `components/ui/*` y `utils/external-parsers/intralaboralParser.ts`.
**Raíz:** `backup.ps1` (nuevo), `docker-compose.yml`, `.env.example`, `README.md`.
