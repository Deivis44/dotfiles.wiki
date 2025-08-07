# `full_installer_v2.sh`

Este script automatiza la instalación y configuración del sistema.

## Descripción

`full_installer_v2.sh` es un instalador completo que:

- Instala paquetes esenciales.
- Configura enlaces simbólicos.
- Ejecuta scripts adicionales para personalización.

## Uso

```bash
./full_installer_v2.sh
```

## Funcionalidades

1. **Instalación de Paquetes**:
   - Basado en `packages.yaml`.
   - Soporta instalación selectiva o completa.

2. **Enlaces Simbólicos**:
   - Configura enlaces para dotfiles usando `stow-links.sh`.

3. **Scripts Adicionales**:
   - Ejecuta scripts personalizados en `Scripts/Additional/`.

## Ejemplo de Ejecución

```bash
./full_installer_v2.sh
```
