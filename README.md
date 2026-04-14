# Análisis Forense de Imagen E01 con Autopsy

## Descripción
Laboratorio de análisis forense digital realizado sobre una imagen de evidencia en formato `.E01` utilizando Autopsy.

El objetivo fue identificar la estructura del medio analizado, determinar la causa de la ausencia de un sistema de archivos montable y recuperar evidencia mediante técnicas de file carving.

---

## Herramientas Utilizadas
- Autopsy
- PhotoRec Carver (Ingest Module)

---

## Evidencia Analizada
- **Archivo:** `VHD03.E01`
- **Formato:** EnCase Evidence File
- **Tamaño:** ~52 MB

---

## Metodología

### 1. Importación de Evidencia
La imagen fue cargada en Autopsy como **Disk Image / VM File**.

Evidencia:

![autopsy import](./images/autopsy-import.png)

### 2. Análisis Inicial
Durante el procesamiento inicial se observó que:

- No existían particiones válidas detectables.
- No fue posible montar un sistema de archivos.
- La imagen fue interpretada como **Unallocated Blocks**.

Evidencia:

![hex-analysis](./images/hex-analysis.png)

### 3. Análisis Hexadecimal
Se identificaron cadenas asociadas al Master Boot Record (MBR):

- `Invalid partition table`
- `Error loading operating system`
- `Missing operating system`

Esto sugiere corrupción o eliminación de la tabla de particiones.

Evidencia:

![photorec-results](./images/photorec-results.png)

### 4. File Carving
Se ejecutó **PhotoRec Carver** sobre el espacio no asignado para recuperación basada en firmas.

---

## Hallazgos

### Archivo Recuperado
| Archivo | Tipo | Tamaño |
|---------|------|--------|
| `f0008193.jpg` | Imagen JPEG | ~470 KB |

---

## Evidencia Recuperada

![Imagen Recuperada](./images/f0008193.jpg)

---

## Conclusiones

- La imagen contenía un MBR funcional pero sin tabla de particiones válida.
- No existía sistema de archivos montable.
- Fue posible recuperar evidencia desde espacio no asignado mediante file carving.
- El laboratorio demuestra recuperación de artefactos desde medios dañados/corruptos.

---

## Competencias Aplicadas
- Análisis de imágenes forenses `.E01`
- Interpretación de MBR / estructuras de arranque
- Análisis hexadecimal
- File Carving
- Recuperación de evidencia digital

---

## Autor
Carlos Pinto