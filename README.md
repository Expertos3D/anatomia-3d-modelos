# Modelos anatómicos 3D para imprimir — datos del generador de EXPERTOS3D

Mallas de 30 estructuras anatómicas humanas preparadas para la impresión 3D. Las usa el generador web de EXPERTOS3D: https://expertos3d.com/aplicaciones/anatomia-3d

## Origen y licencia

Los modelos derivan de **BodyParts3D, © The Database Center for Life Science**, con licencia [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Fuente: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/ (archivo `partof_BP3D_4.0_obj_99.zip`).

Cambios respecto al original, hechos por EXPERTOS3D:
- selección de 30 estructuras y, en las de varias partes, separación por pieza (`*.partes.bin`, se unen en el navegador);
- suavizado por subdivisión de las mallas con pocos triángulos;
- centrado en X/Y y apoyo en z = 0 (milímetros);
- en el cráneo se dejan solo los huesos (sin ojos, glándulas lagrimales, hioides ni mandíbula);
- reparación de un segmento del hígado (FJ2820) con pares de triángulos de volumen nulo.

Estos archivos se publican con la misma licencia CC BY 4.0. Si los usas, cita: «BodyParts3D, © The Database Center for Life Science, CC BY 4.0; adaptado por EXPERTOS3D».

Uso educativo. No sirven para diagnóstico ni para planificación quirúrgica.

## Formato

- `catalogo.json` — grupos y estructuras (slug, nombre en español y latín, id FMA, medidas en mm).
- `<slug>.bin` — malla cerrada: uint32 nº de vértices, uint32 nº de triángulos, float32 vértices (x, y, z), uint32 índices; little-endian.
- `<slug>.partes.bin` — uint32 nº de piezas y, por pieza, el mismo bloque que `.bin`.

---

*English:* triangle meshes of 30 human anatomical structures for 3D printing, derived from BodyParts3D (© DBCLS, CC BY 4.0) and adapted by EXPERTOS3D. Released under CC BY 4.0. For education only, not for diagnosis.
