# Plan de Desarrollo Técnico por Sprints — EcoBolsillo

> **Proyecto:** EcoBolsillo — Aplicación móvil de auditoría de consumo y gastos personales sin escritura mediante sensores del teléfono  
> **Institución:** Instituto Superior Tecnológico Alberto Enríquez  
> **Carrera / Asignatura:** Tecnología Superior en Desarrollo de Software (3 "A") — Desarrollo de Aplicaciones Móviles  
> **Responsable:** Pavón Jajoy Diana Isabel  
> **Fecha de planificación:** Noviembre – Diciembre 2026  
> **Metodología:** Ágil Scrum (4 Sprints de 2 semanas · Horizonte total: 8 semanas)

---

## 1. Propósito y Alineación Técnica

Este documento consolida la **Propuesta de Proyecto EcoBolsillo** (enfocada en inclusión financiera, enfoque *cero escritura*, procesamiento 100% local y gratuidad total) con los lineamientos técnicos de la **Guía de Investigación y Aprendizaje Autónomo: App móvil multiplataforma con React Native y Expo** y el estado actual del repositorio inicializado en `EcoBolsillo/`.

### 1.1 Reconciliación Tecnológica (Propuesta vs. Repositorio Actual)

Aunque la propuesta inicial contemplaba *Flutter o React Native*, el repositorio ya inicializado define **React Native + Expo SDK 58** como plataforma oficial alineada a la asignatura:

| Componente | Especificación en Propuesta | Implementación Confirmada en el Proyecto (`EcoBolsillo/`) |
| :--- | :--- | :--- |
| **Framework móvil** | Flutter o React Native (multiplataforma) | **React Native `0.88.1`** + **Expo SDK `58` (`~58.1.0`)** + **React `19.3.0`** |
| **Lenguaje y tipado** | Dart / JavaScript / TypeScript | **TypeScript `~6.0.3`** (`strict: true`, alias `@/*` hacia `./src/*`) |
| **Navegación** | Pantallas con botones inferiores grandes | **Expo Router `~58.0.33`** (enrutamiento por archivos en `src/app/`, `typedRoutes: true`) |
| **Base de datos local** | SQLite o Hive (sin servidores) | **SQLite local (`expo-sqlite`)** con almacenamiento 100% offline |
| **Captura de voz (STT)** | APIs nativas gratuitas (`SpeechRecognizer`) | Reconocimiento de voz nativo Android/iOS integrado vía módulo Expo/RN en *Development Build* |
| **Visión / OCR local** | Google ML Kit (Text Recognition) 100% local | Cámara (`expo-camera`) + Google ML Kit Text Recognition on-device en *Development Build* |
| **Compilación y entrega** | APK instalable / pruebas en físico | **EAS Build** (`preview` APK / `development` build) y actualizaciones OTA (`eas update`) |

> [!IMPORTANT]
> **Consideración crítica sobre Expo Go vs. Development Build:**  
> De acuerdo con `AGENTS.md` y la Guía de la asignatura, **Expo Go** incluye únicamente los módulos nativos estándar de Expo. Por ello, los **Sprints 1 y 2** se validarán rápidamente en Expo Go, mientras que a partir del **Sprint 3** (al integrar **Google ML Kit OCR** y **Speech-to-Text nativo**) se generará una **Development Build** mediante `eas build --profile development` (o `npx expo run:android`) utilizando *Continuous Native Generation (CNG)* desde `app.json`, sin editar manualmente las carpetas `android/` o `ios/`.

### 1.2 Estado Inicial del Repositorio

Actualmente el proyecto `EcoBolsillo/` ya ejecutó `npm run reset-project` (el código de ejemplo quedó archivado en `example/`) y cuenta con:
- Configuración base en [`package.json`](../package.json), [`app.json`](../app.json) (`scheme: "ecobolsillo"`, `reactCompiler: true`, `typedRoutes: true`) y [`tsconfig.json`](../tsconfig.json).
- Punto de entrada mínimo en [`src/app/_layout.tsx`](../src/app/_layout.tsx) y [`src/app/index.tsx`](../src/app/index.tsx).

---

## 2. Arquitectura Técnica Objetivo

Siguiendo el patrón de **3 capas desacopladas** de la guía (adaptado a la raíz `src/` configurada en este repositorio), las pantallas nunca invocan directamente al hardware ni contienen SQL o lógica de parseo:

```mermaid
flowchart TD
    subgraph C1["Capa 1: Presentación (src/app/ y src/components/)"]
        T1["Panel Principal (index.tsx)\nBotones: Hablar Gasto / Escanear"]
        T2["Servicios y Medidores (medidores.tsx)\nLecturas de Agua y Luz"]
        T3["Auditoría y Gráficos (auditoria.tsx)\nAlertas, Ahorro y Metas"]
        T4["Historial (historial.tsx)\nListado y Detalle Local"]
    end

    subgraph C2["Capa 2: Lógica, Datos y Auditoría (src/data/, src/lib/, src/services/)"]
        D1["data/categorias.ts\nCategorías, palabras clave y umbrales"]
        L1["lib/database.ts\nEsquema y CRUD SQLite"]
        S1["services/voiceParser.ts\nNLP local de montos y categorías"]
        S2["services/ocrParser.ts\nExtractor de tickets y medidores"]
        S3["services/auditor.ts\nClasificador local y detector de fugas/picos"]
    end

    subgraph C3["Capa 3: Hardware y Módulos Nativos (src/hooks/ + Expo / ML Kit)"]
        H1["Micrófono / SpeechRecognizer nativo"]
        H2["Cámara (expo-camera) + Google ML Kit OCR"]
        H3["Almacenamiento (expo-sqlite) + Háptica (expo-haptics)"]
        H4["Notificaciones locales (expo-notifications)"]
    end

    C1 --> C2
    C2 --> C3
```

### 2.1 Estructura de Carpetas Planificada

```text
EcoBolsillo/
├── app.json                       # Permisos (cámara, micrófono), plugins y configuración EAS
├── eas.json                       # Perfiles: development, preview (APK), production (AAB)
├── docs/
│   ├── investigacion.md           # Respuestas de los 4 bloques de investigación guiada
│   ├── bitacora_errores.md        # Registro de fallos, causa raíz y solución
│   └── PLAN_DESARROLLO.md         # Este plan técnico por sprints
└── src/
    ├── app/
    │   ├── _layout.tsx            # Stack raíz, inicialización SQLite y proveedor de tema
    │   ├── (tabs)/
    │   │   ├── _layout.tsx        # Barra de pestañas inclusiva (íconos grandes, alto contraste)
    │   │   ├── index.tsx          # Inicio: ahorro mensual, alertas y botones gigantes de captura
    │   │   ├── medidores.tsx      # Registro y seguimiento de medidores de agua (m³) y luz (kWh)
    │   │   ├── auditoria.tsx      # Gráficos mensuales, clasificación y anomalías/fugas
    │   │   └── historial.tsx      # Historial de gastos y lecturas con filtros rápidos
    │   ├── capturar-voz.tsx       # Flujo modal/pantalla "Hablar Gasto" (Speech-to-Text)
    │   └── escaner-ocr.tsx        # Flujo modal/pantalla "Escanear Ticket / Nuevo Medidor"
    ├── components/
    │   ├── BigActionButton.tsx    # Botones inclusivos (>= 56dp, alto contraste, háptica)
    │   ├── AlertCard.tsx          # Tarjetas de alerta temprana (fuga de agua / pico eléctrico)
    │   ├── ConfirmEntrySheet.tsx  # Confirmación sin escritura (chips táctiles de ajuste rápido)
    │   └── ConsumptionChart.tsx   # Visualización simple de consumo y ahorro estimado
    ├── data/
    │   ├── categorias.ts          # Catálogo: Alimentación, Hogar, Transporte, Agua, Luz, Otros
    │   └── consejos.ts            # Recomendaciones prácticas de ahorro doméstico
    ├── lib/
    │   └── database.ts            # Conexión expo-sqlite, migraciones y consultas tipadas
    ├── services/
    │   ├── voiceParser.ts         # Interpretación de frases dictadas -> monto + categoría
    │   ├── ocrParser.ts           # Parseo de texto OCR de facturas/tickets y medidores
    │   └── auditor.ts             # Motor local de clasificación, promedio histórico y anomalías
    └── hooks/
        ├── useVoiceCapture.ts     # Gestión de permisos de micrófono y sesión STT
        └── useOcrScanner.ts       # Gestión de permisos de cámara, captura y ML Kit
```

### 2.2 Modelo de Datos Local (SQLite)

```mermaid
erDiagram
    CATEGORIAS {
        string id PK
        string nombre
        string icono
        string color
        string palabras_clave
    }
    GASTOS {
        integer id PK
        real monto
        string categoria_id FK
        string descripcion
        string origen "voz | ocr_ticket | rapido"
        string texto_crudo
        real confianza
        string fecha_iso
    }
    LECTURAS_MEDIDOR {
        integer id PK
        string tipo "agua | luz"
        real valor_lectura
        real consumo_calculado
        real costo_estimado
        string foto_uri
        string fecha_iso
    }
    ALERTAS {
        integer id PK
        string tipo "fuga_agua | pico_luz | gasto_anomalo"
        string mensaje
        string severidad "media | alta"
        integer leida
        string fecha_iso
    }

    CATEGORIAS ||--o{ GASTOS : clasifica
```

---

## 3. Roadmap General por Sprints (8 Semanas)

```mermaid
flowchart LR
    S1["Sprint 1 (Sem 1-2)\nInvestigación, UX Inclusivo\ny Setup Expo SDK 58"] --> S2["Sprint 2 (Sem 3-4)\nMVP Navegable, SQLite\ny UI Cero Escritura"]
    S2 --> S3["Sprint 3 (Sem 5-6)\nVoz (STT), OCR ML Kit\ny Development Build"]
    S3 --> S4["Sprint 4 (Sem 7-8)\nAuditoría Local, Gráficos,\nPruebas Familias y APK EAS"]
```

| Sprint | Semanas | Enfoque Principal | Entorno de Prueba | Entregable Clave |
| :--- | :---: | :--- | :--- | :--- |
| **Sprint 1** | 1 – 2 | Investigación guiada, requisitos, prototipo Figma inclusivo y arquitectura base | Expo Go | `investigacion.md`, Prototipo UI/UX, Esqueleto Expo Router |
| **Sprint 2** | 3 – 4 | Base de datos SQLite local, capa de datos, diseño inclusivo y flujo MVP sin teclado | Expo Go | MVP offline funcional con persistencia SQLite |
| **Sprint 3** | 5 – 6 | Captura por voz (STT nativo), escáner OCR (ML Kit local) y Development Build | Development Build (EAS) | Módulos Voz + OCR integrados en dispositivo real |
| **Sprint 4** | 7 – 8 | Motor de clasificación/anomalías, gráficos, pruebas con familias y compilación APK | APK (`preview` EAS) | App completa, APK instalable, video y bitácora |

---

## 4. Planificación Detallada por Sprints

### Sprint 1 (Semanas 1 – 2): Investigación Guiada, Diseño UI/UX Inclusivo y Base Técnica

#### Objetivo del Sprint
Completar la investigación técnica exigida por la guía de la asignatura, validar el entorno de desarrollo sobre **Expo SDK 58** en el repositorio `EcoBolsillo` y diseñar el prototipo de interfaz inclusiva bajo el principio *"cero escritura"*.

#### Tareas
1. **S1-T1 — Investigación guiada (4 bloques de la guía):** Redactar con fuentes oficiales (`docs.expo.dev`, `reactnative.dev`, `es.react.dev`) las 12 respuestas de los Bloques A (Fundamentos y *Development Build*), B (Componentes, Hooks y Flexbox), C (Permisos de hardware y almacenamiento local) y D (APK/AAB, tiendas y EAS Update).
2. **S1-T2 — Verificación y limpieza del entorno:** Validar versiones locales (`node -v >= 22`, `npx expo-doctor`, `npx tsc --noEmit`, `npx expo lint`), verificar conexión con Expo Go en dispositivo físico (LAN y `--tunnel`) y configurar estructura inicial de `docs/`.
3. **S1-T3 — Levantamiento de requisitos y casos reales:** Recopilar ejemplos reales de tickets de compra locales y fotografías de medidores de agua/luz para definir formatos numéricos y reglas de parseo.
4. **S1-T4 — Diseño UI/UX inclusivo en Figma:** Diseñar las pantallas principales optimizadas para jóvenes, adultos y adultos mayores:
   - Barra inferior fija con dos acciones protagónicas de gran tamaño: **"Hablar Gasto"** y **"Escanear Ticket / Nuevo Medidor"**.
   - Tarjetas de alto contraste para ahorro mensual estimado y alertas del hogar.
   - Flujo de confirmación en 1 toque sin teclado alfabético obligatorio.
5. **S1-T5 — Definición arquitectónica y navegación raíz:** Estructurar `src/app/(tabs)/_layout.tsx` con las pestañas principales (*Inicio*, *Medidores*, *Auditoría*, *Historial*), definir el esquema SQLite en documento técnico y crear las interfaces TypeScript base (`src/data/categorias.ts`).

#### Entregables del Sprint 1
- Documento [`docs/investigacion.md`](investigacion.md) completo con citas oficiales.
- Prototipo interactivo en Figma (pantallas de inicio, voz, escáner, medidores e historial).
- Arquitectura de carpetas `src/` y navegación inicial por pestañas ejecutándose en Expo Go.
- Inicio del registro en [`docs/bitacora_errores.md`](bitacora_errores.md).

#### Criterios de Aceptación (DoD)
- `npx expo lint` y `npx tsc --noEmit` finalizan con 0 errores.
- Las pestañas base navegan correctamente en Android/iOS mediante Expo Go.
- El prototipo UI cumple criterios de legibilidad (botones principales destacados, máximo 3–4 acciones por vista).

---

### Sprint 2 (Semanas 3 – 4): MVP Estructural, Base de Datos SQLite e Interfaz "Cero Escritura"

#### Objetivo del Sprint
Construir el **Producto Mínimo Viable (MVP)** 100% funcional offline con persistencia local en **SQLite**, implementar la interfaz inclusiva reutilizable y garantizar que el usuario pueda registrar, consultar y gestionar gastos y lecturas antes de acoplar el reconocimiento por voz y OCR nativo.

#### Tareas
1. **S2-T1 — Instalación de dependencias core compatibles con SDK 58:** Instalar con `npx expo install`: `expo-sqlite`, `expo-haptics`, `expo-camera` (y librería de íconos/vectores incluida). Verificar compatibilidad con `npx expo-doctor`.
2. **S2-T2 — Capa de persistencia SQLite (`src/lib/database.ts`):** Implementar inicialización automática de tablas (`categorias`, `gastos`, `lecturas_medidor`, `alertas`), carga inicial de categorías predeterminadas y funciones CRUD asíncronas con manejo de errores.
3. **S2-T3 — Capa de datos y consejos (`src/data/`):** Definir catálogo de categorías (*Alimentación*, *Hogar*, *Transporte*, *Agua*, *Luz*, *Otros*), colores identificadores, palabras clave iniciales y consejos de ahorro doméstico.
4. **S2-T4 — Componentes UI inclusivos (`src/components/`):** Desarrollar `BigActionButton` (área táctil amplia, retroalimentación con `expo-haptics`), `AlertCard` y `ConfirmEntrySheet` (selección rápida de categoría por íconos grandes y ajuste numérico mediante botones `+$1`, `+$5`, `-$1` sin requerir teclado).
5. **S2-T5 — Pantallas MVP en `src/app/(tabs)/`:**
   - `index.tsx`: Resumen de gasto del mes, ahorro estimado, alertas activas y botones inferiores **"Hablar Gasto"** y **"Escanear Ticket / Nuevo Medidor"**.
   - `medidores.tsx`: Visualización de historial de lecturas de agua y luz y cálculo de consumo diferencial entre lecturas consecutivas.
   - `historial.tsx`: Listado eficiente con `FlatList`, recarga con `useFocusEffect`, filtros por tipo/categoría y opción controlada de eliminación/limpieza.
6. **S2-T6 — Soporte de accesibilidad y modo oscuro:** Adaptar paleta de colores de alto contraste con `useColorScheme` y propiedades `accessibilityLabel` / `accessibilityRole` en todos los controles.

#### Entregables del Sprint 2
- MVP ejecutable en Expo Go con almacenamiento SQLite persistente tras cerrar y reabrir la app.
- Módulo `src/lib/database.ts` probado con datos semilla de gastos y medidores.
- Pantallas `Inicio`, `Medidores` e `Historial` integradas con la capa `src/data/` y `src/lib/`.
- Capturas de pantalla del MVP funcionando en teléfono físico y actualización de `bitacora_errores.md`.

#### Criterios de Aceptación (DoD)
- Ninguna pantalla importa directamente consultas SQL crudas ni lógica de hardware sin pasar por `lib/`, `data/` o `hooks/`.
- Al reiniciar la aplicación, todos los gastos y lecturas de medidores permanecen intactos en SQLite.
- El usuario puede completar un registro de prueba en menos de 3 toques sin abrir el teclado del sistema.

---

### Sprint 3 (Semanas 5 – 6): Sensores Inteligentes (Voz STT + OCR ML Kit) y Development Build

#### Objetivo del Sprint
Integrar los sensores del dispositivo (**micrófono** con reconocimiento de voz nativo y **cámara** con **Google ML Kit Text Recognition** ejecutado 100% localmente) y migrar las pruebas de Expo Go a una **Development Build** compilada con EAS.

#### Tareas
1. **S3-T1 — Spike técnico de módulos nativos (SDK 58):** Evaluar y seleccionar paquetes compatibles con React Native `0.88` / Expo SDK `58` y *New Architecture* para:
   - Reconocimiento de voz nativo on-device/OS (`SpeechRecognizer` en Android / `SFSpeechRecognizer` en iOS).
   - Google ML Kit Text Recognition local (sin envío de imágenes a la nube).
2. **S3-T2 — Configuración de permisos y plugins en `app.json`:** Declarar los textos explicativos en español dentro de `expo.plugins` (permiso de cámara para tickets/medidores y permiso de micrófono/reconocimiento de voz para dictado de gastos) y manejar explícitamente estados de **permiso denegado** con botón hacia Ajustes del teléfono.
3. **S3-T3 — Configuración de EAS y Development Build:** Instalar/usar `npx eas-cli@latest`, configurar `eas.json` con perfil `development` (`developmentClient: true`, distribución interna) y generar el cliente de desarrollo para pruebas en celular físico.
4. **S3-T4 — Módulo de Captura por Voz (`useVoiceCapture.ts` + `voiceParser.ts` + `capturar-voz.tsx`):**
   - Capturar dictado en español (ej. *"Gasté doce dólares en el supermercado"*, *"Pagué 8.50 de transporte"*).
   - Implementar motor local de extracción (`RegExp` + diccionario de números hablados + palabras clave) para identificar monto, descripción y categoría sugerida.
   - Presentar tarjeta de confirmación visual con un toque ("Guardar" o corregir categoría con un ícono).
5. **S3-T5 — Módulo de Escáner OCR (`useOcrScanner.ts` + `ocrParser.ts` + `escaner-ocr.tsx`):**
   - Implementar cámara con guía visual de encuadre (modo **Ticket/Factura** y modo **Medidor Agua/Luz**).
   - Procesar la imagen localmente con Google ML Kit Text Recognition.
   - Extraer automáticamente el valor total en tickets (`TOTAL`, `$`, montos decimales) o los dígitos de lectura en medidores (m³ / kWh), mostrando confirmación rápida antes de persistir en SQLite.
6. **S3-T6 — Pruebas de campo de sensores:** Probar el módulo de voz con distintas entonaciones/ruido moderado y el escáner OCR con al menos 10 tickets reales y 5 lecturas de medidores bajo diferentes condiciones de luz (habilitando linterna/flash de `expo-camera`).

#### Entregables del Sprint 3
- Archivo `eas.json` configurado y **Development Build** funcional instalada en dispositivo físico.
- Flujo completo **"Hablar Gasto"** guardando registros reales en SQLite.
- Flujo completo **"Escanear Ticket / Nuevo Medidor"** extrayendo texto con ML Kit 100% offline.
- Documento de casos de prueba de precisión de parseo (voz y OCR) y actualización de `bitacora_errores.md`.

#### Criterios de Aceptación (DoD)
- Ni el módulo de voz ni el de OCR envían datos a APIs externas de pago o servidores propios (operación validada en modo avión cuando el motor del dispositivo lo soporte).
- Si el usuario niega permisos de cámara o micrófono, la app no colapsa y muestra una explicación clara con opción de reintento o acceso a configuración.
- El flujo completo desde captura hasta guardado en SQLite toma menos de 5 segundos tras la captura.

---

### Sprint 4 (Semanas 7 – 8): Auditoría Local, Detección de Anomalías, Pruebas con Familias y Entrega EAS

#### Objetivo del Sprint
Desarrollar el motor local de clasificación y detección de anomalías (posibles fugas de agua o picos eléctricos), construir los gráficos de auditoría y ahorro mensual, validar la usabilidad con usuarios reales y compilar el **APK final** mediante EAS Build junto con todos los entregables académicos.

#### Tareas
1. **S4-T1 — Motor de clasificación y auditoría local (`src/services/auditor.ts`):**
   - Clasificador local automático de gastos (reglas ponderadas + historial del usuario para aprender asociaciones frecuentes localmente).
   - Algoritmo de auditoría de servicios básicos: comparación de consumo diario/semanal frente al promedio histórico del hogar; disparo de alerta temprana cuando el consumo de agua o energía supere un umbral porcentual (ej. `+25%` respecto a la línea base) indicando **posible fuga de agua** o **pico de consumo eléctrico**.
   - Cálculo de **ahorro estimado mensual** respecto al presupuesto o mes anterior.
2. **S4-T2 — Panel estadístico y alertas (`src/app/(tabs)/auditoria.tsx` + `ConsumptionChart.tsx`):**
   - Gráficos simples y de colores intuitivos por categoría y evolución mensual de agua/luz.
   - Meta de ahorro mensual con barra de progreso visual y mensajes motivacionales.
   - Notificaciones locales preventivas opcionales (`expo-notifications`) cuando se detecta una anomalía tras registrar una nueva lectura.
3. **S4-T3 — Pruebas de usabilidad con familias y adultos mayores:**
   - Realizar sesiones guiadas con al menos 3–5 usuarios representativos del público objetivo (amas de casa, padres/madres, estudiantes o adultos mayores).
   - Evaluar tasa de éxito en registrar un gasto por voz, escanear un ticket e interpretar alertas sin ayuda técnica; aplicar ajustes de tamaño de texto, contraste o mensajes.
4. **S4-T4 — Estabilización, calidad de código y actualización OTA:**
   - Ejecutar `npx expo lint`, `npx tsc --noEmit` y `npx expo-doctor` corrigiendo cualquier advertencia.
   - Verificar funcionamiento integral en dispositivo físico (limpiando caché con `npx expo start -c`).
5. **S4-T5 — Compilación final con EAS Build y documentación de entrega:**
   - Configurar perfil `preview` (generación de **APK** instalable directamente en Android) y perfil `production` (AAB) en `eas.json`.
   - Ejecutar `npx eas-cli@latest build -p android --profile preview` y probar la instalación limpia del APK en un teléfono sin Expo Go.
   - Redactar [`README.md`](../README.md) completo (requisitos, instalación, arquitectura, guía de compilación), recopilar capturas de todas las pantallas, cerrar [`docs/bitacora_errores.md`](bitacora_errores.md) y grabar el video demostrativo (máximo 3 minutos explicando arquitectura y funcionamiento).

#### Entregables del Sprint 4 (Cierre del Proyecto)
- Código fuente final en repositorio GitHub ordenado y tipado (`src/`, `docs/`, `README.md`).
- **APK generado con EAS Build** verificado en teléfono Android físico.
- Reporte breve de pruebas de usabilidad con usuarios reales y ajustes aplicados.
- Capturas de pantalla de todas las pestañas funcionando en celular real.
- Video demostrativo (≤ 3 min) explicando las decisiones técnicas y la solución implementada.
- [`docs/bitacora_errores.md`](bitacora_errores.md) completo (error, causa y solución).

#### Criterios de Aceptación (DoD)
- Todas las pantallas operan sin errores ni cierres inesperados en el APK instalado.
- El motor de auditoría detecta correctamente un incremento anómalo simulado en lectura de medidor y genera la alerta visible en el panel principal.
- Se cumplen al 100% los criterios de excelencia de la rúbrica de evaluación de la asignatura (investigación, funcionamiento, mejora/complejidad técnica, código y orden, presentación y bitácora).

---

## 5. Matriz de Trazabilidad (Propuesta + Guía vs. Sprints)

| Requisito / Criterio | Origen | Sprint Asignado | Evidencia / Verificación |
| :--- | :--- | :---: | :--- |
| Investigación 12 preguntas con fuentes oficiales | Guía (Secc. 3 y 8) | Sprint 1 | `docs/investigacion.md` |
| Interfaz inclusiva "cero escritura", botones grandes | Propuesta (Secc. 5 y 9) | Sprint 1 – 2 | Prototipo Figma + `BigActionButton` + pruebas familiares |
| Persistencia 100% local en SQLite | Propuesta (Secc. 8) | Sprint 2 | `src/lib/database.ts` + pruebas tras reinicio |
| Captura de gastos por voz (Speech-to-Text nativo) | Propuesta (Secc. 5 y 7) | Sprint 3 | `capturar-voz.tsx` + `voiceParser.ts` |
| Escáner OCR local con Google ML Kit (tickets/medidores) | Propuesta (Secc. 5 y 8) | Sprint 3 | `escaner-ocr.tsx` + `ocrParser.ts` + Development Build |
| Clasificación local y detección de fugas/picos | Propuesta (Secc. 5 y 7) | Sprint 4 | `auditor.ts` + tarjetas `AlertCard` |
| Gráficos de consumo mensual y ahorro estimado | Propuesta (Secc. 7 y 9) | Sprint 4 | `auditoria.tsx` + `ConsumptionChart.tsx` |
| Compilación en nube con EAS Build (APK) | Guía (Secc. 7 y 8) | Sprint 4 | `eas.json` + enlace/APK instalado |
| Bitácora de errores, README, capturas y video ≤ 3 min | Guía (Secc. 8) | Sprint 1 – 4 | `README.md`, `docs/bitacora_errores.md`, media |

---

## 6. Gestión de Riesgos Técnicos y Mitigación

| Riesgo Identificado | Probabilidad | Impacto | Plan de Mitigación |
| :--- | :---: | :---: | :--- |
| **Incompatibilidad de librería OCR/Voz con Expo Go** | Alta | Alto | No depender de Expo Go desde el Sprint 3; configurar `eas.json` con *Development Build* y validar soporte para React Native `0.88` (*New Architecture*) antes de codificar. |
| **Lectura OCR imprecisa en medidores con poca luz o reflejos** | Media | Alto | Activar soporte de flash/linterna en `expo-camera`, añadir guía visual de encuadre y ofrecer pantalla de confirmación táctil rápida para ajustar dígitos sin teclado complejo. |
| **Variaciones de dictado por voz en español local** | Media | Medio | Construir parser flexible con sinónimos cotidianos (*"luca"*, *"dólares"*, *"en el mercado"*) y confirmación rápida de monto/categoría en un toque. |
| **Cola de compilación gratuita en EAS Build lenta al cierre** | Media | Medio | Generar el *Development Build* al inicio del Sprint 3 y lanzar el APK `preview` con al menos 48 horas de anticipación antes de la entrega final. |
| **Denegación accidental de permisos de cámara o micrófono** | Media | Medio | Implementar pantallas educativas amigables (lenguaje sencillo para todo público) con acceso directo a Configuración del sistema (`Linking.openSettings()`). |

---

## 7. Checklist de Comandos de Verificación Continua

Al cierre de cada Sprint se ejecutarán los siguientes comandos desde `EcoBolsillo/`:

```bash
# 1. Diagnóstico de configuración y compatibilidad de SDK 58
npx expo-doctor

# 2. Verificación estricta de tipos TypeScript
npx tsc --noEmit

# 3. Verificación de estilo y reglas ESLint de Expo
npx expo lint

# 4. Arranque limpio en desarrollo
npx expo start -c
```
