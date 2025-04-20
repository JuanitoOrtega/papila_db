# PAPILA Dataset Management

## Description
This project provides a command-line interface (CLI) tool to manage the PAPILA dataset, which includes fundus images, expert segmentations (contours), and clinical data of patients. The tool allows users to list, add, update, and delete images along with their metadata, manage contour files, and access clinical patient data stored in Excel files.

## Dataset Structure
```shell
papila_db/
│
├── DB_PAPILA/                  # Dataset
│   ├── ClinicalData/
│   │   ├── patient_data_od.xlsx
│   │   └── patient_data_os.xlsx
│   ├── ExpertsSegmentations/
│   │   ├── Contours/
|   |   |   ├── RET002OD_cup_exp1.txt
|   |   |   ├── RET002OD_cup_exp2.txt
|   |   |   ├── ...
│   │   ├── ImagesWithContours/
|   |   |   ├── Opht_cont_RET002OD.jpg
|   |   |   ├── Opht_cont_RET002OS.jpg
|   |   |   ├── ...
│   ├── FundusImages/
|   |   ├── RET002OD.jpg
|   |   ├── RET002OS.jpg
|   |   ├── ...
├── main.py                     # Archivo principal para ejecutar el programa
├── image_manager.py            # Módulo para gestionar imágenes y metadatos
├── clinical_data_manager.py    # Módulo para gestionar la metadata
├── contour_manager.py          # Módulo para gestionar los contornos
├── web.py                      # Módulo web para interactuar con el dataset
```
## Dependencies
- Python 3.x
- pandas (for handling Excel files)

Install dependencies using pip:

```bash
pip install -r requirements.txt
```

## Usage
Run the main program:

```bash
python main.py
```

The program presents a menu with the following options:

```shell
Gestión de Datos del Dataset PAPILA
1. Listar imágenes
2. Agregar imagen con metadatos
3. Modificar imagen y sus metadatos
4. Eliminar imagen y sus metadatos
5. Ver metadatos de una imagen
6. Listar contornos
7. Leer contorno
8. Listar pacientes
9. Ver datos de un paciente
10. Salir
Seleccione una opción:
```

Follow the prompts to perform the desired operations.

## Manager Classes

- **ImageManager**: Manages fundus images and their metadata. Supports listing images, adding new images with metadata, updating images and metadata, deleting images, and retrieving metadata.

- **ContourManager**: Manages contour files. Supports listing available contour files and reading contour points from a file.

- **ClinicalDataManager**: Manages clinical data stored in Excel files. Supports loading clinical data, listing patient IDs, and retrieving data for specific patients.

## Notes
- Metadata for images is stored in Excel files located in the `ClinicalData` folder.
- Contour files are expected to be text files with points listed line by line.
- The program expects a specific naming convention for images to extract patient IDs.

## License
This project is provided as-is without any warranty.