# Javascript-Server-Audio-Scribe-API-Utility-Class-CommonJS-CJS-Module

# 🎙️ ApiAudioScribeController

Node.js (CommonJS) controller designed to manage audio uploads, sequential GPU task queuing, speaker-diarized transcription (WhisperX), and automatic temporary file cleanup.

---

## 📋 Table of Contents

- [Key Features](#-key-features)
- [Architecture & Workflow](#-architecture--workflow)
- [Requirements & Environment Variables](#-requirements--environment-variables)
- [Lifecycle & Initialization](#-lifecycle--initialization)
- [API Endpoints](#-api-endpoints)
  - [1. Upload Audio File](#1-upload-audio-file-uploadaudiofile)
  - [2. Transcribe Audio](#2-transcribe-audio-transcribe)
  - [3. Get Queue Status](#3-get-queue-status-getstatus)
  - [4. Abort Transcription](#4-abort-transcription-aborttranscription)
- [Execution Modes](#-execution-modes)
- [Error Handling & HTTP Status Codes](#-error-handling--http-status-codes)
- [Express Integration Example](#-express-integration-example)

---

## ✨ Key Features

* **Sequential GPU Queue (`#queue`):** Ensures only one audio file is processed at a time to prevent GPU Out-Of-Memory (OOM) crashes.
* **Dual Execution Mode:** Supports local execution via a Python child process (`spawn`) or HTTP requests to a dedicated **FastAPI** microservice with automatic retries.
* **Real-Time Job Cancellation:** Allows aborting queued or running jobs by killing the active Python process (`SIGKILL`) or aborting the `fetch` request (`AbortController`).
* **Dialogue Formatting:** Automatically groups consecutive segments from the same speaker into a clean, timestamped script (`[MM:SS]` or `[HH:MM:SS]`).
* **Automated Storage Cleanup:** Deletes temporary audio files immediately after completion or cancellation, plus runs an hourly garbage collector for orphaned files older than 24 hours.

---

## 🔄 Architecture & Workflow

```text
[Client] ──(1. POST /upload)──▶ [Multer] ──▶ Saves to ./uploads/
[Client] ──(2. POST /transcribe)──▶ [GPU Queue (#enqueue)]
                                            │
                        ┌───────────────────┴───────────────────┐
                        ▼ (Local Mode)                          ▼ (FastAPI Mode)
             [Python WhisperX Subprocess]            [HTTP POST to SPARK_WHISPER_URL]
                        │                                       │
                        └───────────────────┬───────────────────┘
                                            ▼
                           [Speaker Dialogue Formatting]
                                            │
                                            ▼
                        [JSON Response + Temp File Deletion]
```

---

## ⚙️ Requirements & Environment Variables

### Node.js Dependencies
* `multer` (handles `multipart/form-data` file uploads).
* Node.js **v20+** (required for native `fetch`, `FormData`, `Blob`, and `AbortSignal.any`).

### Environment Variables (`.env`)

| Variable | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `TRANSCRIPTION_MODE` | No | Defines the execution engine. Set to `'FastAPI'` to use the remote REST API; otherwise, runs the local Python script. | `FastAPI` or `Local` |
| `HF_TOKEN` | If `Local` | **Hugging Face** access token inherited by `transcribe.py` via `process.env` to load `pyannote.audio` speaker diarization models. | `hf_aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `SPARK_WHISPER_URL` | If `FastAPI` | Full endpoint URL for the FastAPI transcription container. | `http://localhost:8000/transcribe` |
| `SPARK_API_KEY` | If `FastAPI` | Authentication key sent via the `X-API-Key` header. | `sk-12345abcde...` |


### Internal Static Paths (Local Mode)
* **Upload directory:** `./uploads`
* **Python virtual environment:** `./.venv/bin/python`
* **Transcription script:** `python/transcribe.py`

---

## 🚀 Lifecycle & Initialization

When the class is loaded by Node.js for the first time, two `static { ... }` blocks execute sequentially:

1. **Directory Check:** Verifies whether `./uploads` exists and creates it recursively if missing.
2. **Initial & Scheduled Cleanup:** Runs `#cleanOldUploads(24)` on startup and sets an hourly interval (`.unref()` so it does not keep the Node.js event loop alive) to delete files older than 24 hours.

---

## 🔌 API Endpoints

All public methods are bound in the `constructor` so they can be passed directly as Express route handlers.

### 1. Upload Audio File (`uploadAudioFile`)

Validates and stores the uploaded audio file on disk.

* **Form-Data Field:** `audioFile`
* **Allowed Formats:** `.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`, `.flac`, `.aac`, `.mp4` (or any `audio/*` MIME type).
* **Max File Size:** `100 MB`.
* **Success Response (`200 OK`):**
  ```json
  {
    "message": "Audio uploaded successfully",
    "filename": "1715000000000-123456789.mp3"
  }
  ```

---

### 2. Transcribe Audio (`transcribe`)

Queues the uploaded file, executes WhisperX, and returns the formatted speaker dialogue alongside the raw JSON output.

* **Request Body (`application/json`):**
  ```json
  {
    "filename": "1715000000000-123456789.mp3"
  }
  ```
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "transcription": "[00:00] SPEAKER_00 : Hello, how are you?\n[00:04] SPEAKER_01 : Doing great, thanks.\n",
    "raw": {
      "segments": [ ... ]
    }
  }
  ```

---

### 3. Get Queue Status (`getStatus`)

Returns the filename currently being processed on the GPU.

* **Success Response (`200 OK`):**
  ```json
  {
    "activeFile": "1715000000000-123456789.mp3"
  }
  ```
  *(Returns `null` if the GPU is idle).*

---

### 4. Abort Transcription (`abortTranscription`)

Cancels a queued job or immediately terminates an active transcription, removing the temporary audio file.

* **Request Body (`application/json`):**
  ```json
  {
    "filename": "1715000000000-123456789.mp3"
  }
  ```
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Transcription aborted."
  }
  ```

---

## ⚙️ Execution Modes

### Local Mode (Default)
* Spawns a child process using `child_process.spawn` running `./.venv/bin/python python/transcribe.py <audio_path>`.
* Enforces `PYTHONIOENCODING=utf8` to prevent character encoding issues.
* Safely extracts the JSON payload from `stdout`, ignoring any surrounding warning logs emitted by PyTorch or WhisperX.

### FastAPI Mode (`TRANSCRIPTION_MODE=FastAPI`)
* Sends the audio file via native `fetch` and `FormData` to `SPARK_WHISPER_URL`.
* **Timeout:** 5 minutes (`300000 ms`).
* **Fault Tolerance:** Automatically retries up to **3 times** with a **5-second** delay upon transient network errors (`EPIPE`, `ECONNREFUSED`, `ECONNRESET`).

---

## 🚨 Error Handling & HTTP Status Codes

| HTTP Status | Meaning | Common Cause |
| :---: | :--- | :--- |
| **`400`** | Bad Request | Missing file, unsupported audio format, file >100 MB, or missing `filename` in request body. |
| **`404`** | Not Found | Audio file not found in `./uploads` or no active/queued job matches the provided `filename`. |
| **`499`** | Client Closed Request | Transcription was aborted by the user (`/abort`) or timed out. |
| **`500`** | Internal Server Error | Python script failure, malformed JSON output, or unexpected runtime error. |
| **`503`** | Service Unavailable | FastAPI container remained unreachable after 3 retry attempts (`retryable: true`). |

---

## 💻 Express Integration Example

```javascript
const express = require('express');
const ApiAudioScribeController = require('./controllers/ApiAudioScribeController');

const app = express();
app.use(express.json());

const audioController = new ApiAudioScribeController();

app.get('/api/audio/status', audioController.getStatus);
app.post('/api/audio/upload', audioController.uploadAudioFile);
app.post('/api/audio/transcribe', audioController.transcribe);
app.post('/api/audio/abort', audioController.abortTranscription);

app.listen(3000, () => {
    console.log('Server running at http://localhost:3000');
});
```

## 📊 Sequence Diagrams

### 1. Full Workflow: Upload & Transcription

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as ApiAudioScribeController
    participant Disk as ./uploads/
    participant Queue as GPU Queue (#queue)
    participant Engine as WhisperX (Python / FastAPI)

    Client->>API: POST /api/audio/upload (audioFile)
    API->>Disk: Saves file with unique filename
    API-->>Client: 200 OK { filename: "17150000-audio.mp3" }

    Client->>API: POST /api/audio/transcribe { filename }
    API->>Disk: Verifies file exists
    API->>Queue: Enqueues job (#enqueue)
    activate Queue
    Queue->>Engine: Runs transcription (spawn or fetch)
    activate Engine
    Engine-->>Queue: Returns JSON with segments & speakers
    deactivate Engine
    Queue-->>API: Releases GPU (#activeFile = null)
    deactivate Queue

    API->>API: Formats dialogue by speaker
    API->>Disk: Deletes temporary file (finally)
    API-->>Client: 200 OK { success: true, transcription, raw }
```

### 2. Cancellation Workflow (`abortTranscription`)

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as ApiAudioScribeController
    participant Engine as Active Process (Python / Fetch)
    participant Disk as ./uploads/

    Note over Client,Engine: Transcription is currently running or queued
    Client->>API: POST /api/audio/abort { filename }
    API->>API: Sets job.aborted = true
    API->>Engine: Sends SIGKILL / AbortController.abort()
    Engine--xAPI: Halts execution (Error: ABORTED)
    API->>Disk: Deletes temporary file
    API-->>Client: 200 OK { success: true, message: "Transcription aborted." }
    API-->>Client: (Original /transcribe request) 499 Client Closed Request
```

---

## 🧪 `curl` Request Examples

### 1. Upload an audio file
```bash
curl -X POST http://localhost:3000/api/audio/upload \
  -F "audioFile=@/path/to/your/recording.mp3"
```

### 2. Start transcription
*(Replace `filename` with the one returned in the previous step)*
```bash
curl -X POST http://localhost:3000/api/audio/transcribe \
  -H "Content-Type: application/json" \
  -d '{"filename": "1715000000000-123456789.mp3"}'
```

### 3. Check current GPU queue status
```bash
curl -X GET http://localhost:3000/api/audio/status
```

### 4. Abort a queued or running transcription
```bash
curl -X POST http://localhost:3000/api/audio/abort \
  -H "Content-Type: application/json" \
  -d '{"filename": "1715000000000-123456789.mp3"}'
```



================================================================================================================================

# 🎙️ ApiAudioScribeController

Controlador en Node.js (CommonJS) diseñado para gestionar la subida, encolado secuencial en GPU, transcripción con diarización de hablantes (WhisperX) y limpieza automática de archivos de audio.

---

## 📋 Tabla de Contenidos

- [Características Principales](#-características-principales)
- [Arquitectura y Flujo de Trabajo](#-arquitectura-y-flujo-de-trabajo)
- [Requisitos y Variables de Entorno](#-requisitos-y-variables-de-entorno)
- [Ciclo de Vida e Inicialización](#-ciclo-de-vida-e-inicialización)
- [Endpoints de la API](#-endpoints-de-la-api)
  - [1. Subir archivo de audio](#1-subir-archivo-de-audio-uploadaudiofile)
  - [2. Transcribir audio](#2-transcribir-audio-transcribe)
  - [3. Consultar estado](#3-consultar-estado-getstatus)
  - [4. Cancelar transcripción](#4-cancelar-transcripción-aborttranscription)
- [Modos de Ejecución](#-modos-de-ejecución)
- [Gestión de Errores y Códigos HTTP](#-gestión-de-errores-y-códigos-http)
- [Ejemplo de Integración con Express](#-ejemplo-de-integración-con-express)

---

## ✨ Características Principales

* **Cola Secuencial en GPU (`#queue`):** Garantiza que solo se procese un archivo de audio a la vez para evitar desbordamientos de memoria (OOM) en la GPU.
* **Modo Dual de Transcripción:** Soporta ejecución local mediante un subproceso de Python (`spawn`) o peticiones HTTP a un microservicio externo en **FastAPI** con reintentos automáticos.
* **Cancelación en Tiempo Real:** Permite abortar tareas tanto en cola como en plena ejecución, matando el proceso hijo (`SIGKILL`) o abortando la petición `fetch` (`AbortController`).
* **Diarización Formateada:** Agrupa automáticamente los segmentos consecutivos de un mismo hablante en un guion limpio con marcas de tiempo (`[MM:SS]` o `[HH:MM:SS]`).
* **Autolimpieza de Almacenamiento:** Elimina archivos temporales inmediatamente tras completar o cancelar una transcripción, además de ejecutar un *garbage collector* cada hora para archivos huérfanos de más de 24 horas.

---

## 🔄 Arquitectura y Flujo de Trabajo

```text
[Cliente] ──(1. POST /upload)──▶ [Multer] ──▶ Guarda en ./uploads/
[Cliente] ──(2. POST /transcribe)──▶ [Cola GPU (#enqueue)]
                                            │
                        ┌───────────────────┴───────────────────┐
                        ▼ (Modo Local)                          ▼ (Modo FastAPI)
             [Subproceso Python WhisperX]            [HTTP POST a SPARK_WHISPER_URL]
                        │                                       │
                        └───────────────────┬───────────────────┘
                                            ▼
                           [Formateo de Diálogo por Hablante]
                                            │
                                            ▼
                        [Respuesta JSON + Borrado de Archivo]
```

---

## ⚙️ Requisitos y Variables de Entorno

### Dependencias de Node.js
* `multer` (gestión de subida de archivos `multipart/form-data`).
* Node.js **v20+** (requerido para `fetch`, `FormData`, `Blob` y `AbortSignal.any` nativos).

### Variables de Entorno (`.env`)

| Variable | Obligatoria | Descripción | Ejemplo |
| :--- | :---: | :--- | :--- |
| `TRANSCRIPTION_MODE` | No | Define el motor de ejecución. Si es `'FastAPI'`, usa el endpoint remoto; de lo contrario, ejecuta el script local en Python. | `FastAPI` o `Local` |
| `HF_TOKEN` | Si `Local` | Token de acceso de **Hugging Face** heredado por `transcribe.py` (`process.env`) para ejecutar los modelos de diarización (`pyannote.audio`). | `hf_aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `SPARK_WHISPER_URL` | Si `FastAPI` | URL completa del endpoint de transcripción en el contenedor FastAPI. | `http://localhost:8000/transcribe` |
| `SPARK_API_KEY` | Si `FastAPI` | Clave de autenticación enviada en la cabecera `X-API-Key`. | `sk-12345abcde...` |


### Rutas Estáticas Internas (Modo Local)
* **Directorio temporal:** `./uploads`
* **Entorno virtual Python:** `./.venv/bin/python`
* **Script de transcripción:** `python/transcribe.py`

---

## 🚀 Ciclo de Vida e Inicialización

Al importar la clase por primera vez, se ejecutan dos bloques `static { ... }` en orden secuencial:

1. **Verificación de directorio:** Comprueba si existe `./uploads`; si no existe, lo crea de forma recursiva.
2. **Limpieza inicial y programada:** Ejecuta `#cleanOldUploads(24)` al arrancar y programa un intervalo cada **60 minutos** (`.unref()` para no bloquear el cierre de Node.js) que elimina archivos con más de 24 horas de antigüedad.

---

## 🔌 Endpoints de la API

Todos los métodos públicos están enlazados (`bind`) en el `constructor` para ser usados directamente como *handlers* de Express.

### 1. Subir archivo de audio (`uploadAudioFile`)

Valida y almacena el archivo de audio en disco.

* **Campo Form-Data:** `audioFile`
* **Formatos permitidos:** `.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`, `.flac`, `.aac`, `.mp4` (o cualquier MIME `audio/*`).
* **Tamaño máximo:** `100 MB`.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "message": "Audio uploaded successfully",
    "filename": "1715000000000-123456789.mp3"
  }
  ```

---

### 2. Transcribir audio (`transcribe`)

Encola el archivo previamente subido, ejecuta WhisperX y devuelve el diálogo formateado junto con el resultado crudo.

* **Body (`application/json`):**
  ```json
  {
    "filename": "1715000000000-123456789.mp3"
  }
  ```
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "transcription": "[00:00] SPEAKER_00 : Hola, ¿cómo estás?\n[00:04] SPEAKER_01 : Todo bien, gracias.\n",
    "raw": {
      "segments": [ ... ]
    }
  }
  ```

---

### 3. Consultar estado (`getStatus`)

Indica qué archivo se está procesando actualmente en la GPU.

* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "activeFile": "1715000000000-123456789.mp3"
  }
  ```
  *(Devuelve `null` si la GPU está libre).*

---

### 4. Cancelar transcripción (`abortTranscription`)

Cancela una tarea en cola o detiene inmediatamente una transcripción en curso y elimina el archivo de audio.

* **Body (`application/json`):**
  ```json
  {
    "filename": "1715000000000-123456789.mp3"
  }
  ```
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Transcription aborted."
  }
  ```

---

## ⚙️ Modos de Ejecución

### Modo Local (Por defecto)
* Lanza un subproceso con `child_process.spawn` ejecutando `./.venv/bin/python python/transcribe.py <ruta_audio>`.
* Fuerza `PYTHONIOENCODING=utf8` para evitar problemas de codificación con tildes o caracteres especiales.
* Extrae el bloque JSON de la salida estándar (`stdout`) ignorando posibles *logs* previos o posteriores de PyTorch/WhisperX.

### Modo FastAPI (`TRANSCRIPTION_MODE=FastAPI`)
* Envía el archivo mediante `fetch` y `FormData` nativo a `SPARK_WHISPER_URL`.
* **Timeout:** 5 minutos (`300000 ms`).
* **Tolerancia a fallos:** Si ocurre un error de red (`EPIPE`, `ECONNREFUSED`, `ECONNRESET`), reintenta automáticamente hasta **3 veces** con una espera de **5 segundos** entre intentos.

---

## 🚨 Gestión de Errores y Códigos HTTP

| Código HTTP | Significado | Causa habitual |
| :---: | :--- | :--- |
| **`400`** | Bad Request | No se envió archivo, formato no válido, archivo >100 MB o falta `filename` en el body. |
| **`404`** | Not Found | El archivo no existe en `./uploads` o no hay ningún trabajo activo/encolado con ese nombre. |
| **`499`** | Client Closed Request | La transcripción fue cancelada por el usuario (`/abort`) o superó el tiempo límite. |
| **`500`** | Internal Server Error | Error en el script de Python, salida JSON inválida o fallo inesperado. |
| **`503`** | Service Unavailable | El contenedor FastAPI no responde tras agotar los 3 reintentos (`retryable: true`). |

---

## 💻 Ejemplo de Integración con Express

```javascript
const express = require('express');
const ApiAudioScribeController = require('./controllers/ApiAudioScribeController');

const app = express();
app.use(express.json());

const audioController = new ApiAudioScribeController();

app.get('/api/audio/status', audioController.getStatus);
app.post('/api/audio/upload', audioController.uploadAudioFile);
app.post('/api/audio/transcribe', audioController.transcribe);
app.post('/api/audio/abort', audioController.abortTranscription);

app.listen(3000, () => {
    console.log('Servidor escuchando en http://localhost:3000');
});
```
## 📊 Diagramas de Secuencia

### 1. Flujo Completo: Subida y Transcripción

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant API as ApiAudioScribeController
    participant Disco as ./uploads/
    participant Cola as Cola GPU (#queue)
    participant Motor as WhisperX (Python / FastAPI)

    Cliente->>API: POST /api/audio/upload (audioFile)
    API->>Disco: Guarda archivo con nombre único
    API-->>Cliente: 200 OK { filename: "17150000-audio.mp3" }

    Cliente->>API: POST /api/audio/transcribe { filename }
    API->>Disco: Verifica que el archivo existe
    API->>Cola: Encola tarea (#enqueue)
    activate Cola
    Cola->>Motor: Ejecuta transcripción (spawn o fetch)
    activate Motor
    Motor-->>Cola: Devuelve JSON con segmentos y hablantes
    deactivate Motor
    Cola-->>API: Libera GPU (#activeFile = null)
    deactivate Cola

    API->>API: Formatea diálogo por hablante
    API->>Disco: Elimina archivo temporal (finally)
    API-->>Cliente: 200 OK { success: true, transcription, raw }
```

### 2. Flujo de Cancelación (`abortTranscription`)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant API as ApiAudioScribeController
    participant Motor as Proceso Activo (Python / Fetch)
    participant Disco as ./uploads/

    Note over Cliente,Motor: La transcripción está en curso o en cola
    Cliente->>API: POST /api/audio/abort { filename }
    API->>API: Marca job.aborted = true
    API->>Motor: Envía SIGKILL / AbortController.abort()
    Motor--xAPI: Interrumpe ejecución (Error: ABORTED)
    API->>Disco: Elimina archivo temporal
    API-->>Cliente: 200 OK { success: true, message: "Transcription aborted." }
    API-->>Cliente: (Petición /transcribe original) 499 Client Closed Request
```

---

## 🧪 Ejemplos de Peticiones con `curl`

### 1. Subir un archivo de audio
```bash
curl -X POST http://localhost:3000/api/audio/upload \
  -F "audioFile=@/ruta/a/tu/grabacion.mp3"
```

### 2. Iniciar la transcripción
*(Sustituye el `filename` por el que devolvió el paso anterior)*
```bash
curl -X POST http://localhost:3000/api/audio/transcribe \
  -H "Content-Type: application/json" \
  -d '{"filename": "1715000000000-123456789.mp3"}'
```

### 3. Consultar el estado actual de la GPU
```bash
curl -X GET http://localhost:3000/api/audio/status
```

### 4. Cancelar una transcripción en curso o en cola
```bash
curl -X POST http://localhost:3000/api/audio/abort \
  -H "Content-Type: application/json" \
  -d '{"filename": "1715000000000-123456789.mp3"}'
```
