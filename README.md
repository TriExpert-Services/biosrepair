# BIOS Repair Cloud

Herramienta cloud para asistir en la reparación de BIOS corrupto mediante la extracción de datos críticos y combinación con firmware limpio del fabricante.

## Características

- **Extracción Automática**: Soporte para múltiples fabricantes (ASUS, MSI, Dell, Lenovo, HP, Acer)
- **Análisis de Firmware**: Parser para estructuras UEFI y BIOS legacy
- **Extracción de Datos Críticos**: Identifica y extrae MAC, UUID, Serial automáticamente
- **Combinación Inteligente**: Fusiona datos únicos del hardware corrupto con firmware limpio
- **API REST**: Backend completo con FastAPI
- **CLI Cliente**: Herramienta de línea de comandos para integración con programadores

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│  1. USUARIO LEE BIOS CORRUPTO                                    │
│     └→ Programador + flashrom ─→ archivo dump.bin                │
│                                                                      │
│  2. USA SUBE DUMP + IDENTIFICA HARDWARE                            │
│     └→ Web/CLI ─→ Servidor VPS                                      │
│                                                                      │
│  3. SERVIDOR PROCESA                                                 │
│     ├→ Extrae firmware limpio del fabricante                        │
│     ├→ Analiza y compara ambos firmwares                            │
│     ├→ Identifica datos críticos (MAC, UUID, Serial)                │
│     └→ Combina: firmware_limpio + datos_criticos = firmware_reparado│
│                                                                      │
│  4. USUARIO DESCARGA Y ESCRIBE                                      │
│     └→ Servidor ─→ firmware_reparado.bin ─→ flashrom ─→ chip      │
└─────────────────────────────────────────────────────────────────────┘
```

## Requisitos

- Python 3.10+
- 4GB RAM mínimo
- 20GB disco
- Proxmox LXC / VPS con Debian/Ubuntu

## Instalación Rápida

```bash
# Clonar repositorio
git clone <repository_url>
cd bios-repair-cloud

# Crear entorno virtual
python3 -m venv venv
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# Configurar
cp .env.example .env
# Editar .env con tu configuración

# Iniciar servidor
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Uso con CLI

```bash
# Verificar conexión
python -m cli.main health

# Subir firmware
python -m cli.main upload BIOS.exe --manufacturer asus

# Extraer datos críticos
python -m cli.main extract corrupted_dump.bin

# Combinar firmwares
python -m cli.main combine corrupted.bin clean.bin --output repaired.bin
```

## Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/health` | Health check |
| POST | `/api/v1/firmware/upload` | Subir firmware |
| POST | `/api/v1/firmware/analyze` | Analizar estructura |
| POST | `/api/v1/firmware/extract-critical` | Extraer datos críticos |
| POST | `/api/v1/repair/combine` | Combinar firmwares |
| GET | `/api/v1/repair/download/{id}` | Descargar firmware reparado |

## API Documentation

Accede a la documentación interactiva en:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Despliegue en Proxmox LXC

Ver [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) para instrucciones detalladas.

## Datos Críticos Preservados

- **Dirección MAC**: Almacenada en región GbE del firmware
- **System UUID**: Identificador único del sistema
- **Número de Serie**: Serial de la placa base/producto
- **Asset Tag**: Etiqueta de activo empresarial

## Fabricantes Soportados

- ✅ ASUS (.CAP, .BIO, .exe)
- ✅ MSI (.ROM, .exe)
- ✅ Dell (.hdr, .wph, .exe)
- ✅ Lenovo (.fl1, .hd1, .fd)
- ✅ HP (.exe, .fba)
- ✅ Acer/Insyde (.fd, .exe)

## Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| Backend API | Python + FastAPI |
| Database | SQLite (escalable a PostgreSQL) |
| Firmware Parsing | uefi_firmware_parser, edk2-pytool |
| CLI Client | Python + Click + Rich |
| Deployment | Docker, Systemd |

## Licencia

MIT License

## Autor

Desarrollado por MiniMax Agent
