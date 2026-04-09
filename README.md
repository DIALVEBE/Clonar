# Clonación de Voz con XTTS v2

Generador de audio con clonación de voz utilizando inteligencia artificial. Este proyecto utiliza el modelo XTTS v2 de Coqui para clonar voces en español.

## 🚀 Requisitos Previos

- **Python 3.10.x** (obligatorio)
- pip (gestor de paquetes de Python)

## 📋 Instalación

### 1. Clonar el repositorio

```bash
git clone <tu-repositorio-url>
cd clonar
```

### 2. Crear el entorno virtual

```bash
py -3.10 -m venv venv
```

### 3. Activar el entorno virtual

**En Windows:**

```bash
venv\Scripts\activate
```

**En macOS/Linux:**

```bash
source venv/bin/activate
```

### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

## 📦 Dependencias

El proyecto utiliza las siguientes librerías:

| Dependencia  | Versión  |
| ------------ | -------- |
| TTS          | (última) |
| torch        | 2.1.2    |
| soundfile    | (última) |
| transformers | 4.36.2   |
| torchaudio   | 2.1.2    |

> **Nota:** TTS, soundfile y algunas otras dependencias instalarán automáticamente sus versiones compatibles.

## 💬 Uso

1. Prepara un archivo de audio `.wav` con tu voz (5-15 segundos, limpio y sin ruido)
2. Coloca el archivo como `mi_voz.wav` en la carpeta principal del proyecto
3. Abre el notebook `clonar.ipynb` y ejecuta las celdas
4. El audio clonado se guardará como `voz_clonada.wav`

### Archivo de Jupyter Notebook

- **clonar.ipynb** - Contiene el flujo completo para generar audio con voz clonada

## ⚙️ Configuración

### Variables importantes en el notebook:

- `speaker_wav` - Ruta del archivo de audio de referencia (tu voz)
- `text` - Texto a generar en español
- `language` - Idioma (configurado en "es" para español)
- `file_path` - Ruta de salida del audio generado

## 🖥️ Hardware Recomendado

- **GPU NVIDIA** (CUDA compatible) para mejor rendimiento
- **CPU** también soportada, pero más lenta

El script detecta automáticamente if hay GPU disponible.

## 📝 Notas Importantes

- ⚠️ El primer uso descargará el modelo XTTS v2 (puede tardar varios minutos)
- 🎤 Usa un audio de referencia limpio sin ruido de fondo
- 🌍 El modelo está optimizado para español
- 💾 Asegúrate de tener suficiente espacio en disco para el modelo (~1-2GB)

## .gitignore

El repositorio incluye un `.gitignore` que excluye:

- Entorno virtual (`venv/`)
- Archivos de caché de Python
- Archivos de audio generados
- Sistema operativo y archivos de IDE

## 🐛 Solución de Problemas

### Error de CUDA/GPU

Si recives errores relacionados con CUDA:

```python
# El script usa automáticamente CPU si CUDA no está disponible
device = "cuda" if torch.cuda.is_available() else "cpu"
```

### El modelo no se descarga

Asegúrate de tener:

- Conexión a internet estable
- ~2 GB de espacio en disco libre
- Permisos de escritura en la carpeta del proyecto

## 📄 Licencia

[Especifica la licencia aquí]

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

**Creado con ❤️ para clonación de voz con IA**
