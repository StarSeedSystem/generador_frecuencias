> [!IMPORTANT]
> **Omnifrecuencias se ha mudado.** El repositorio oficial es **[alexbordongarrigos/omnifrecuencias](https://github.com/alexbordongarrigos/omnifrecuencias)**: ahí están el código actual y las [últimas descargas](https://github.com/alexbordongarrigos/omnifrecuencias/releases/latest). Este repositorio queda archivado y solo conserva la v2.0.0.

<div align="center">

<img src="public/omnifrecuencias.png" alt="Icono de Omnifrecuencias" width="112" />

# Omnifrecuencias

**Escucha, combina y visualiza frecuencias en tiempo real, solo o en sesiones en vivo con tu comunidad.**

[![Última versión](https://img.shields.io/github/v/release/StarSeedSystem/generador_frecuencias?label=versi%C3%B3n&color=a855f7)](https://github.com/StarSeedSystem/generador_frecuencias/releases/latest)
[![Licencia](https://img.shields.io/badge/licencia-pendiente%20de%20definir-lightgrey)](#licencia)
[![Web en vivo](https://img.shields.io/badge/web-omnifrecuencias.vercel.app-22d3ee)](https://omnifrecuencias.vercel.app)
[![Plataformas](https://img.shields.io/badge/plataformas-Web%20%C2%B7%20macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS%20(PWA)-ec4899)](#descargas)

[**Abrir en la web**](https://omnifrecuencias.vercel.app) · [**Descargas**](#descargas) · [**Documentación**](#cómo-funciona)

</div>

> **In short (English):** Omnifrecuencias (OmniFrequency) is a holographic frequency generator: a library of documented frequencies, a multi-oscillator synth with 3D panning, live 2D / 3D cymatics / spiral visualizers, and synchronized live sessions with voice, video and chat. It runs in the browser at [omnifrecuencias.vercel.app](https://omnifrecuencias.vercel.app), as an installable PWA and as desktop/Android apps ([latest release](https://github.com/StarSeedSystem/generador_frecuencias/releases/latest)). Part of the StarSeed ecosystem; sign in with your StarSeed OS account.

---

## Qué es

Omnifrecuencias es un **estudio de frecuencias** para explorar el sonido: eliges una frecuencia de la biblioteca (Solfeggio, resonancias planetarias, ondas cerebrales, chakras…), la combinas con otras y ves en pantalla cómo se transforma en geometría. Puedes guardar tus mezclas, compartirlas con la comunidad o abrir una **sesión en vivo** donde todas las personas escuchan y ven lo mismo al mismo tiempo.

Funciona en el navegador sin instalar nada, se instala como app y forma parte del ecosistema de [StarSeed OS](https://starseed-os.vercel.app).

## Descargas

Versión actual: **v2.0.0** (22 de septiembre de 2026). Usa siempre **[la última versión](https://github.com/StarSeedSystem/generador_frecuencias/releases/latest)** para no quedarte con un enlace viejo. Dentro de la app, el botón **Instalar Apps SO** detecta tu sistema y te ofrece el archivo adecuado.

| Sistema | Archivo | Tamaño | Cómo instalar |
|---|---|---|---|
| macOS | [`OmniFrequency.dmg`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency.dmg) | 120,6 MB | Abre el `.dmg` y arrastra OmniFrequency a Aplicaciones. |
| macOS (zip) | [`OmniFrequency-mac.zip`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency-mac.zip) | 120,8 MB | Descomprime y mueve la app a Aplicaciones. |
| Windows 10/11 | [`OmniFrequency-Setup.exe`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency-Setup.exe) | 195,9 MB | Ejecuta el instalador y sigue los pasos. |
| Windows (portátil) | [`OmniFrequency-Windows.zip`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency-Windows.zip) | 148,0 MB | Descomprime y abre la app, sin instalar. |
| Linux | [`OmniFrequency.AppImage`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency.AppImage) | 127,4 MB | `chmod +x OmniFrequency.AppImage` y ábrelo. |
| Android | [`OmniFrequency.apk`](https://github.com/StarSeedSystem/generador_frecuencias/releases/download/v2.0.0/OmniFrequency.apk) | 6,0 MB | Abre el APK y permite «instalar apps desconocidas» si te lo pide. |
| iPhone / iPad | App web instalable | — | En Safari: **Compartir → Añadir a pantalla de inicio**. |
| Cualquier navegador | [omnifrecuencias.vercel.app](https://omnifrecuencias.vercel.app) | — | Sin instalar nada; funciona también sin conexión una vez cargada. |

**Primera apertura en escritorio.** Los binarios no están firmados por Apple ni Microsoft: en macOS haz clic derecho → **Abrir**; en Windows, **Más información → Ejecutar de todas formas**. Las apps de escritorio buscan actualizaciones al arrancar y te avisan cuando hay una nueva.

## Funciones principales

- **Biblioteca de frecuencias**: 56 frecuencias documentadas (Solfeggio, cósmicas, neuroacústica, Rife, chakras, megalitos, afinaciones pitagóricas, ritmos y sinergias), con buscador y orden por Hz, nombre o ubicación.
- **Generador multi-oscilador**: ondas seno, cuadrada, sierra y triángulo; volumen y paneo 3D (X, Y, Z) por oscilador; binaurales y «sinergias» que montan varias capas de una vez; deshacer y rehacer.
- **Visualizadores en vivo**: osciloscopio 2D, **cimática 3D** (patrones de Chladni con partículas que migran a las líneas nodales) y **espiral**.
- **Generador con IA**: describe lo que buscas y Gemini propone una mezcla (con tu propia clave). Sin clave, un generador matemático local crea mezclas de hasta 21 osciladores.
- **Tus presets, organizados**: explorador de carpetas, copia de seguridad para exportar e importar, y envío a tu **Biblioteca de StarSeed OS**.
- **Comunidad**: publica tus mezclas («partículas»), descubre las de otras personas y sigue perfiles («resonar»).
- **Sesiones en vivo sincronizadas**: invita con un enlace; todas las personas escuchan la misma mezcla, con llamada de voz y vídeo, chat, permisos por participante y un **santuario virtual 3D** navegable.
- **Red mesh multi-medio**: sincroniza por pestañas y ventanas del mismo equipo sin internet, entre dispositivos por WebRTC y con nodos LoRa (Meshtastic) conectados por cable (Web Serial).
- **Inicio de sesión StarSeed**: entra con tu cuenta de StarSeed OS (correo o nombre de usuario).
- **Pantalla siempre encendida** durante las sesiones, reproductor global y app instalable (PWA) que funciona sin conexión.

## Cómo funciona

```mermaid
flowchart LR
    B["Biblioteca de<br/>frecuencias"] --> G["Generador<br/>Web Audio API"]
    G --> V["Visualizadores<br/>2D · cimática 3D · espiral"]
    G <--> P["Presets y carpetas<br/>en tu dispositivo"]
    P -. "exportar / importar" .-> L["Biblioteca de<br/>StarSeed OS"]
    G <--> S[("Supabase StarSeed<br/>cuenta · comunidad · sesiones")]
    G <--> R["Sesión en vivo<br/>Realtime + WebRTC"]
    G <--> M["Red mesh<br/>BroadcastChannel · LoRa"]
```

Todo el sonido se genera **en tu dispositivo** con la Web Audio API: cada oscilador tiene su propio nodo de volumen y de paneo espacial. Los visualizadores leen esa misma señal y la dibujan con Canvas y three.js. Cuando abres una sesión en vivo, Supabase Realtime coordina a los participantes y el audio y el vídeo viajan directamente entre dispositivos (WebRTC).

**Stack:** React 19 · Vite 6 · TypeScript · Tailwind CSS 4 · three.js · Supabase · vite-plugin-pwa · Electron 41 (electron-builder + electron-updater) · Capacitor 8 (Android).

## Desarrollo local

Necesitas **Node.js 20 o superior** (recomendado 22) y npm.

```bash
git clone https://github.com/StarSeedSystem/generador_frecuencias.git
cd generador_frecuencias
npm install
npm run dev          # http://localhost:3000
```

Variables de entorno (en `.env.local`, que git ignora): `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` para conectar con StarSeed. No pongas `GEMINI_API_KEY` en un despliegue público: Vite la incrustaría en el código que descarga el navegador. Es mejor que cada persona use su propia clave desde la app.

| Comando | Qué hace |
|---|---|
| `npm run build` | Compila la web en `dist/` |
| `npm run preview` | Sirve la compilación para probarla |
| `npm run electron:dev` | Abre la app de escritorio contra `npm run dev` |
| `npm run electron:build` | Compila y empaqueta la app de escritorio en `dist_electron/` |

**Android.** La carpeta `android/` no se versiona. La primera vez: `npm run build && npx cap add android`; después, `npx cap sync android` y `npx cap open android` para compilar en Android Studio.

## Estructura del proyecto

```
.
├── App.tsx               vistas principales: introducción, librería, generador, comunidad
├── components/           generador, visualizadores, sesiones en vivo, sala 3D, comunidad…
├── hooks/                audio (useAudio), archivos, WebRTC, mesh, wake lock, deshacer
├── services/             cuenta StarSeed, comunidad, red mesh, IA, actualizaciones
├── data/frequencies.ts   la biblioteca de frecuencias
├── types.ts              tipos y categorías
├── electron/             proceso principal de la app de escritorio
├── supabase/migrations/  esquema de tablas (perfiles, presets, sesiones, archivos)
├── public/               iconos y manifiesto de la PWA
└── vite.config.ts        compilación y PWA
```

## Privacidad y seguridad

- **El sonido no sale de tu dispositivo.** Se genera localmente; la app no graba ni envía audio salvo que actives voz o vídeo en una sesión en vivo.
- **Llamadas entre personas.** En una sesión, voz y vídeo van de dispositivo a dispositivo (WebRTC). Para conectar se usan servidores STUN públicos (Google y Twilio), que ven tu dirección IP pero no el contenido.
- **Presets locales por defecto.** Tus carpetas y mezclas se guardan en el navegador hasta que decides publicarlas o exportarlas.
- **Con cuenta StarSeed** se guardan en la base de datos de StarSeed (Supabase): tu sesión, las mezclas que publicas, las sesiones en vivo que creas, a quién sigues y los presets que envías a tu Biblioteca.
- **IA opcional.** Si usas tu clave de Gemini, tu descripción va directamente a Google y la clave no se guarda. Sin clave, todo ocurre en tu dispositivo.
- **Hardware solo con permiso.** Micrófono, cámara y puertos serie (LoRa) se piden de forma explícita.
- **Sin publicidad ni analítica.** La app solo consulta GitHub para saber si hay una versión nueva (al arrancar y cada 30 minutos).

¿Has encontrado una vulnerabilidad? No abras un issue público: usa **Security → Report a vulnerability** en este repositorio (si no aparece, abre un issue pidiendo un canal privado, sin detalles).

## Contribuir

1. Busca o abre un [issue](https://github.com/StarSeedSystem/generador_frecuencias/issues) contando qué quieres mejorar.
2. Crea una rama, haz commits pequeños con mensajes claros ([Conventional Commits](https://www.conventionalcommits.org/es/)).
3. Comprueba que `npm run build` funciona y prueba tu cambio en el navegador.
4. Abre un pull request explicando **qué** cambia, **por qué** y **cómo lo probaste**.

Las contribuciones siguen los principios de la Sociedad StarSeed: tecnología para expandir la conciencia, nunca para controlar, y acceso libre a lo esencial.

## Licencia

**Pendiente de definir por el autor.** Este repositorio todavía no incluye un archivo `LICENSE`; mientras no lo tenga, por defecto se reservan todos los derechos. Como referencia, [StarSeed OS](https://github.com/StarSeedSystem/starseed-system) se publica bajo [AGPL-3.0](https://github.com/StarSeedSystem/starseed-system/blob/main/LICENSE).

## Ecosistema StarSeed

- **[StarSeed OS](https://starseed-os.vercel.app)**: el sistema operativo social descentralizado. Omnifrecuencias también funciona **dentro** de StarSeed OS, en `/omnifrecuencias`. ([código](https://github.com/StarSeedSystem/starseed-system))
- **[Audiomorphic](https://audiomorphic.vercel.app)**: convierte el sonido en geometría sagrada viva, con VR y AR. ([código](https://github.com/StarSeedSystem/Audiomorphic-AR-app))
- **[Fundación StarSeed](https://linktr.ee/FundacionStarseed)**: comunidad y proyectos.

<div align="center">
<sub>Creado por Alex Bordón Garrigós y la comunidad StarSeed.</sub>
</div>
