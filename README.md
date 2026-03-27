#  File Organizer Automator

Este es un script de Python diseñado para la **automatización de la limpieza de carpetas**. Clasifica archivos de forma inteligente según su extensión y los organiza en subdirectorios específicos, ideal para mantener tus carpetas de trabajo o descargas impecables.

---

## Características

* **Organización por Categorías:** Clasifica imágenes, documentos, videos y comprimidos.
* **Gestión Automática:** Crea las subcarpetas de destino si no existen.
* **Filtro de Directorios:** Ignora carpetas existentes para evitar errores de movimiento.
* **Feedback Visual:** Notificaciones en consola con iconos para saber qué archivos fueron procesados.

##  Requisitos

* **Python 3.x**
* Librerías estándar: `os`, `shutil` (incluidas en la instalación base de Python).

## Configuración y Uso

1. **Definir la ruta:** Edita la variable `directorio_a_organizar` en el código con la ruta que deseas limpiar:
   ```python
   directorio_a_organizar = "automatizacion02-gh-pages/assets"

### Categorías Soportadas
- **Imágenes**: `.jpg`, `.jpeg`, `.png`, `.gif`
- **Documentos**: `.pdf`, `.docx`, `.txt`, `.xlsx`
- **Videos**: `.mp4`, `.mkv`, `.mov`
- **Comprimidos**: `.zip`, `.rar`

## Ejecutar script 

``` bash 
python app.py
```
## Ejemplo de lo que saldria en terminal
```bash
- 🤠 transferido: foto_perfil.png -> Imagenes/
- 🤠 transferido: reporte_mensual.pdf -> Documentos/
- 🤠 transferido: lacumbiadelmarcianoxd.mp4 -> Videos/
- ℹ️ Saltado (sin categoría): archivo_desconocido.xyz

¡Automatización terminada!
```
- Esto depende de que archivos se metan dentro de la carpeta assets, al meter arhivos ahi se tiene que volver a ejecutar: 
``` bash 
python app.py
```
- Con eso ya se crean automaticamnete las carpetas si existen archivos de la categoria.