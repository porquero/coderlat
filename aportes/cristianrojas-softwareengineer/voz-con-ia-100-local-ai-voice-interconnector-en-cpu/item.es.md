---
title: 'Voz con IA 100% local: AI Voice-InterConnector en CPU'
date: '01-12-2026 14:10'
author: CristianRojas-SoftwareEngineer
ia: asistido
taxonomy:
    tool: [ai-voice-interconnector]
    resource: [tutorial]
    country: [chile]
metadata:
    description: 'CLI open source para transcribir, sintetizar, clonar voz, traducir y doblar audio en español e inglés, sin GPU ni APIs externas.'
faq:
    -
        q: '¿Se puede clonar una voz con IA sin GPU y sin conexión a internet?'
        a: 'Sí. AI Voice-InterConnector clona una voz a partir de unos 10 segundos de audio de referencia y funciona en CPU. Una vez descargados los modelos, trabaja sin conexión.'
    -
        q: '¿Qué requisitos necesita AI Voice-InterConnector?'
        a: 'Windows 10 1903 o superior (x64), Linux con glibc 2.28 o superior (x64 o ARM64) o macOS 26 en Apple Silicon. Se recomiendan 8 GB de RAM (mínimo 4 GB) y cerca de 6 GB de disco para los modelos.'
    -
        q: '¿Cómo uso AI Voice-InterConnector desde Python u otro lenguaje?'
        a: 'Todos los comandos aceptan la opción --json, así que puedes llamar al CLI como subproceso desde cualquier lenguaje y leer la respuesta estructurada.'
    -
        q: '¿Qué licencia tiene AI Voice-InterConnector?'
        a: 'El código usa la licencia MPL-2.0. Los modelos incluidos tienen licencias propias: Qwen3-TTS y DPDFNet usan Apache-2.0, y Parakeet y opus-mt usan CC-BY-4.0.'
sources:
    -
        title: 'AI Voice-InterConnector (repositorio en GitHub)'
        url: 'https://github.com/CristianRojas-SoftwareEngineer/AI-Voice-InterConnector'
---
 
AI Voice-InterConnector es un sistema de voz con IA que corre completamente en tu computador, en CPU y sin depender de APIs externas. Sirve a desarrolladores y creadores de contenido que necesitan transcribir, sintetizar, clonar voces, traducir o doblar audio en español e inglés manteniendo sus datos en local.
 
## Qué hace
 
La herramienta se distribuye como un único binario por plataforma y reúne seis capacidades en un mismo CLI:
 
| Capacidad | Comando | Motor |
|---|---|---|
| Síntesis de voz (texto a voz) | `speech say`, `speech synthesize` | Qwen3-TTS 0.6B |
| Clonación de voz | `voice clone` | Qwen3-TTS 0.6B |
| Transcripción (voz a texto) | `speech transcribe` | Parakeet TDT 0.6B v3 |
| Traducción de texto | `translate` | opus-mt |
| Doblaje voz a voz | `speech dub` | Parakeet, opus-mt y Qwen3-TTS en cadena |
| Limpieza de ruido en audio y video | `speech denoise` | DPDFNet |
 
Además incluye:
 
- Salida `--json` en todos los comandos, pensada para integrarlo con otros lenguajes.
- Un daemon opcional que mantiene los motores cargados entre llamadas y acelera el uso repetido.
- Comandos de autogestión: `self update`, `self uninstall` y `cleanup`.
- Preset `studio` por defecto en la limpieza de ruido.
## Cómo está construido
 
El CLI es un binario escrito en Rust. La síntesis corre en un proceso aparte, `qwen-tts-engine`, que se comunica con el CLI por HTTP en loopback. La transcripción usa ONNX Runtime y la traducción usa CTranslate2, ambas dentro del mismo proceso.
 
Este diseño permite trabajar sin conexión una vez descargados los modelos.
 
## Requisitos
 
| Plataforma | Soporte |
|---|---|
| Windows | 10 versión 1903 o superior, x64 |
| Linux | glibc 2.28 o superior, x64 o ARM64 (audio vía ALSA) |
| macOS | 26 o superior en Apple Silicon |
| Sin soporte | Mac con Intel y Windows ARM64 |
 
Recursos recomendados:
 
- **RAM:** 8 GB recomendados, 4 GB mínimo.
- **Disco:** cerca de 5,9 GB para los modelos, más entre 150 y 320 MB para el programa.
## Instalación
 
Cada plataforma tiene un instalador de una línea que verifica checksums, agrega el programa al PATH y descarga los modelos.
 
Windows (PowerShell):
 
```powershell
irm https://github.com/CristianRojas-SoftwareEngineer/AI-Voice-InterConnector/releases/latest/download/install.ps1 | iex
```
 
Linux y macOS:
 
```bash
curl -fsSL https://github.com/CristianRojas-SoftwareEngineer/AI-Voice-InterConnector/releases/latest/download/install.sh | sh
```
 
Otras opciones:
 
- **Homebrew (macOS):** instala el programa sin los modelos, así que después debes ejecutar `setup`.
 
  ```bash
  brew tap CristianRojas-SoftwareEngineer/ai-voice-interconnector
  brew install --cask ai-voice-interconnector
  ```
 
- **Instalación manual:** desde los archivos de cada release, verificando el checksum antes de ejecutar `self install`.
 
Para completar y revisar la instalación:
 
```bash
ai-voice-interconnector setup
ai-voice-interconnector doctor
```
 
`setup` descarga los modelos y `doctor` comprueba que todo esté listo.
 
Los binarios no están firmados. Si descargaste el archivo con el navegador o lo instalaste con Homebrew, SmartScreen (Windows) o Gatekeeper (macOS) pueden bloquear el primer arranque. Las instalaciones desde la terminal evitan este bloqueo, y Linux no lo tiene. Para autorizarlo:
 
- **Windows:** en el aviso «Windows protegió tu PC», elige **Más información** y luego **Ejecutar de todas formas**.
- **macOS:** haz clic derecho sobre el binario, elige **Abrir** y confirma, o quita la cuarentena desde la terminal:
 
  ```bash
  xattr -d com.apple.quarantine ai-voice-interconnector
  ```
 
## Uso básico
 
Sintetizar voz en español o en inglés:
 
```bash
ai-voice-interconnector speech say --text "Hola mundo"
ai-voice-interconnector speech say --text "Hello world" --target-language en
```
 
Clonar una voz desde un archivo o desde el micrófono:
 
```bash
ai-voice-interconnector voice clone --name mi_voz --speech-reference referencia.wav
ai-voice-interconnector voice clone --name mi_voz --mic --duration 10
```
 
Transcribir una grabación:
 
```bash
ai-voice-interconnector speech transcribe --audio grabacion.wav --source-language es
```
 
Traducir texto:
 
```bash
ai-voice-interconnector translate --text "Hola, ¿cómo estás?" --source-language es --target-language en
```
 
Doblar en vivo desde el micrófono con tu voz clonada:
 
```bash
ai-voice-interconnector speech dub --mic --source-language es --target-language en -v mi_voz
```
 
Limpiar el ruido de un video:
 
```bash
ai-voice-interconnector speech denoise entrevista.mp4
```
 
Para dejar el motor cargado en segundo plano, usa el daemon:
 
```bash
ai-voice-interconnector daemon start
ai-voice-interconnector daemon status
ai-voice-interconnector daemon stop
```
 
`daemon start` comprueba que los modelos estén descargados antes de arrancar.
 
La referencia completa de comandos está en `USAGE.md` y en la carpeta `docs/CLI/` del repositorio.
 
## Integración con otros lenguajes
 
Agrega `--json` a cualquier comando para recibir la respuesta en formato estructurado. Así puedes invocar el CLI como subproceso desde Python, Node.js u otro lenguaje y procesar el resultado en tu propio flujo. El README incluye un ejemplo en Python.
 
La salida estándar entrega un único objeto JSON con un `schema_version` y claves estables. Los comandos con etapas suman `context`, `total_ms`, `stages` y `warnings`, y los errores incluyen `error` y `reason`. El esquema de cada comando está en la sección «Referencia de esquemas `--json`» de `USAGE.md`.
 
## Licencias
 
| Componente | Licencia |
|---|---|
| AI Voice-InterConnector | MPL-2.0 |
| Qwen3-TTS | Apache-2.0 |
| DPDFNet | Apache-2.0 |
| Parakeet | CC-BY-4.0 |
| opus-mt | CC-BY-4.0 |
 
## Mi experiencia
 
Mi nombre es Cristián Rojas Arredondo, soy "Licenciado en Ingeniería Informática", especializado en "Ingeniería, Arquitectura y Desarrollo de Software".
 
En el siguiente documento presentaré mi perfil profesional, abarcando mi formación académica, desarrollo profesional, especialización actual y mis objetivos a mediano y largo plazo. Adicionalmente, presentaré mis proyectos personales más relevantes sobre investigación, análisis, diseño y desarrollo de software.
 
