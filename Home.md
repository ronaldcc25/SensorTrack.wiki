# Informe Técnico: SensorTrack
**Aplicación móvil con Flutter, Sensores Físicos y Supabase**  
**Asignatura:** Desarrollo de Plataformas Móviles  
**Dispositivo de pruebas:** Xiaomi Redmi Note 11s (`2201117SG`)  

---

## 1. Descripción General del Proyecto

**SensorTrack** es una aplicación móvil desarrollada en **Flutter y Dart** que captura datos en tiempo real de los sensores físicos del dispositivo (**acelerómetro**, **giroscopio** y **GPS**), los procesa en pantalla y los almacena en la nube mediante **Supabase (PostgreSQL)**. Posteriormente, la aplicación consume esos mismos registros desde Supabase para mostrar un **historial interactivo** y un módulo de **estadísticas con gráfico de evolución**.

### Dependencias instaladas (`pubspec.yaml`)
- `supabase_flutter`: Conexión con el proyecto Supabase, verificación de estado, inserción (`INSERT`) y consulta (`SELECT`) en la tabla `sensor_readings`.
- `sensors_plus`: Lectura en tiempo real de los streams del acelerómetro (`accelerometerEventStream`) y giroscopio (`gyroscopeEventStream`).
- `geolocator`: Gestión de permisos de ubicación y captura de coordenadas GPS (latitud, longitud y precisión).
- `fl_chart`: Renderizado del gráfico lineal de evolución de los ejes X, Y, Z del acelerómetro.

---

## 2. Arquitectura y Estructura del Proyecto

Se aplicó una arquitectura modular y directa basada en `StatefulWidget` / `StatelessWidget`, manejo de estado con `setState`, navegación mediante `IndexedStack` + `BottomNavigationBar` y una capa de servicio (`supabase_service.dart`) que centraliza las operaciones con la base de datos.

```mermaid
flowchart TD
    A["main.dart (Supabase.initialize)"] --> B["splash.dart (Splash SensorTrack)"]
    B --> C["pages/mainpage.dart (IndexedStack + BottomNavigationBar)"]
    C --> D["home_page.dart (Inicio y Estado)"]
    C --> E["sensores_page.dart (Acelerometro y Giroscopio)"]
    C --> F["ubicacion_page.dart (GPS y Mapa)"]
    C --> G["historial_page.dart (Historial y Detalle)"]
    C --> H["estadisticas_page.dart (Metricas y fl_chart)"]
    D & E & F & G & H --> I["services/supabase_service.dart"]
    I --> J["Supabase PostgreSQL (tabla sensor_readings)"]
```

### Archivos principales del proyecto
| Archivo | Responsabilidad |
| :--- | :--- |
| [main.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/main.dart) | Inicializa Flutter y Supabase (`url` y `publishableKey`) y lanza `Splash`. |
| [splash.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/splash.dart) | Pantalla de bienvenida **SensorTrack** (2.2s) que redirige a `MainPage`. |
| [mainpage.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/mainpage.dart) | Contenedor principal con `AppBar`, `IndexedStack` y menú inferior de 5 pestañas. |
| [supabase_service.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/services/supabase_service.dart) | Funciones de conexión, inserción, consulta y formateo para `sensor_readings`. |
| [home_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/home_page.dart) | Estado de conexión a Supabase, detección de sensores disponibles y accesos rápidos. |
| [sensores_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/sensores_page.dart) | Lectura en vivo del acelerómetro y giroscopio + inicio/pausa + guardado en Supabase. |
| [ubicacion_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/ubicacion_page.dart) | Solicitud de permisos GPS, captura de coordenadas, vista previa de mapa y guardado. |
| [historial_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/historial_page.dart) | Consulta con `FutureBuilder`, listado de mediciones y `AlertDialog` de detalle. |
| [estadisticas_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/estadisticas_page.dart) | Total de registros, conteo por sensor, máx/mín del acelerómetro, última ubicación y gráfico `fl_chart`. |
| [sensor_readings.sql](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/sensor_readings.sql) | Script SQL de creación de la tabla, políticas RLS y permisos `GRANT`. |

---

## 3. Permisos Configurados en el Código

Los permisos se implementaron en **dos niveles**: declaración a nivel de sistema operativo Android y validación/solicitud en tiempo de ejecución desde Dart.

### 3.1 Permisos declarados en Android (`AndroidManifest.xml`)
En [AndroidManifest.xml](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/android/app/src/main/AndroidManifest.xml#L1-L6) se añadieron tres permisos dentro de `<manifest>`:
- **`android.permission.INTERNET`**: necesario para comunicarse con la API REST de Supabase y descargar el mosaico del mapa de OpenStreetMap.
- **`android.permission.ACCESS_FINE_LOCATION`**: permite acceder a la ubicación precisa mediante GPS del dispositivo.
- **`android.permission.ACCESS_COARSE_LOCATION`**: permite obtener ubicación aproximada por red/Wi-Fi cuando la señal GPS es débil.

<img width="1200" height="426" alt="01_permisos_android" src="https://github.com/user-attachments/assets/752a34c6-0772-4cda-9061-b82edaa1c18b" />

### 3.2 Solicitud y validación de permisos en tiempo de ejecución (GPS)
En [ubicacion_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/ubicacion_page.dart#L28-L88), antes de leer la ubicación con `Geolocator.getCurrentPosition(...)`, la app verifica:
1. Si el servicio GPS del teléfono está encendido (`Geolocator.isLocationServiceEnabled()`).
2. El estado actual del permiso (`Geolocator.checkPermission()`).
3. Si está denegado, muestra el diálogo nativo de Android al usuario (`Geolocator.requestPermission()`).
4. Si fue denegado permanentemente (`LocationPermission.deniedForever`), muestra un mensaje claro indicando habilitarlo desde Ajustes.

> [!NOTE]
> El acelerómetro y el giroscopio en Android son sensores estándar de movimiento y no requieren permisos peligrosos adicionales en `AndroidManifest.xml`, por lo que `sensors_plus` puede leerlos directamente.

<img width="884" height="1286" alt="06_permisos_y_gps" src="https://github.com/user-attachments/assets/21f7108b-059d-45a4-86db-196df8db7945" />

---

## 4. Conexión con Supabase y Configuración de Base de Datos

### 4.1 Inicialización en `main.dart`
En [main.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/main.dart#L1-L28), antes de ejecutar `runApp(const MyApp())`, se asegura la inicialización de los bindings de Flutter (`WidgetsFlutterBinding.ensureInitialized()`) y se conecta con el proyecto en la nube mediante `Supabase.initialize(...)` usando la **URL del proyecto** y la **`publishableKey`**.

<img width="760" height="626" alt="02_conexion_supabase" src="https://github.com/user-attachments/assets/29c99162-3f02-464a-ac22-fa5fe535f3ea" />

### 4.2 Estructura de tabla, RLS y permisos `GRANT` en Supabase
En PostgreSQL (Supabase) se creó la tabla `sensor_readings` definida en [sensor_readings.sql](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/sensor_readings.sql#L1-L36), con Row Level Security (RLS) activado, políticas permisivas de `SELECT` e `INSERT` para el rol `anon`, y los permisos `GRANT USAGE` / `GRANT SELECT, INSERT` requeridos por PostgreSQL para permitir el acceso desde la app móvil.

<img width="760" height="766" alt="03_sql_supabase" src="https://github.com/user-attachments/assets/9bbdf9ff-aff9-4004-b784-55cb310db7e0" />

### 4.3 Capa de servicio (`supabase_service.dart`)
En [supabase_service.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/services/supabase_service.dart#L1-L56) se centralizan todas las llamadas a `Supabase.instance.client`:
- `verificarConexionSupabase()`: realiza un `select('id').limit(1)` para confirmar conectividad y permisos RLS desde la pantalla de Inicio.
- `guardarAcelerometro(x, y, z)`: inserta un registro con `sensor_type: 'accelerometer'`.
- `guardarGiroscopio(x, y, z)`: inserta un registro con `sensor_type: 'gyroscope'`.
- `guardarUbicacion(latitude, longitude, accuracy)`: inserta un registro con `sensor_type: 'gps'`.
- `getMediciones()`: consulta todos los registros ordenados por `recorded_at` descendente.

<img width="866" height="1186" alt="04_supabase_service" src="https://github.com/user-attachments/assets/3a48ad7b-6a5e-4491-905b-0ee28826b491" />

---

## 5. Recolección de Datos de los Sensores

### 5.1 Acelerómetro y Giroscopio (`sensores_page.dart`)
En [sensores_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/sensores_page.dart#L31-L115):
- Se crean suscripciones (`StreamSubscription`) a `accelerometerEventStream()` y `gyroscopeEventStream()` de `sensors_plus`.
- Cada evento actualiza en tiempo real los ejes `X`, `Y` y `Z` con `setState()`.
- Incluye control **Iniciar / Detener monitoreo** para evitar consumo innecesario y **cancelación de suscripciones en `dispose()`**.
- Incluye manejo de errores (`onError`) si algún sensor no estuviera disponible en el dispositivo.
- Al pulsar **"Guardar medición"**, se invoca `guardarAcelerometro(...)` o `guardarGiroscopio(...)` dentro de un `try/catch`, mostrando confirmación o error mediante `SnackBar`.

<img width="830" height="1766" alt="05_recoleccion_sensores" src="https://github.com/user-attachments/assets/872c77f6-2e97-41d6-965f-fc35aa45d5a3" />

### 5.2 Ubicación GPS (`ubicacion_page.dart`)
En [ubicacion_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/ubicacion_page.dart#L28-L120):
- La captura solo ocurre cuando el usuario presiona **"Obtener ubicación GPS"** (cumpliendo la política de privacidad del taller).
- Obtiene latitud, longitud, precisión en metros y fecha/hora exacta.
- Renderiza una vista previa de mapa mediante tiles de OpenStreetMap (`Image.network` + marcador `Icons.location_on`).
- El botón **"Guardar ubicación en Supabase"** almacena las coordenadas y la precisión en `sensor_readings`.

---

## 6. Consumo desde Supabase y Presentación en la Aplicación

### 6.1 Pantalla de Historial (`historial_page.dart`)
En [historial_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/historial_page.dart#L85-L156):
- Utiliza un **`FutureBuilder<List<Map<String, dynamic>>>`** conectado a `getMediciones()`.
- Maneja los tres estados de red: carga (`CircularProgressIndicator`), error (mensaje + botón **Reintentar**) y lista vacía/cargada.
- Renderiza cada medición en un `Card` + `ListTile` dentro de un `ListView.builder`, mostrando ícono según sensor, valores formateados (`X, Y, Z` o `Lat, Lon, precisión`) y fecha/hora local.
- Al tocar cualquier registro (`onTap`), abre un **`AlertDialog`** con el detalle completo del registro (incluyendo UUID, tipo, valores exactos y marca de tiempo).

<img width="794" height="1506" alt="07_consumo_historial" src="https://github.com/user-attachments/assets/34ebf231-f42d-4bc3-af3c-00ac458048e8" />

### 6.2 Pantalla de Estadísticas y Gráfico (`estadisticas_page.dart`)
En [estadisticas_page.dart](file:///c:/Users/Vivobook/Desktop/YO/FlutterProyect/taller_sensortrack/lib/pages/estadisticas_page.dart#L50-L115):
- También consume los registros de Supabase mediante `FutureBuilder` llamando a `getMediciones()`.
- Procesa la lista en memoria para calcular y presentar:
  1. **Cantidad total de registros** almacenados.
  2. **Número de mediciones por sensor** (Acelerómetro, Giroscopio, GPS).
  3. **Valores máximo y mínimo** registrados en el acelerómetro.
  4. **Última ubicación GPS registrada** (latitud, longitud, precisión y fecha).
  5. **Gráfico de evolución (`LineChart` de `fl_chart`)**: ordena cronológicamente las mediciones del acelerómetro y genera 3 series (`FlSpot`) en rojo (X), verde (Y) y azul (Z).

<img width="884" height="1386" alt="08_estadisticas_chart" src="https://github.com/user-attachments/assets/4f56be09-6a86-425e-ac7c-ece73858e3bc" />

---

## 7. Despliegue y Validación en Dispositivo Físico

1. **Entorno Android**: Se instaló Android Studio con Android SDK (Platform 35/36), Platform-Tools (`adb`), Command-line Tools, NDK `28.2.13676358` y CMake `3.22.1`.
2. **Validación estática**: Se ejecutó `flutter analyze`, obteniendo **0 errores y 0 advertencias** (`No issues found!`).
3. **Ejecución en Redmi Note 11s (`QCYHWWRC6TPJV4EE` / `2201117SG`)**: Con Depuración USB e Instalar vía USB activados, se compiló e instaló `app-debug.apk` mediante `flutter run -d QCYHWWRC6TPJV4EE`, verificando:
   - Inicialización de Supabase (`Supabase init completed`).
   - Lectura en tiempo real de acelerómetro y giroscopio al mover/rotar el equipo.
   - Solicitud de permiso GPS, captura de coordenadas y guardado en `sensor_readings`.
   - Consulta inmediata desde **Historial** y visualización en **Estadísticas**.
