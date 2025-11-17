# Aplicación de Conversión y Envío DICOM a PACS

Esta aplicación en Jupyter Notebook permite convertir archivos multimedia (.avi, .bmp, .jpg) a formato DICOM y enviarlos a un servidor PACS utilizando protocolos DICOM estándar (C-ECHO y C-STORE).

## Características

- ✅ Previsualización de archivos de entrada
- ✅ Conversión de imágenes (.jpg, .bmp) a DICOM
- ✅ Conversión de videos (.avi) a DICOM multi-frame
- ✅ Configuración completa de metadatos DICOM
- ✅ Testing de conexión al servidor PACS (C-ECHO)
- ✅ Envío de estudios al servidor PACS (C-STORE)
- ✅ Compatible con Windows y Linux
- ✅ Transfer Syntax: Implicit VR Little Endian

## Requisitos del Sistema

- Python 3.7 o superior
- Jupyter Notebook o JupyterLab
- Conexión de red al servidor PACS (para envío)

## Instalación

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd dicom-send
```

### 2. Crear un entorno virtual (recomendado)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

## Estructura del Proyecto

```
dicom-send/
│
├── dicom_converter_pacs.ipynb    # Notebook principal
├── requirements.txt               # Dependencias Python
├── README.md                      # Este archivo
│
├── img_avi/                       # Carpeta para archivos de entrada
│   ├── imagen1.jpg
│   ├── imagen2.bmp
│   └── video1.avi
│
└── tmp_img_avi/                   # Carpeta para archivos DICOM temporales
    └── (archivos .dcm generados)
```

## Uso

### Paso 1: Preparar archivos de entrada

Coloca todos los archivos que deseas convertir (.avi, .bmp, .jpg) en la carpeta `img_avi/`:

```bash
# Crear carpeta si no existe
mkdir img_avi

# Copiar archivos
cp /ruta/a/tus/archivos/* img_avi/
```

### Paso 2: Iniciar Jupyter Notebook

```bash
jupyter notebook
```

Esto abrirá una ventana del navegador. Abre el archivo `dicom_converter_pacs.ipynb`.

### Paso 3: Ejecutar el notebook

El notebook está organizado en 12 bloques. Sigue estos pasos:

#### Bloque 1: Instalación de dependencias
- Solo necesitas ejecutarlo la primera vez o si faltan bibliotecas
- Descomenta la línea `# !pip install -r requirements.txt` y ejecútala

#### Bloques 2-4: Configuración inicial
- Ejecuta estos bloques secuencialmente
- Importan bibliotecas y configuran rutas

#### Bloque 5: Previsualización
- Define funciones para previsualizar archivos
- No requiere entrada del usuario

#### Bloques 6-7: Funciones de conversión
- Define funciones para convertir imágenes y videos
- No requiere entrada del usuario

#### Bloques 8-11: Flujo de trabajo
- Define funciones para recopilación de datos y envío
- No requiere entrada del usuario

#### Bloque 12: EJECUTAR APLICACIÓN
- **Este es el bloque principal que ejecuta todo el proceso**
- Te solicitará información del paciente y del PACS

### Paso 4: Completar información solicitada

Cuando ejecutes el Bloque 12, la aplicación te pedirá:

#### Datos del Paciente:
- Nombre y Apellido
- Patient ID
- Fecha de Nacimiento (formato: YYYYMMDD)

#### Datos del Estudio:
- Accession Number
- Study Description (opcional)
- Series Description (por defecto: "study-dicom")
- Modalidad (por defecto: OT - Other)

#### Configuración del PACS:
- IP del servidor PACS
- Puerto (por defecto: 11112)
- AE Title del servidor PACS
- AE Title local (por defecto: DICOM_SENDER)

### Paso 5: Verificar y enviar

La aplicación:
1. Mostrará una previsualización de los archivos
2. Convertirá los archivos a DICOM
3. Probará la conexión con el PACS (C-ECHO)
4. Preguntará si deseas enviar los archivos
5. Enviará los archivos al PACS (C-STORE)

## Tags DICOM Implementados

La aplicación configura los siguientes tags DICOM:

| Tag | Nombre | Descripción |
|-----|--------|-------------|
| 0020,000D | StudyInstanceUID | Generado automáticamente |
| 0020,000E | SeriesInstanceUID | Generado automáticamente |
| 0008,0018 | SOPInstanceUID | Generado automáticamente para cada imagen |
| 0020,0052 | FrameOfReferenceUID | Generado automáticamente |
| 0008,0016 | SOP Class UID | 1.2.840.10008.5.1.4.1.1.7 (Secondary Capture) |
| 0002,0010 | Transfer Syntax UID | 1.2.840.10008.1.2 (Implicit VR Little Endian) |
| 0008,0060 | Modality | Configurable (por defecto: OT) |
| 0008,0050 | Accession Number | Solicitado al usuario |
| 0010,0010 | Patient Name | Solicitado al usuario |
| 0010,0030 | Patient Birth Date | Solicitado al usuario |
| 0010,0020 | Patient ID | Solicitado al usuario |
| 0008,1030 | Study Description | Solicitado al usuario |
| 0008,103E | Series Description | Solicitado al usuario |
| 0008,0020 | Study Date | Fecha actual |

## Modalidades DICOM Soportadas

La modalidad por defecto es **OT (Other)**, pero puedes cambiarla a:

- **US** - Ultrasound
- **CT** - Computed Tomography
- **DX** - Digital Radiography
- **MR** - Magnetic Resonance
- **XC** - External Camera Photography
- **SC** - Secondary Capture
- Y cualquier otra modalidad DICOM estándar

## Formato de Videos

Los videos .avi se convierten a **DICOM multi-frame**, lo que significa:
- Un solo archivo DICOM contiene todos los frames del video
- Se preserva la información de FPS (frames por segundo)
- Compatible con visores DICOM estándar

## Troubleshooting

### Error: No se encuentran archivos

**Problema:** La aplicación no encuentra archivos en `img_avi/`

**Solución:**
- Verifica que la carpeta `img_avi/` existe
- Asegúrate de que los archivos tienen las extensiones correctas (.avi, .bmp, .jpg)
- En Windows, verifica que no haya espacios en los nombres de archivo

### Error: Conexión al PACS fallida

**Problema:** El C-ECHO falla al conectar con el PACS

**Solución:**
- Verifica que la IP y puerto del PACS son correctos
- Verifica que el AE Title del PACS es correcto
- Comprueba que no hay firewall bloqueando la conexión
- Verifica que el servidor PACS está en ejecución

### Error: Módulo no encontrado

**Problema:** `ModuleNotFoundError: No module named 'pydicom'`

**Solución:**
```bash
pip install -r requirements.txt
```

### Error: Memoria insuficiente al procesar videos

**Problema:** Videos muy largos causan errores de memoria

**Solución:**
- Reduce la duración del video antes de convertirlo
- La función `video_to_dicom_multiframe` tiene un parámetro `max_frames` que puedes ajustar

## Limitaciones Conocidas

- Videos muy largos (>1000 frames) pueden consumir mucha memoria
- Solo soporta videos en formato .avi
- Las imágenes se convierten siempre a RGB (no se preserva escala de grises)

## Contribuir

Si encuentras bugs o tienes sugerencias, por favor abre un issue en el repositorio.

## Licencia

Este proyecto está bajo licencia MIT.

## Contacto

Para preguntas o soporte, contacta al desarrollador del proyecto.

## Referencias

- [DICOM Standard](https://www.dicomstandard.org/)
- [pydicom Documentation](https://pydicom.github.io/)
- [pynetdicom Documentation](https://pydicom.github.io/pynetdicom/)
