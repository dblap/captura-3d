# Captura 3D del robot (teléfono + laptop)

Flujo: el teléfono toma las fotos y la laptop reconstruye el modelo con Meshroom o COLMAP.

## 1. Subir la app a GitHub Pages

La cámara del navegador exige HTTPS. La forma más simple es GitHub Pages:

1. Crea un repositorio, por ejemplo `captura-3d`.
2. Sube `index.html`.
3. Settings > Pages > Deploy from a branch: `main` / `root`.
4. Abre en Chrome del teléfono `https://<tu-usuario>.github.io/captura-3d/`.
5. Acepta el permiso de cámara.

Si la abres como archivo local (`file://`), la cámara no funcionará.

## 2. Cómo tomar las fotos

- Luz difusa; sin flash directo; fondo liso.
- Robot quieto; gira el robot, no la cámara, 15° entre fotos.
- Serie 360°: botón "Serie 360° (24)"; cada 3 s toma una foto.
- Repite la serie a dos alturas (por ejemplo, a la altura del chasis y un poco más arriba).
- Toma aparte fotos del interior (tapa abierta), de la placa, de las ruedas y del paro.
- Pon una regla o un objeto de medida conocida en una foto para la escala.
- Las fotos se guardan en Descargas; con "Descargar todas" Chrome puede pedir permiso para
  varias descargas.

## 3. Reconstruir en la laptop

Con la RTX 1650: **Meshroom** (gratis, interfaz gráfica). Ver `Guia_Meshroom_COLMAP.md`.

## 4. Qué obtienes

Una malla 3D con textura (OBJ/PLY/GLB). No es un CAD paramétrico: para el modelo de
diseño mecánico se usa como referencia y se modela en FreeCAD/Fusion/AutoCAD con las
medidas de `07_Preparacion_Miercoles/18_Medidas_Robot.md`.
