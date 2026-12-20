# 📍 Google Maps Marcadores

![Plataforma](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Lenguaje](https://img.shields.io/badge/lenguaje-Java-ED8B00?logo=openjdk&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-SDK-4285F4?logo=googlemaps&logoColor=white)

Aplicación móvil Android desarrollada en **Java** con Android Studio e integración con **Google Maps**. Muestra restaurantes cercanos en un mapa mediante marcadores interactivos; al seleccionar uno, se despliega su información e imágenes.

## 📑 Tabla de contenido

- [Características](#-características)
- [Capturas de pantalla](#-capturas-de-pantalla)
- [Tecnologías utilizadas](#️-tecnologías-utilizadas)
- [Requisitos previos](#-requisitos-previos)
- [Instalación y configuración](#-instalación-y-configuración)
- [Cómo usar la app](#-cómo-usar-la-app)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Mejoras futuras](#-mejoras-futuras)
- [Objetivo del proyecto](#-objetivo-del-proyecto)
- [Autor](#-autor)

## ✨ Características

- 🗺️ Visualización de mapas con Google Maps.
- 📍 Marcadores que representan restaurantes cercanos.
- ℹ️ Información detallada del restaurante al tocar su marcador.
- 🖼️ Imágenes de cada establecimiento.
- 📱 Diseñada para dispositivos Android.

## 📸 Capturas de pantalla

| Mapa con marcadores | Información del establecimiento |
|:---:|:---:|
| <img src="https://github.com/cumaki1234/GoogleMapsMarcadores/assets/129130678/5021d8fb-f350-44de-b6c3-c47cc4c158b8" width="280" alt="Mapa con marcadores de restaurantes"> | <img src="https://github.com/cumaki1234/GoogleMapsMarcadores/assets/129130678/c41de7a3-971e-454a-8cdf-6170e886ed46" width="280" alt="Información de restaurantes"> |

## 🛠️ Tecnologías utilizadas

| Categoría | Herramienta |
|---|---|
| Lenguaje | Java |
| IDE | Android Studio |
| Mapas | Maps SDK for Android (Google Maps Platform) |
| Compilación | Gradle |

## 📋 Requisitos previos

- [Android Studio](https://developer.android.com/studio) (versión reciente).
- JDK compatible con tu versión de Android Studio.
- Un dispositivo físico o emulador con **Google Play Services**.
- Una **API Key de Google Maps** (ver más abajo).

## 🚀 Instalación y configuración

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/cumaki1234/GoogleMapsMarcadores.git
   ```

2. **Abre el proyecto** en Android Studio y espera a que Gradle sincronice.

3. **Obtén una API Key** en la [Google Cloud Console](https://console.cloud.google.com/) y habilita **Maps SDK for Android**.

4. **Agrega tu API Key** en `AndroidManifest.xml`:

   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="TU_API_KEY_AQUI" />
   ```


5. **Ejecuta la app** con el botón ▶️ en un emulador o dispositivo.

## 📱 Cómo usar la app

1. Abre la aplicación y espera a que cargue el mapa.
2. Explora los marcadores que indican los restaurantes cercanos.
3. Toca un marcador para ver su información e imágenes.

## 🗂️ Estructura del proyecto

```
GoogleMapsMarcadores/
├── app/
│   ├── src/main/
│   │   ├── java/        # Código fuente (Activities, lógica de marcadores)
│   │   ├── res/         # Layouts, imágenes y recursos
│   │   └── AndroidManifest.xml
│   └── build.gradle
└── README.md
```

## 🎯 Objetivo del proyecto

Explorar e implementar la integración de Google Maps en una aplicación Android, usando marcadores interactivos para identificar restaurantes cercanos y consultar su información de forma sencilla.

## 👤 Autor

Desarrollado por **[cumaki1234](https://github.com/cumaki1234)**.

<!-- Opcional: agrega una licencia, por ejemplo MIT, con un archivo LICENSE -->
