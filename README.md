<div align="center">

# 🥗 HogarSmart (SalvaTuComida)

### Tu hogar, bajo control

Gestiona tu inventario de alimentos, reduce el desperdicio y organiza tus compras de forma inteligente.

<br>

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=android-studio&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![XML](https://img.shields.io/badge/XML-0060AC?style=for-the-badge&logo=xml&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge&logo=lightning&logoColor=white)
![Google Maps](https://img.shields.io/badge/Ubicación-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow?style=flat-square)
![Tipo](https://img.shields.io/badge/proyecto-acad%C3%A9mico-blue?style=flat-square)

</div>

---

## 📖 Tabla de contenidos

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Módulos principales](#-módulos-principales)
- [Tecnologías utilizadas](#️-tecnologías-utilizadas)
- [Servicios externos y API](#-servicios-externos-y-api)
- [Requisitos previos](#-requisitos-previos)
- [Instalación y configuración](#-instalación-y-configuración)
- [Ejecución del WebServer](#️-ejecución-del-webserver)
- [Conexión entre Android y WebServer](#-conexión-entre-android-y-webserver)
- [Seguridad](#-seguridad-de-las-claves-y-configuración)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Solución de problemas](#-solución-de-problemas)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 🎯 Sobre el proyecto

**HogarSmart (SalvaTuComida)** es un proyecto que facilita la gestión de los alimentos del hogar, reduce el desperdicio y ayuda a las familias a organizar mejor su consumo.

La aplicación Android permite controlar el inventario, los vencimientos, recibir recomendaciones de recetas con inteligencia artificial y organizar la lista de compras.

El repositorio incluye además la carpeta `API_WebService`, el componente WebServer, que ofrece una interfaz **Swagger** durante el desarrollo:

📘 **Swagger (desarrollo):** https://localhost:7293/swagger/index.html

> El funcionamiento de cada servicio depende de su implementación y configuración en el código fuente.

---

## ✨ Funcionalidades

| | Funcionalidad | Descripción |
|---|---|---|
| 🥛 | **Inventario de alimentos** | Registrar, consultar, actualizar y eliminar productos. |
| ⏰ | **Control de vencimientos** | Identificar alimentos próximos a vencer. |
| 🍳 | **Recetas con IA** | Sugerencias basadas en los ingredientes disponibles mediante Groq API. |
| 🛒 | **Lista de compras** | Organizar los productos que se necesitan comprar. |
| 📊 | **Estadísticas** | Información sobre los alimentos registrados. |
| 📍 | **Ubicación** | Uso de la ubicación cuando una función lo requiera. |
| 🔥 | **Firebase** | Integración con los productos de Firebase configurados. |
| 🌐 | **WebServer** | API para exponer servicios mediante endpoints. |
| 📘 | **Swagger** | Documentación interactiva para probar los endpoints en desarrollo. |

> ⚠️ La disponibilidad exacta de cada funcionalidad debe comprobarse en el código fuente y en la configuración.

---

## 🧩 Módulos principales

| Módulo | Descripción |
|---|---|
| 🏠 **Inicio** | Vista general de la información principal. |
| 📦 **Inventario** | Gestión y consulta de alimentos. |
| 🍳 **Recetas** | Recomendaciones según los ingredientes disponibles. |
| 🛒 **Compras** | Administración de la lista de compras. |
| 👤 **Perfil** | Información del usuario y configuración. |
| 📍 **Ubicación** | Acceso a la ubicación cuando se conceden los permisos. |
| 🌐 **WebServer** | Servicios web expuestos mediante endpoints. |
| 📘 **Swagger** | Documentación interactiva de la API. |

---

## 🛠️ Tecnologías utilizadas

| Categoría | Herramienta |
|---|---|
| 📱 Aplicación móvil | ![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white) |
| ☕ Lenguaje móvil | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) |
| 🧑‍💻 Entorno de desarrollo | ![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?logo=android-studio&logoColor=white) |
| 🏗️ Sistema de construcción | ![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white) |
| 🎨 Interfaz | ![XML](https://img.shields.io/badge/XML-0060AC?logo=xml&logoColor=white) y componentes Android |
| 🗄️ Base de datos local | ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) (si está habilitada) |
| 🤖 Inteligencia artificial | ![Groq](https://img.shields.io/badge/Groq_API-F55036?logo=lightning&logoColor=white) |
| ☁️ Servicios en la nube | ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black) |
| 📍 Ubicación | ![Location](https://img.shields.io/badge/Ubicación-4285F4?logo=googlemaps&logoColor=white) |
| 🖥️ Servidor web | ![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white) (carpeta `API_WebService`) |
| 📘 Documentación de API | ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black) |
| 🔧 Control de versiones | ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) |

> Verifica el framework y la versión exactos del servidor en los archivos de `API_WebService`.

---

## 🔌 Servicios externos y API

### 1. 🤖 Groq API — Inteligencia artificial

Groq ofrece acceso a modelos de lenguaje para generar respuestas y recomendaciones. En HogarSmart se usa para sugerir recetas a partir de los alimentos disponibles.

**Configuración inicial:**

1. Ingresar a [Groq Console](https://console.groq.com/keys).
2. Iniciar sesión o crear una cuenta.
3. Generar una clave de API.
4. Configurar la clave mediante el mecanismo que usa el proyecto (nunca dentro del repositorio).
5. Comprobar que el modelo seleccionado esté disponible.
6. Verificar las solicitudes y respuestas de la API.

**Usos previstos:**

- 🍲 Generar ideas de recetas.
- 🥕 Aprovechar los ingredientes disponibles.
- ⏳ Proponer formas de usar alimentos próximos a vencer.

### 2. 🔥 Firebase — Servicios en la nube

**Configuración inicial:**

1. Acceder a [Firebase Console](https://console.firebase.google.com/).
2. Crear un proyecto o seleccionar uno existente.
3. Registrar la app Android con el identificador de paquete correcto.
4. Descargar el archivo `google-services.json`.
5. Colocarlo en el directorio `app/`.
6. Revisar las dependencias de Gradle y el complemento de Google Services.
7. Habilitar los productos de Firebase necesarios.
8. Verificar las reglas de seguridad y los permisos de acceso.

> **Importante:** no todos los productos de Firebase son obligatorios; depende de los servicios integrados en el código.

### 3. 📍 Servicio de ubicación

**Configuración inicial:**

1. Identificar el proveedor utilizado por el proyecto.
2. Revisar las dependencias declaradas en Gradle.
3. Verificar los permisos en `AndroidManifest.xml`.
4. Solicitar los permisos durante la ejecución.
5. Gestionar los casos en que el usuario rechace los permisos.
6. Comprobar el comportamiento cuando el dispositivo no dispone de ubicación.

> 🔒 **Privacidad:** solicita la ubicación únicamente cuando una funcionalidad concreta la necesite.

### 4. 🌐 WebServer — API REST y Swagger

El directorio `API_WebService` contiene el componente WebServer. Durante el desarrollo, la documentación interactiva se abre en:

📘 [https://localhost:7293/swagger/index.html](https://localhost:7293/swagger/index.html)

**Funciones del componente:**

- Exponer los endpoints implementados.
- Recibir solicitudes HTTP/HTTPS según la configuración.
- Devolver respuestas de la API.
- Facilitar pruebas y documentación mediante Swagger.

---

## 💻 Requisitos previos

### 📱 Aplicación Android

- Android Studio.
- JDK compatible con la versión de Gradle del proyecto.
- Android SDK requerido por la aplicación.
- Emulador o dispositivo Android compatible.
- Conexión a internet para los servicios externos.
- Configuración de Firebase (si se usa en el código).
- Clave válida de Groq (si las recomendaciones con IA están habilitadas).
- Configuración del proveedor de ubicación, si corresponde.

### 🖥️ WebServer

- Los archivos del directorio `API_WebService`.
- El SDK correspondiente al framework del servidor (por ejemplo, **.NET SDK** si usa ASP.NET Core).
- Puertos necesarios disponibles.
- Certificados HTTPS de desarrollo, si corresponde.

---

## 🚀 Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/anthony078/SalvaTuComida.git
cd SalvaTuComida
```

### 2. Abrir el proyecto Android

1. Abrir Android Studio.
2. Seleccionar **Open**.
3. Elegir la carpeta del proyecto.
4. Esperar a que termine de cargar los archivos.

### 3. Configurar los servicios externos

- 🔥 Configurar Firebase si el código lo utiliza.
- 🤖 Configurar Groq API si están habilitadas las recomendaciones con IA.
- 📍 Revisar los permisos de ubicación.
- 🏗️ Verificar que las dependencias de Gradle se resuelvan correctamente.
- 🔐 Comprobar que no existan claves privadas expuestas en el proyecto.

### 4. Sincronizar Gradle

**File → Sync Project with Gradle Files**

Espera a que finalice y corrige cualquier error de dependencias.

### 5. Ejecutar la aplicación

1. Seleccionar un emulador o conectar un dispositivo Android.
2. Comprobar la configuración de ejecución.
3. Pulsar **Run** ▶️.
4. Revisar los mensajes de Android Studio si aparece algún error.

### 6. Comprobar las funciones

- ✅ Registrar y consultar alimentos.
- ✅ Revisar los avisos de vencimiento.
- ✅ Probar las recomendaciones con IA.
- ✅ Verificar las funciones que dependan de Firebase.
- ✅ Comprobar permisos y errores de ubicación.
- ✅ Probar la comunicación con el WebServer, si existe.

---

## 🖥️ Ejecución del WebServer

Identifica primero el framework y el archivo de proyecto dentro de `API_WebService`.

### Si utiliza ASP.NET Core

Abre una terminal en la carpeta que contiene el archivo `.csproj` y ejecuta:

```bash
dotnet restore
dotnet run
```

Si el puerto configurado es `7293`, abre:

```text
https://localhost:7293/swagger/index.html
```

Si el puerto cambia, usa la dirección que aparece en la consola o en el perfil de ejecución.

**Para verificar que funciona:**

1. Iniciar el WebServer.
2. Revisar que no haya errores al arrancar.
3. Abrir la dirección de Swagger.
4. Comprobar que se muestren los endpoints.
5. Probar los endpoints que correspondan.
6. Revisar respuestas y códigos de estado HTTP.

> 💡 La URL es de desarrollo: no implica que el WebServer esté publicado en internet ni accesible desde otros dispositivos.

---

## 📱 Conexión entre Android y WebServer

`localhost` representa el propio dispositivo o equipo desde el que se hace la solicitud, por lo que la dirección que funciona en el navegador del ordenador no necesariamente funciona dentro de la app Android.

| Entorno | Dirección a considerar |
|---|---|
| 💻 Navegador del ordenador donde corre el servidor | `https://localhost:7293` |
| 📱 Emulador Android estándar | `https://10.0.2.2:7293` |
| 📲 Dispositivo físico en la misma red | IP local del ordenador + puerto configurado |

El servidor debe escuchar en la interfaz de red correspondiente y el firewall debe permitir la conexión.

### 🔒 Consideraciones para HTTPS

Durante el desarrollo, el certificado HTTPS puede no ser reconocido como confiable por Android, y la conexión fallaría aunque la dirección y el puerto sean correctos.

- Verificar que el certificado sea válido para el nombre o la IP utilizada.
- Configurar correctamente los certificados de desarrollo.
- Revisar la conectividad y los permisos de red.
- ❌ No desactivar la validación de certificados en producción.

---

## 🔐 Seguridad de las claves y configuración

- 🚫 No publicar claves privadas de Groq ni otros secretos en el repositorio.
- 🚫 No subir archivos `.env` con credenciales.
- ✅ Usar configuración local o variables de entorno.
- ✅ Añadir los archivos sensibles al `.gitignore`.
- ✅ Restringir las claves de Google Cloud a las API necesarias.
- ✅ Revisar las reglas de seguridad de Firebase.
- 🚫 No incluir secretos de servidor dentro del APK (pueden extraerse).
- ✅ Usar un backend para gestionar las claves que no deban quedar en el cliente.
- ℹ️ `google-services.json` no es una clave privada de servidor, pero la configuración de Firebase debe proteger los datos.
- 🚫 No publicar certificados privados ni contraseñas del WebServer.
- 🚫 No usar credenciales de desarrollo en producción.

---

## 📁 Estructura del proyecto

> La estructura es orientativa; verifica los nombres exactos en el repositorio.

```text
SalvaTuComida/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       ├── res/
│   │       └── AndroidManifest.xml
│   ├── build.gradle
│   └── google-services.json
├── API_WebService/
│   └── Archivos del servidor web
├── build.gradle
├── settings.gradle
└── README.md
```

| Elemento | Descripción |
|---|---|
| 📱 `app/` | Aplicación Android. |
| ☕ `app/src/main/java/` | Código fuente Java. |
| 🎨 `app/src/main/res/` | Layouts, imágenes y textos. |
| 📜 `AndroidManifest.xml` | Componentes y permisos de Android. |
| 🌐 `API_WebService/` | Componente WebServer. |
| 🏗️ `build.gradle` / `settings.gradle` | Configuración de construcción. |
| 🔥 `google-services.json` | Configuración de Firebase. |

---

## 🧰 Solución de problemas

<details>
<summary>📘 No abre Swagger</summary>

- Verificar que el WebServer esté en ejecución.
- Comprobar el puerto configurado.
- Revisar la URL que aparece en la consola al iniciar.
- Confirmar que Swagger esté habilitado en ese entorno.
- Revisar errores de inicio y la configuración HTTPS.

</details>

<details>
<summary>📱 Android no se conecta al WebServer</summary>

- No usar `localhost` desde el emulador; usar `10.0.2.2`.
- Comprobar la dirección IP y el puerto.
- Verificar que el servidor acepte conexiones desde la interfaz de red necesaria.
- Revisar el firewall.
- Comprobar el certificado HTTPS y la confianza del cliente.
- Verificar la URL base configurada en la app.

</details>

<details>
<summary>🤖 Fallan las recomendaciones con IA</summary>

- Comprobar que la clave de Groq esté bien configurada.
- Verificar la conexión a internet.
- Revisar el modelo seleccionado y los límites del servicio.
- Consultar los mensajes de error de la solicitud.

</details>

<details>
<summary>🔥 Firebase no funciona</summary>

- Verificar el identificador de paquete de Android.
- Comprobar la ubicación de `google-services.json`.
- Revisar las dependencias y la sincronización de Gradle.
- Confirmar que los productos utilizados estén habilitados.

</details>

<details>
<summary>📍 La ubicación no está disponible</summary>

- Comprobar los permisos de la aplicación.
- Verificar que la ubicación esté habilitada en el dispositivo.
- Revisar el comportamiento cuando el usuario rechaza los permisos.
- Comprobar la configuración del proveedor utilizado.

</details>

---

## 👨‍💻 Autor

Proyecto académico: **HogarSmart (SalvaTuComida)**.

🔗 Repositorio oficial: [github.com/anthony078/SalvaTuComida](https://github.com/anthony078/SalvaTuComida)

## 📄 Licencia

Proyecto de carácter educativo. Los permisos de uso, modificación y distribución deben ajustarse a la licencia definida en el repositorio.

Si el proyecto aún no tiene una licencia, se recomienda definirla antes de autorizar formalmente su reutilización o distribución.

---

<div align="center">

**HogarSmart (SalvaTuComida)** — Organiza mejor tus alimentos, reduce el desperdicio y aprovecha los recursos del hogar. 🌱

</div>

