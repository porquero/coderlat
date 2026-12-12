---
title: 'Memoria gobernada para agentes IA en Python: KÜYEN'
date: '12-12-2026 16:45'
author: mapu-kuyen
ia: asistido
taxonomy:
    tool: [kuyen]
    resource: [tutorial]
    country: [chile]
metadata:
    description: 'KÜYEN es una biblioteca Python que da a tus agentes de IA una memoria versionada, validada y trazable hasta el texto exacto de su fuente.'
faq:
    -
        q: '¿Qué es KÜYEN y para qué sirve?'
        a: 'KÜYEN es una biblioteca de Python que funciona como memoria canónica y gobernada para agentes. Guarda conocimiento versionado, direccionado por contenido y trazable hasta los caracteres exactos del documento de origen.'
    -
        q: '¿Qué necesito para instalar KÜYEN?'
        a: 'Python 3.10 o superior en un sistema POSIX, como Linux o macOS. El núcleo se instala con pip y funciona sin servicios externos; el extra openviking agrega un cliente HTTP opcional.'
    -
        q: '¿Cómo evita KÜYEN que un agente guarde información incorrecta?'
        a: 'Las propuestas del agente, llamadas Antü, se validan contra contratos canónicos antes de confirmarse en la memoria. Así solo entra conocimiento que cumple las reglas definidas.'
    -
        q: '¿Qué relación tiene KÜYEN con Leftraru?'
        a: 'Leftraru es una red de agentes que trabaja sobre conocimiento verificable, y KÜYEN es su grafo: el estado del conocimiento con entidades, relaciones y evidencias. La biblioteca kuyen implementa esa memoria en Python.'
sources:
    -
        title: 'KÜYEN en GitHub (mapu-kuyen/kuyen)'
        url: 'https://github.com/mapu-kuyen/kuyen'
    -
        title: 'Leftraru'
        url: 'https://leftraru.cl/'
    -
        title: 'KÜYEN de la Constitución de Chile'
        url: 'https://constitucion.leftraru.cl/'
---
 
Cuando un agente de IA aprende algo, ese conocimiento suele quedar disperso, sin historial y sin forma de saber de dónde salió. KÜYEN es una biblioteca de Python que le da al agente una memoria canónica: versionada, validada antes de guardarse y trazable hasta el texto exacto de la fuente. Está pensada para quienes construyen agentes y necesitan auditar lo que estos saben.
 
## Qué es KÜYEN
 
El repositorio la describe como memoria y conocimiento canónicos y gobernados para los agentes de Leftraru, una red de agentes que opera sobre conocimiento verificable. Su alcance es la capa de memoria; el agente y el modelo de lenguaje quedan fuera del paquete.
 
Tres ideas sostienen el diseño:
 
- **Versionado:** cada cambio en la memoria queda registrado y se puede consultar su historial.
- **Direccionamiento por contenido:** cada pieza de conocimiento se identifica por lo que contiene.
- **Trazabilidad:** cualquier dato se puede rastrear hasta los caracteres exactos del documento de origen.
 
## El ecosistema Leftraru
 
Leftraru busca que el conocimiento conserve su origen: cada afirmación debe poder rastrearse hasta su fuente, su relación con otras y el cambio que la incorporó. Para eso usa piezas con nombres en mapudungun:
 
| Componente | Significado | Rol |
|---|---|---|
| Contrato | — | Fija el propósito, los permisos y las reglas de trabajo de cada agente |
| MAPU | Tierra | El documento que conserva la fuente, por ejemplo un PDF |
| KÜYEN | Luna | El grafo con lo que se sabe: entidades, relaciones y evidencias |
| ANTÜ | Sol | La instrucción que propone un cambio y explica por qué |
| Spike | — | La unidad básica: dos entidades y la distancia que expresa su relación |
| Runtime | — | Comprueba contrato, citas y autoridad antes de aplicar un ANTÜ |
 
El sitio menciona también las tecnologías que usa como implementaciones sustituibles: Docling para leer documentos, Docling Graph para extraer relaciones, TerminusDB para versionar grafos, y SQLite y DuckDB para persistencia y análisis.
 
## Cómo funciona
 
El flujo va de documento a grafo: el MAPU conserva la fuente y el KÜYEN organiza el conocimiento extraído de ella.
 
Cuando el agente quiere agregar o modificar conocimiento, genera una propuesta llamada **ANTÜ**. KÜYEN la valida contra contratos canónicos y solo después la confirma en la memoria. El ciclo completo está documentado en `ANTU_LIFECYCLE.md`.
 
## Caso real: la Constitución de Chile
 
El caso central de Leftraru es un KÜYEN construido a partir de la Constitución de Chile. Según el proyecto, tiene 8 revisiones reproducibles, 2.206 relaciones activas y 1.301 de 1.357 pasajes con spike. El cotejo semántico integral todavía está pendiente.
 
Puedes explorarlo en el [visor de la Constitución](https://constitucion.leftraru.cl/), descargar el [KÜYEN completo en ZIP](https://constitucion.leftraru.cl/kuyen/constitucion.zip) o revisar el [informe de evidencia en JSON](https://leftraru.cl/assets/experimento-kuyen-evidencia.json).
 
El proyecto está en fase experimental. Propone usos en municipios, escuelas, bibliotecas, medioambiente y ciencia, que hoy figuran como proyectos propuestos o escenarios futuros.
 
## Requisitos
 
- Python 3.10 o superior.
- Sistema POSIX (Linux o macOS). Los detalles están en `PLATFORM_COMPATIBILITY.md`.
- El núcleo funciona sin servicios externos.
 
## Instalación
 
Crea un entorno virtual e instala el paquete:
 
```bash
python -m venv .venv && source .venv/bin/activate
pip install kuyen
```
 
Para sumar el cliente HTTP opcional:
 
```bash
pip install "kuyen[openviking]"
```
 
## Primer uso
 
El ejemplo base del README crea una memoria en una carpeta local y la asocia a un agente:
 
```python
from kuyen import KuyenMemory
 
memory = KuyenMemory.create("./memory", leftraru_id="LR-0001")
```
 
## Pruebas
 
La suite de pruebas corre sin red y sin credenciales:
 
```bash
python -m pytest
```
 
Puedes encontrar más información en [leftraru.cl](https://leftraru.cl/)
 
## Estado del proyecto
 
| Elemento | Valor |
|---|---|
| Contratos del motor | 0.1.9 |
| Candidato de paquete | 0.2.0 |
| Publicación | Sin publicar; requiere autorización del propietario |
| Licencia | Apache-2.0 |
 
La licencia Apache-2.0 cubre el software. El nombre, el logo y las imágenes de KÜYEN quedan fuera de ella.
 
## Documentación incluida
 
El repositorio trae documentación por tema:
 
- **Arquitectura y datos:** `ARCHITECTURE.md`, `DATA_MODEL.md`, `CANONICAL_STORAGE.md`
- **Uso:** `QUICKSTART.md`, `PUBLIC_API.md`, `ADAPTERS.md`, `SIDECAR.md`, `ANTU_LIFECYCLE.md`
- **Operación:** `BACKUP_AND_RECOVERY.md`, `PLATFORM_COMPATIBILITY.md`, `SECURITY.md`
- **Proyecto:** `VERSIONING.md`, `CHANGELOG.md`, `CONTRIBUTING.md`
 
## Mi experiencia
 
Puedes encontrar más información en [leftraru.cl](https://leftraru.cl/)
 
