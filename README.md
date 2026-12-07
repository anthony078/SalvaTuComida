# 🥗 HogarSmart (SalvaTuComida)

> **Tu hogar, bajo control** — Gestiona tu inventario de alimentos, reduce el desperdicio y organiza tus compras de forma inteligente.





\


---

## 📖 Tabla de contenidos

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologías utilizadas](#-tecnologías-utilizadas)
- [Servicios externos y API](#-servicios-externos-y-api)
- [Requisitos previos](#-requisitos-previos)
- [Instalación y configuración](#-instalación-y-configuración)
- [Seguridad de las claves](#-seguridad-de-las-claves)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 🎯 Sobre el proyecto

**HogarSmart (SalvaTuComida)** es una aplicación Android desarrollada en Java que ayuda a las familias a gestionar sus alimentos, reducir el desperdicio y ahorrar dinero mediante un mejor control de los productos disponibles en el hogar.

La aplicación busca resolver un problema cotidiano: comprar alimentos que terminan venciendo antes de ser consumidos.

Para ello, integra funcionalidades de inventario, avisos de vencimiento, recomendaciones de recetas y organización de compras.

## ✨ Funcionalidades

- 🥛 **Inventario de alimentos:** registrar, consultar, actualizar y eliminar productos.
- ⏰ **Control de vencimientos:** identificar los alimentos próximos a vencer.
- 🍳 **Recomendaciones con IA:** generar sugerencias de recetas utilizando Groq y los ingredientes disponibles.
- 🛒 **Lista de compras:** organizar los productos que se necesitan comprar.
- 📊 **Estadísticas:** consultar información sobre el consumo de alimentos, según las funciones implementadas.
- 📍 **Ubicación:** utilizar el servicio de ubicación para las funciones de la aplicación que lo requieran.
- 🔥 **Servicios Firebase:** utilizar los productos de Firebase configurados en el proyecto para las funciones correspondientes.

> Las funciones disponibles dependen de la implementación actual del código fuente y de la configuración de los servicios externos.

---

## 🧩 Módulos principales

| Módulo        | Descripción                                                                        |
| ------------- | ---------------------------------------------------------------------------------- |
| 🏠 Inicio     | Resumen del inventario y productos próximos a vencer.                              |
| 📦 Inventario | Gestión de alimentos y consulta de su estado.                                      |
| 🍳 Recetas    | Recomendaciones basadas en los ingredientes disponibles.                           |
| 🛒 Compras    | Administración de la lista de compras.                                             |
| 👤 Perfil     | Información del usuario y opciones de configuración, si están implementadas.       |
| 📍 Ubicación  | Acceso a la ubicación cuando una función lo necesita y el usuario concede permiso. |

---

## 🛠️ Tecnologías utilizadas

| Categoría               | Tecnología                                                                          |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Lenguaje                | Java                                                                                |
| IDE                     | Android Studio                                                                      |
| Construcción            | Gradle                                                                              |
| Interfaz                | Material Design, ConstraintLayout, CardView y RecyclerView, según la implementación |
| Base de datos local     | SQLite, si está habilitada en el proyecto                                           |
| Inteligencia artificial | Groq API                                                                            |
| Servicios en la nube    | Firebase, según los productos configurados                                          |
| Ubicación               | API o proveedor de ubicación utilizado por la aplicación                            |
| Compatibilidad          | Android 7.0 (API 24) o la versión mínima definida en Gradle                         |

---

## 🔌 Servicios externos y API

### 1. 🤖 Groq API — Recomendaciones con inteligencia artificial

Groq permite conectar la aplicación con modelos de lenguaje para generar recomendaciones y sugerencias de recetas.

**Crear una clave de API:**

1. Acceder a [Groq Console](https://console.groq.com/keys).
2. Iniciar sesión o crear una cuenta.
3. Generar una clave de API.
4. Configurarla en el mecanismo de almacenamiento que utilice el proyecto.
5. Comprobar que la solicitud incluya el modelo disponible, los ingredientes y las instrucciones necesarias.

**Uso previsto:**

- Sugerir recetas con los alimentos disponibles.
- Proponer formas de aprovechar productos próximos a vencer.
- Generar recomendaciones de consumo.

La disponibilidad de estas funciones depende de la integración implementada, del modelo seleccionado y de los límites del servicio.

### 2. 🔥 Firebase — Servicios en la nube

Firebase proporciona servicios que una aplicación Android puede utilizar para autenticación, almacenamiento de datos u otras funciones.

**Configuración inicial:**

1. Abrir [Firebase Console](https://console.firebase.google.com/).
2. Crear un proyecto o seleccionar uno existente.
3. Registrar la aplicación Android utilizando el identificador de paquete exacto del proyecto.
4. Descargar el archivo `google-services.json`.
5. Colocar el archivo en el directorio `app/`, si el proyecto utiliza la integración habitual de Firebase para Android.
6. Verificar las dependencias de Gradle y el complemento de Google Services.
7. Habilitar únicamente los productos de Firebase que la aplicación realmente utilice.

**Importante:** Firebase no requiere necesariamente todos sus servicios. La configuración final debe coincidir con las clases Java y dependencias presentes en el repositorio.

### 3. 📍 Servicio de ubicación

La aplicación puede utilizar un proveedor de ubicación para obtener la posición del dispositivo cuando una funcionalidad lo requiera.

**Configuración:**

1. Identificar qué proveedor utiliza el proyecto: Google Play Services Location, Google Maps u otra API.
2. Revisar las dependencias declaradas en Gradle.
3. Verificar los permisos de ubicación en `AndroidManifest.xml`.
4. Solicitar los permisos necesarios en tiempo de ejecución.
5. Gestionar los casos en que el usuario rechace el permiso o la ubicación no esté disponible.
6. Si el proveedor requiere una clave de API, configurarla de acuerdo con su documentación y las restricciones de seguridad correspondientes.

**Privacidad:** la ubicación solo debe solicitarse cuando sea necesaria para una función concreta y con los permisos correspondientes.

---

## 💻 Requisitos previos

Antes de ejecutar el proyecto, se recomienda contar con:

- Android Studio.
- JDK compatible con la versión de Gradle del proyecto.
- Android SDK requerido por la aplicación.
- Acceso a internet para las funciones que dependan de servicios externos.
- Un proyecto Firebase configurado, si el código utiliza Firebase.
- Una clave de Groq válida, si las recomendaciones con IA están habilitadas.
- Configuración del proveedor de ubicación, si alguna función depende de él.

---

## 🚀 Instalación y configuración

### 1. Obtener el código

Clonar el repositorio:

```bash
git clone https://github.com/anthony078/SalvaTuComida.git
```

Abrir la carpeta del proyecto desde Android Studio.

### 2. Configurar los servicios externos

Antes de ejecutar la aplicación:

- Configurar Firebase si se utiliza en el código.
- Configurar Groq si están habilitadas las recomendaciones con IA.
- Revisar la API y los permisos de ubicación.
- Comprobar que no existan claves personales expuestas en los archivos del proyecto.

### 3. Sincronizar Gradle

En Android Studio, seleccionar **Sync Project with Gradle Files** y comprobar que las dependencias se resuelvan correctamente.

### 4. Ejecutar la aplicación

Seleccionar un emulador o dispositivo Android compatible y pulsar **Run**.

### 5. Comprobar las funciones

- Registrar y consultar alimentos.
- Revisar el comportamiento de los avisos de vencimiento.
- Probar las recomendaciones con IA, si están implementadas.
- Verificar las funciones que dependan de Firebase.
- Comprobar el manejo de permisos y errores de ubicación.

---

## 🔐 Seguridad de las claves

- No subir claves privadas de Groq ni otros secretos al repositorio.
- No publicar archivos `.env` ni archivos locales que contengan credenciales.
- Utilizar variables de entorno o configuración local para las claves durante el desarrollo.
- Añadir los archivos sensibles al `.gitignore`, cuando corresponda.
- Restringir las claves de Google Cloud y sus API a los servicios necesarios.
- Recordar que una clave incluida directamente en una aplicación Android puede extraerse del APK. Para proteger una clave de Groq en producción, es preferible utilizar un backend que gestione las solicitudes.
- No confundir `google-services.json` con una clave privada de servidor: aun así, debe revisarse la configuración de Firebase y sus reglas de seguridad.

---

## 📁 Estructura del proyecto

La estructura exacta debe verificarse en el repositorio. A nivel general, el proyecto incluye:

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
├── build.gradle
├── settings.gradle
└── README.md
```

> Esta estructura es orientativa. La ubicación de los archivos de configuración depende de cómo esté organizado el proyecto.

---

## 👨‍💻 Autor

Proyecto académico: **HogarSmart (SalvaTuComida)**.

Repositorio: [github.com/anthony078/SalvaTuComida](https://github.com/anthony078/SalvaTuComida)

## 📄 Licencia

Proyecto de carácter educativo. Los permisos de uso y distribución deben ajustarse a la licencia definida en el repositorio.(falat agera que funcioan webserver [https://localhost:7293/swagger/index.html](https://localhost:7293/swagger/index.html)

)

