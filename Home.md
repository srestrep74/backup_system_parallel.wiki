```
/secure_backup_system
│
├── /docs                       # Documentación del proyecto
│   ├── requirements.txt        # Dependencias del proyecto
│   └── design.md               # Diseño técnico (arquitectura, decisiones)
│
├── /src                        # Código fuente principal
│   ├── main.py                 # Punto de entrada (CLI o GUI)
│   ├── /backup                 # Lógica de respaldo
│   │   ├── backup_manager.py   # Coordinador principal (orquesta compresión/encripción)
│   │   ├── compression.py      # Lógica de compresión (ZIP/GZIP/BZIP2)
│   │   └── encryption.py       # Lógica de encriptación (AES-256)
│   ├── /storage                # Lógica de almacenamiento
│   │   ├── local_storage.py    # Guardado en disco externo
│   │   ├── cloud_storage.py    # Integración con nube (Google Drive, etc.)
│   │   └── usb_splitter.py     # Fragmentación para USB
│   ├── /utils                  # Utilidades comunes
│   │   ├── parallel_utils.py   # Funciones paralelas con Dask
│   │   ├── file_utils.py       # Manejo de archivos/carpetas
│   │   └── error_handling.py   # Gestión de errores personalizados
│   └── /restore                # Lógica de restauración
│       └── restore_manager.py  # Restauración desde backup
│
├── /tests                      # Pruebas automatizadas
│   ├── test_compression.py
│   ├── test_encryption.py
│   └── test_parallel_utils.py
│
├── /logs                       # Logs de ejecución (debug/errores)
│
└── README.md                   # Guía de instalación y uso
```