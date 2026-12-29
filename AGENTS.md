# AGENTS.md — pythonauto

> 📜 **Primero lee [`REGLAS_ECOSISTEMA.md`](REGLAS_ECOSISTEMA.md)**: reglas obligatorias de TODOS los proyectos de Johan (gitflow, pruebas antes de subir, puertos libres antes de arrancar, multitenant, bots que no pierden chats, secretos). Lo de abajo es propio de este proyecto.

## Propio de este proyecto

**Qué es:** scripts sueltos de Python para tareas del PC de Johan. Hoy solo hay uno.

**Estructura**

| Archivo | Qué hace |
|---|---|
| `compresorima.py` | Comprime las imágenes `.jpg`, `.jpeg` y `.png` de la carpeta Descargas |

**Stack:** Python 3 y Pillow (`pip install pillow`).

**Cómo correrlo:** `python compresorima.py`

**Cuidado:** el script **borra la imagen original** después de crear la copia `compressed_...`, y la ruta de Descargas
está fija en el código. No correrlo sin que Johan lo pida.

**Pruebas:** no hay. Un cambio de comportamiento trae la suya. **Puertos:** ninguno.
