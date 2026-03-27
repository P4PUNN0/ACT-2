# 📂 File Organizer Automator

**File Organizer Automator** es un script de Python diseñado para la **limpieza inteligente de directorios**. Clasifica archivos automáticamente según su extensión y los organiza en subdirectorios específicos, ideal para mantener tus carpetas de descargas o de trabajo impecables.

-------

## ✨ Características

* **Organización por Categorías:** Clasifica imágenes, documentos, videos y archivos comprimidos.
* **Gestión Inteligente:** Crea las subcarpetas de destino automáticamente si no existen.
* **Seguridad:** Ignora carpetas existentes para evitar bucles o errores de movimiento.
* **Feedback Visual:** Notificaciones en consola con iconos para monitorear el progreso.

-------

## 🛠️ Requisitos

* **Python 3.x**
* **Librerías estándar:** `os`, `shutil` (no requieren instalación adicional).

-------

## 🚀 Configuración y Uso

### 1. Definir la ruta
Abre el archivo `app.py` y edita la variable `directorio_a_organizar` con la ruta de la carpeta que deseas limpiar:

```python
# Ejemplo de configuración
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