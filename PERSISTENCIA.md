# PERSISTENCIA — ExpenseTracker (React Native / Expo, Sprint 3)

## Arquitectura por capas: qué se guarda en local vs. Firestore y por qué

La aplicación implementa una arquitectura de persistencia en dos capas para separar preferencias locales de los datos de dominio compartidos:

| Capa | Dato | Dónde se guarda | Clave / colección | Por qué |
| :--- | :--- | :--- | :--- | :--- |
| **Capa 1 (Local)** | Ajustes (`Notificaciones`, `Modo oscuro`) | `AsyncStorage` (US #3) | `@expensetracker/settings` | Son preferencias propias de cada dispositivo: activar el modo oscuro en el teléfono no debe forzar el tema en la PWA de escritorio. |
| **Capa 2 (Remota)** | Gastos (`id`, `title`, `amount`, `category`, `notes`, `createdAt`) | Cloud Firestore (US #5) | Colección `expenses` | Son datos de negocio que deben sobrevivir al cierre o cambio de dispositivo y sincronizarse en tiempo real entre React Native y la PWA. |

En la **US #3** se persistieron tanto los gastos (`@expensetracker/expenses`) como los ajustes en `AsyncStorage`. En la **US #5**, la fuente de verdad de los gastos pasó a **Cloud Firestore** sin modificar las pantallas (todo pasa por `useExpenses()`), mientras que los ajustes permanecieron en `AsyncStorage` (Capa 1).

---

## Hidratación con `isLoaded`, `ActivityIndicator` y experimento sin `isLoaded`

`AsyncStorage` es **asíncrono** (devuelve una `Promise`): al iniciar la aplicación los datos todavía no están en memoria en el primer render.

1. `SettingsContext` arranca con `isSettingsLoaded = false` (y en US #3 `ExpensesContext` arrancaba con `isLoaded = false`; hoy `isLoaded` espera al primer snapshot de Firestore o al timeout de 4 s).
2. Un `useEffect` de montaje lee el almacenamiento con `await` + `try/catch` y recién al terminar marca la bandera en `true`.
3. `App.js` muestra un `ActivityIndicator` centrado mientras `!isSettingsLoaded || !isLoaded`.
4. El segundo `useEffect` que persiste cambios en `AsyncStorage` está protegido con `if (!isSettingsLoaded) return;`.

### Experimento: ¿qué pasa si falta `isLoaded`?

Al probar la app desactivando la guarda `if (!isLoaded) return;` y el bloqueo con `ActivityIndicator` en `App.js`:

- **Sin el gate en `App.js`:** al abrir la app aparece un destello inicial con los valores por defecto (tema claro y lista vacía) antes de que resuelva la lectura asíncrona de `AsyncStorage`.
- **Sin `if (!isLoaded) return;`:** el efecto de persistencia corre en el primer render con el estado inicial vacío (`[]` / ajustes por defecto) **antes** de que termine `AsyncStorage.getItem()`. Eso sobrescribe el almacenamiento en disco con valores vacíos: si la lectura ya disparada no alcanza a completarse o la app se cierra en esa ventana, **se pierden los datos guardados**.

![Ajustes y modo oscuro persistidos en AsyncStorage](docs/persistencia/modo-oscuro.jpeg)

---

## Conexión a Cloud Firestore y sincronización en tiempo real

- **Inicialización (`src/services/firebase.js`):** conecta con el proyecto único de Firebase (`expense-tracker-web`) mediante `getFirestore(app)`, que en React Native utiliza **caché en memoria**. Las credenciales se leen desde variables `EXPO_PUBLIC_FIREBASE_*` en `.env` (ignorado en `.gitignore`, con plantilla `.env.example`; tras modificar `.env` se reinicia limpiando caché con `npx expo start -c`).
- **Tiempo real (`src/context/ExpensesContext.js`):**
  - **Lectura:** `onSnapshot()` sobre la colección `expenses` ordenada con `orderBy('createdAt', 'desc')`, leyendo los documentos con `doc.data({ serverTimestamps: 'estimate' })` para evitar valores `null` en `createdAt` mientras una escritura local espera confirmación del servidor. Marca `isLoaded = true` con el primer snapshot (o tras un timeout de 4 s si no hay red).
  - **Alta y baja con Optimistic UI:** `addExpense` usa `addDoc()` con `serverTimestamp()` y `removeExpense` usa `deleteDoc()`, **sin esperar `await`** para cerrar el modal. Sin conexión, la promesa de `addDoc` no resuelve hasta reconectar; al no bloquear la UI, Firestore actualiza la lista local de inmediato y sincroniza al volver la red.
  - **Encapsulamiento:** ninguna pantalla importa Firebase ni `AsyncStorage`; todas siguen consumiendo únicamente `useExpenses()` y `useSettings()` igual que en la US #2.

---

## Pruebas sin conexión (Expo Go + Modo avión)

| # | Prueba (Consigna oficial) | Resultado observado en React Native | Captura |
| :-: | :--- | :--- | :--- |
| **1** | Sin conexión, crear un gasto. ¿Aparece en el listado? | Con **Modo avión** activado se creó **`Gasto nuevo` ($10.000 — Alimentos)**. El modal se cerró al instante y el gasto apareció inmediatamente en el listado gracias a Optimistic UI. | [`prueba-1.jpeg`](docs/persistencia/prueba-1.jpeg) |
| **2** | Volver a conectar. ¿Aparece en Firestore Console y en la otra app? | Al desactivar Modo avión sin cerrar la app, **`Gasto nuevo`** se sincronizó automáticamente en la colección `expenses` de Firestore Console y apareció sin recargar en la PWA. | [`prueba-2.png`](docs/persistencia/prueba-2.png) |
| **3** | Sin conexión, crear un gasto, **cerrar la app** y volver a abrirla con conexión. ¿Se conservó? | En Modo avión se creó **`Cafe` ($4.000 — Alimentos, Notas: `Prueba 3`)** (22:22). Se cerró Expo Go desde el selector de apps y se volvió a abrir ya con red (22:24): **no se conservó** (desapareció al cerrarse el proceso porque la caché de Firestore en RN vive solo en memoria). | [`prueba-3-a.jpeg`](docs/persistencia/prueba-3-a.jpeg)<br>[`prueba-3-b.jpeg`](docs/persistencia/prueba-3-b.jpeg) |
| **4** | Sin conexión, abrir la app desde cero. ¿Se ven los gastos? | Al abrir Expo Go desde cero en Modo avión **no se ven los gastos**: Expo Go muestra *"Something went wrong"* porque requiere conexión con Metro para descargar el bundle de desarrollo y la caché de Firestore en RN no persiste en disco. | [`prueba-4.jpeg`](docs/persistencia/prueba-4.jpeg) |

### Capturas de las pruebas en React Native

**Prueba 1 — Alta en Modo avión (`Gasto nuevo` visible al instante en el listado):**

![Prueba 1 RN offline](docs/persistencia/prueba-1.jpeg)

**Prueba 2 — Reconexión y sincronización en Firestore Console:**

![Prueba 2 Firestore sincronizado](docs/persistencia/prueba-2.png)

**Prueba 3 — Alta offline (`Cafe`), cierre completo de Expo Go y reapertura con red (no se conserva):**

![Prueba 3a gasto creado offline antes de cerrar](docs/persistencia/prueba-3-a.jpeg)

![Prueba 3b reapertura con red sin el gasto pendiente](docs/persistencia/prueba-3-b.jpeg)

**Prueba 4 — Apertura desde cero en Modo avión:**

![Prueba 4 apertura desde cero offline en Expo Go](docs/persistencia/prueba-4.jpeg)

---

## Por qué la Prueba 3 da distinto en React Native y en la PWA

Un gasto creado sin conexión queda en la cola interna de Firestore como **escritura pendiente** hasta que el servidor confirma.
- En la **PWA**, `initializeFirestore(app, { localCache: persistentLocalCache({}) })` guarda la caché y las escrituras pendientes en **IndexedDB**, un almacenamiento persistente del navegador que sobrevive al cierre o recarga de la pestaña/app; al volver a abrir con red, Firestore retoma la cola y sube el gasto.
- En **React Native** con el SDK web de Firebase no existe IndexedDB nativo, por lo que `getFirestore(app)` usa **caché en memoria**. Mientras el proceso sigue abierto, las lecturas y escrituras offline funcionan y sincronizan al reconectar (Prueba 2); pero si la app se cierra desde el selector antes de recuperar conexión, el proceso se destruye y las escrituras pendientes se pierden (Prueba 3).

---

## Sincronización en tiempo real (React Native ↔ PWA)

Se probó la sincronización bidireccional en vivo con Expo Go y la PWA abiertas simultáneamente sobre la misma colección `expenses` de Firestore: al registrar o eliminar un gasto en una aplicación, el cambio aparece al instante en la otra mediante `onSnapshot()`.

- [Ver video de sincronización en tiempo real (`sincro.mp4`)](docs/persistencia/sincro.mp4)

---

## Comparativa React Native vs PWA

| Aspecto | React Native (Expo Go) | PWA (React + Vite) |
| :--- | :--- | :--- |
| **Almacenamiento local (Capa 1)** | `AsyncStorage` (asíncrono, requiere bandera `isLoaded`) | `localStorage` (síncrono, lectura inicial en `useState`) |
| **Hidratación al iniciar** | Asíncrona: `ActivityIndicator` hasta hidratar | Síncrona para ajustes; `isLoaded` en pantallas para snapshot remoto / deep links |
| **Inicialización de Firestore** | `getFirestore(app)` — caché solo en memoria | `initializeFirestore(app, { localCache: persistentLocalCache({}) })` — IndexedDB |
| **Prueba 3 (crear offline + cerrar app + reabrir)** | **Se pierde** el gasto pendiente | **Se conserva** en IndexedDB y sincroniza al reconectar |
| **Prueba 4 (abrir desde cero sin conexión)** | Expo Go requiere red/Metro y no tiene caché en disco | Abre completa gracias al Service Worker y muestra los gastos desde IndexedDB |
| **Modo oscuro** | Paleta `LIGHT_THEME` / `DARK_THEME` vía `useSettings()` | Variables CSS con `[data-theme="dark"]` en `:root` |

---

## Variables de entorno

Copiar `.env.example` a `.env` y completar las 6 claves `EXPO_PUBLIC_FIREBASE_*` del proyecto compartido en Firebase Console. El archivo `.env` está incluido en `.gitignore`.
