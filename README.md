## Organizador de Archivos Automático

Script Python que permite organizar archivos en carpetas según su tipo de de categoria.   

### Características
- Organiza archivos automáticamente por categoría (Imágenes, Documentos, Videos, Comprimidos)
- Crea subcarpetas automáticamente si no existen
- Ignora carpetas existentes durante el proceso
- Proporciona feedback visual del proceso de transferencia

### Uso
```python
python app.py
```

### Configuración
Modifica la variable `directorio_a_organizar` para especificar la ruta a procesar:
```python
directorio_a_organizar = "automatizacion02-gh-pages/assets"
```

### Categorías Soportadas
- **Imágenes**: `.jpg`, `.jpeg`, `.png`, `.gif`
- **Documentos**: `.pdf`, `.docx`, `.txt`, `.xlsx`
- **Videos**: `.mp4`, `.mkv`, `.mov`
- **Comprimidos**: `.zip`, `.rar`
