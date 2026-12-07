# 🥗 HogarSmart (SalvaTuComida)

> **Tu hogar, bajo control** — Gestiona tu inventario de alimentos, reduce el desperdicio y organiza tus compras de forma inteligente.

---

## 📖 Tabla de contenidos

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Módulos principales](#-módulos-principales)
- [Tecnologías utilizadas](#️-tecnologías-utilizadas)
- [Servicios externos y API](#-servicios-externos-y-api)
  - [Groq API](#1--groq-api--inteligencia-artificial)
  - [Firebase](#2--firebase--servicios-en-la-nube)
  - [Servicio de ubicación](#3--servicio-de-ubicación)
  - [WebServer y Swagger](#4--webserver--api-rest-y-swagger)
- [Requisitos previos](#-requisitos-previos)
- [Instalación y configuración](#-instalación-y-configuración)
- [Ejecución del WebServer](#-ejecución-del-webserver)
- [Conexión entre Android y WebServer](#-conexión-entre-android-y-webserver)
- [Seguridad](#-seguridad-de-las-claves-y-configuración)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Solución de problemas](#-solución-de-problemas)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 🎯 Sobre el proyecto

**HogarSmart (SalvaTuComida)** es un proyecto orientado a facilitar la gestión de los alimentos del hogar, reducir el desperdicio y ayudar a las familias a organizar mejor su consumo.

La aplicación Android permite gestionar información relacionada con los alimentos y contempla funciones como el control de vencimientos, las recomendaciones con inteligencia artificial y la organización de las compras.

Además, el proyecto cuenta con una carpeta denominada `API_WebService`, destinada al componente WebServer. Este componente dispone de una interfaz Swagger accesible durante el desarrollo mediante:

**URL de Swagger:**  
https://localhost:7293/swagger/index.html

El funcionamiento de cada servicio depende de su implementación y configuración en el código fuente.

## ✨ Funcionalidades

- 🥛 **Inventario de alimentos:** registrar, consultar, actualizar y eliminar productos, según las operaciones implementadas.
- ⏰ **Control de vencimientos:** identificar alimentos próximos a vencer.
- 🍳 **Recomendaciones con inteligencia artificial:** utilizar Groq API para generar sugerencias relacionadas con los ingredientes disponibles, si la integración está habilitada.
- 🛒 **Lista de compras:** organizar los productos que se necesitan comprar.
- 📊 **Estadísticas:** consultar información sobre los alimentos, de acuerdo con las funciones desarrolladas.
- 📍 **Ubicación:** utilizar los servicios de ubicación cuando una funcionalidad lo requiera.
- 🔥 **Integración con Firebase:** utilizar los productos de Firebase configurados en el proyecto.
- 🌐 **WebServer:** disponer de un componente de servidor web para exponer servicios mediante una API, según los endpoints implementados.
- 📘 **Swagger:** visualizar y probar los endpoints disponibles del WebServer durante el desarrollo.

> La disponibilidad exacta de cada funcionalidad debe comprobarse en el código fuente y en la configuración de los servicios.

---

## 🧩 Módulos principales

| Módulo | Descripción |
|---|---|
| 🏠 Inicio | Vista general de la información principal de la aplicación, si está implementada. |
| 📦 Inventario | Gestión y consulta de alimentos. |
| 🍳 Recetas | Recomendaciones relacionadas con los ingredientes disponibles. |
| 🛒 Compras | Administración de la lista de compras. |
| 👤 Perfil | Información del usuario y opciones de configuración, si están implementadas. |
| 📍 Ubicación | Acceso a la ubicación cuando una función lo necesita y se conceden los permisos. |
| 🌐 WebServer | Servicios web expuestos mediante endpoints de la API. |
| 📘 Swagger | Documentación interactiva para explorar y probar los endpoints disponibles. |

---

## 🛠️ Tecnologías utilizadas

| Categoría | Tecnología |
|---|---|
| Aplicación móvil | Android |
| Lenguaje móvil | Java |
| Entorno de desarrollo | Android Studio |
| Sistema de construcción | Gradle |
| Interfaz | XML y componentes Android, según la implementación |
| Base de datos local | SQLite, si está habilitada en el proyecto |
| Inteligencia artificial | Groq API |
| Servicios en la nube | Firebase, según los productos configurados |
| Ubicación | Proveedor de ubicación utilizado por la aplicación |
| Servidor web | Componente ubicado en `API_WebService` |
| Documentación de API | Swagger UI |
| Entorno de ejecución del servidor | Verificar el framework y la versión en los archivos de `API_WebService` |

---

## 🔌 Servicios externos y API

### 1. 🤖 Groq API — Inteligencia artificial

Groq ofrece acceso a modelos de lenguaje que pueden utilizarse para generar respuestas y recomendaciones.

En HogarSmart, esta integración está orientada a las recomendaciones relacionadas con los alimentos y las posibles recetas.

**Configuración inicial:**

1. Ingresar a [Groq Console](https://console.groq.com/keys).
2. Iniciar sesión o crear una cuenta.
3. Generar una clave de API.
4. Configurar la clave mediante el mecanismo utilizado por el proyecto.
5. Comprobar que el modelo seleccionado esté disponible.
6. Verificar las solicitudes y respuestas de la API.

**Usos previstos:**

- Generar ideas de recetas.
- Aprovechar ingredientes disponibles.
- Proponer formas de utilizar alimentos próximos a vencer.

La disponibilidad de estas funciones depende de la integración implementada, del modelo utilizado y de los límites del servicio.

### 2. 🔥 Firebase — Servicios en la nube

Firebase permite integrar servicios en la nube con aplicaciones Android.

La configuración debe corresponder a los productos de Firebase que realmente utiliza el proyecto.

**Configuración inicial:**

1. Acceder a [Firebase Console](https://console.firebase.google.com/).
2. Crear un proyecto o seleccionar uno existente.
3. Registrar la aplicación Android con el identificador de paquete correcto.
4. Descargar el archivo `google-services.json`.
5. Colocar el archivo en el directorio `app/`, si se utiliza la integración habitual de Firebase para Android.
6. Revisar las dependencias de Gradle y el complemento de Google Services.
7. Habilitar los productos de Firebase necesarios.
8. Verificar las reglas de seguridad y los permisos de acceso.

**Importante:** no todos los productos de Firebase son obligatorios. La configuración depende de los servicios que estén integrados en el código fuente.

### 3. 📍 Servicio de ubicación

La aplicación puede utilizar un proveedor de ubicación para obtener la posición del dispositivo cuando sea necesario.

**Configuración inicial:**

1. Identificar el proveedor utilizado por el proyecto.
2. Revisar las dependencias declaradas en Gradle.
3. Verificar los permisos en `AndroidManifest.xml`.
4. Solicitar los permisos correspondientes durante la ejecución.
5. Gestionar los casos en los que el usuario rechace los permisos.
6. Comprobar el comportamiento cuando el dispositivo no dispone de ubicación.

Si el proveedor requiere una clave de API, esta debe configurarse de acuerdo con su documentación.

**Privacidad:** la ubicación debe solicitarse únicamente cuando sea necesaria para una funcionalidad concreta y con los permisos correspondientes.

### 4. 🌐 WebServer — API REST y Swagger

El proyecto incluye el directorio `API_WebService`, asociado al componente WebServer.

Durante el desarrollo, la documentación interactiva de la API se puede abrir mediante la siguiente dirección:

**Swagger UI:**  
[https://localhost:7293/swagger/index.html](https://localhost:7293/swagger/index.html)

Swagger permite visualizar los endpoints documentados, consultar sus parámetros y probar las operaciones disponibles, de acuerdo con la configuración del servidor.

**Funciones del componente:**

- Exponer los endpoints implementados en el servidor.
- Recibir solicitudes HTTP o HTTPS, según la configuración.
- Devolver respuestas de la API.
- Facilitar las pruebas y la documentación mediante Swagger.

> Los endpoints concretos, los métodos HTTP y los datos que recibe o devuelve cada operación deben consultarse en el código de `API_WebService` y en Swagger.

---

## 💻 Requisitos previos

Antes de ejecutar el proyecto, se recomienda disponer de lo siguiente:

### Aplicación Android

- Android Studio.
- JDK compatible con la versión de Gradle del proyecto.
- Android SDK requerido por la aplicación.
- Un emulador o dispositivo Android compatible.
- Conexión a internet para las funciones que dependan de servicios externos.
- Configuración de Firebase, si se utiliza en el código.
- Una clave válida de Groq, si las recomendaciones con IA están habilitadas.
- Configuración del proveedor de ubicación, si corresponde.

### WebServer

- Los archivos del directorio `API_WebService`.
- El entorno de desarrollo o SDK correspondiente al framework utilizado por el servidor.
- Los puertos necesarios disponibles.
- La configuración de ejecución y los certificados requeridos para HTTPS, si corresponde.

Si el WebServer utiliza ASP.NET Core, se necesitará una versión compatible del SDK de .NET. Esto se puede verificar en el archivo del proyecto y en su configuración de destino.

---

## 🚀 Instalación y configuración

### 1. Clonar el repositorio

Ejecutar en una terminal:

```bash
git clone https://github.com/anthony078/SalvaTuComida.git
```

Entrar al directorio:

```bash
cd SalvaTuComida
```

### 2. Abrir el proyecto Android

1. Abrir Android Studio.
2. Seleccionar **Open**.
3. Elegir la carpeta del proyecto.
4. Esperar a que Android Studio termine de cargar los archivos.

### 3. Configurar los servicios externos

Antes de ejecutar la aplicación:

- Configurar Firebase si el código lo utiliza.
- Configurar Groq API si están habilitadas las recomendaciones con IA.
- Revisar los permisos de ubicación.
- Verificar que las dependencias de Gradle se resuelvan correctamente.
- Comprobar que no existan claves privadas expuestas en los archivos del proyecto.

### 4. Sincronizar Gradle

En Android Studio, seleccionar:

**File → Sync Project with Gradle Files**

Esperar a que finalice la sincronización y corregir cualquier error de dependencias o configuración.

### 5. Ejecutar la aplicación

1. Seleccionar un emulador o conectar un dispositivo Android.
2. Comprobar la configuración de ejecución.
3. Pulsar **Run**.
4. Revisar los mensajes de Android Studio si aparece algún error.

### 6. Comprobar las funciones

- Registrar y consultar alimentos.
- Revisar los avisos de vencimiento.
- Probar las recomendaciones con IA, si están implementadas.
- Verificar las funciones que dependan de Firebase.
- Comprobar los permisos y los errores de ubicación.
- Probar las funciones que se comuniquen con el WebServer, si existe esa integración.

---

## 🖥️ Ejecución del WebServer

La URL de Swagger registrada para el entorno de desarrollo es:

```text
https://localhost:7293/swagger/index.html
```

Para ejecutar el servidor, primero identifica el framework y el archivo de proyecto dentro de `API_WebService`.

### Si el WebServer utiliza ASP.NET Core

Abre una terminal en la carpeta que contiene el archivo `.csproj` y ejecuta:

```bash
dotnet restore
dotnet run
```

Estos comandos son aplicables si el proyecto dispone de un archivo `.csproj` y utiliza el SDK de .NET.

Si la configuración de ejecución utiliza el puerto `7293`, abre:

```text
https://localhost:7293/swagger/index.html
```

Si el puerto cambia, utiliza la dirección indicada en la salida de la consola o en el perfil de ejecución del servidor.

**Para verificar que funciona:**

1. Iniciar el WebServer.
2. Revisar que no aparezcan errores al arrancar.
3. Abrir la dirección de Swagger.
4. Comprobar que se muestren los endpoints disponibles.
5. Ejecutar las pruebas de los endpoints que correspondan.
6. Revisar las respuestas y los códigos de estado HTTP.

> La URL indicada es de desarrollo. No implica que el WebServer esté publicado en internet ni que sea accesible desde otros dispositivos.

---

## 📱 Conexión entre Android y WebServer

La dirección `localhost` representa el propio dispositivo o equipo desde el que se realiza la solicitud. Por eso, la dirección que funciona en el navegador del ordenador no necesariamente funcionará dentro de la aplicación Android.

### Según el entorno de ejecución

| Entorno | Dirección que se debe considerar |
|---|---|
| Navegador del ordenador donde se ejecuta el servidor | `https://localhost:7293` |
| Emulador Android estándar y servidor en el ordenador anfitrión | `https://10.0.2.2:7293` |
| Dispositivo físico conectado a la misma red | Dirección IP local del ordenador, junto con el puerto configurado |

Estas direcciones son ejemplos de conexión. Para que funcionen, el servidor debe escuchar en la interfaz de red correspondiente y el firewall debe permitir la conexión cuando sea necesario.

### Consideraciones para HTTPS

Durante el desarrollo, el servidor puede utilizar un certificado HTTPS que Android no reconoce como confiable. En ese caso, la conexión podría fallar aunque la dirección y el puerto sean correctos.

- Verificar que el certificado sea válido para el nombre o la dirección utilizada.
- Configurar correctamente los certificados de desarrollo.
- Revisar la conectividad y los permisos de red.
- No desactivar la validación de certificados como solución para producción.

**Importante:** la integración entre Android y el WebServer debe confirmarse revisando las direcciones base y las solicitudes que utiliza el código de la aplicación.

---

## 🔐 Seguridad de las claves y configuración

- No publicar claves privadas de Groq ni otros secretos en el repositorio.
- No subir archivos `.env` que contengan credenciales.
- Utilizar configuración local o variables de entorno cuando corresponda.
- Añadir los archivos sensibles al `.gitignore`.
- Restringir las claves de Google Cloud a las API necesarias.
- Revisar las reglas de seguridad de Firebase.
- Evitar incluir secretos de servidor dentro del APK.
- Utilizar un backend para gestionar las claves que no deban quedar expuestas en el cliente.
- No confundir `google-services.json` con una clave privada de servidor; aun así, la configuración de Firebase debe proteger adecuadamente los datos.
- No publicar certificados privados ni contraseñas del WebServer.
- No utilizar credenciales de desarrollo en producción.

Las claves incluidas directamente en una aplicación Android pueden extraerse del APK. Por ello, las credenciales que deban mantenerse secretas deben gestionarse en el servidor.

---

## 📁 Estructura del proyecto

La estructura siguiente es orientativa. Los nombres y ubicaciones exactos deben verificarse en el repositorio.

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

**Descripción general:**

- `app/`: contiene la aplicación Android.
- `app/src/main/java/`: contiene el código fuente Java, organizado según los paquetes del proyecto.
- `app/src/main/res/`: contiene los recursos de la aplicación, como layouts, imágenes y textos.
- `AndroidManifest.xml`: declara componentes y permisos de Android.
- `API_WebService/`: contiene los archivos del componente WebServer.
- `build.gradle` y `settings.gradle`: contienen la configuración de construcción del proyecto Android.
- `google-services.json`: archivo de configuración de Firebase, cuando se utiliza la integración habitual.

La estructura real puede variar según la organización del código y las herramientas utilizadas.

---

## 🧰 Solución de problemas

### No abre Swagger

- Verificar que el WebServer esté en ejecución.
- Comprobar el puerto configurado.
- Revisar la URL que aparece en la consola al iniciar el servidor.
- Confirmar que Swagger esté habilitado en ese entorno.
- Revisar los errores de inicio y la configuración HTTPS.

### Android no se conecta al WebServer

- No utilizar `localhost` desde el emulador para acceder al servidor del ordenador anfitrión.
- Comprobar la dirección IP y el puerto.
- Verificar que el servidor acepte conexiones desde la interfaz de red necesaria.
- Revisar el firewall.
- Comprobar el certificado HTTPS y la confianza del cliente.
- Verificar la URL base configurada en la aplicación Android.

### Fallan las recomendaciones con IA

- Comprobar que la clave de Groq esté configurada correctamente.
- Verificar la conexión a internet.
- Revisar el modelo seleccionado y los límites del servicio.
- Consultar los mensajes de error de la solicitud.

### Firebase no funciona

- Verificar el identificador de paquete de Android.
- Comprobar la ubicación de `google-services.json`.
- Revisar las dependencias y la sincronización de Gradle.
- Confirmar que los productos utilizados estén habilitados y correctamente configurados.

### La ubicación no está disponible

- Comprobar los permisos de la aplicación.
- Verificar que la ubicación esté habilitada en el dispositivo.
- Revisar el comportamiento cuando el usuario rechaza los permisos.
- Comprobar la configuración del proveedor utilizado.

---

## 👨‍💻 Autor

Proyecto académico: **HogarSmart (SalvaTuComida)**.

Repositorio oficial: [github.com/anthony078/SalvaTuComida](https://github.com/anthony078/SalvaTuComida)

## 📄 Licencia

Proyecto de carácter educativo. Los permisos de uso, modificación y distribución deben ajustarse a la licencia definida en el repositorio.

Si el proyecto todavía no tiene una licencia, se recomienda definirla antes de autorizar formalmente su reutilización o distribución.

---

**HogarSmart (SalvaTuComida)** — Una propuesta tecnológica para organizar mejor los alimentos, reducir el desperdicio y aprovechar los recursos del hogar.

