# Usage

Esta sección describe cómo usar los scripts de este proyecto.

## Requisitos previos

- Bash 4+ (para arrays asociativos)
- Permisos de lectura en `~/dotfiles-dev/Config`
- Tener copiado el contenido de configuración en carpetas bajo `Config/`

## Ejecución del script `stow-links.sh`

1. Asegúrate de que la variable `DOTFILES_DIR` en el script apunte a tu carpeta de dotfiles (`~/dotfiles-dev/Config`).
2. Dale permisos de ejecución:

   ```bash
   chmod +x Scripts/stow-links.sh
   ```

3. Ejecuta el script y selecciona una opción:

   ```bash
   ./Scripts/stow-links.sh
   ```


### Opciones del menú

- **1) Aplicar enlaces**: Pregunta uno por uno y crea symlinks.
- **2) Estado general**: Muestra archivos/carpetas, estado de enlaces con símbolos:
  - ✅ Existente y correcto
  - ⚠️ Existente pero desviado
  - ❌ Faltante
- **3) Dry-run**: Indica qué enlaces se crearían sin efectos.
- **4) Ayuda**: Muestra esta pantalla.

## Ejemplos

- Aplicar todos los enlaces:

  ```bash
  ./Scripts/stow-links.sh 1
  ```


- Verificar estado sin cambios:

  ```bash
  ./Scripts/stow-links.sh 2
  ```


- Simular cambios:

  ```bash
  ./Scripts/stow-links.sh 3
  ```

> Más detalles en [[Scripts/stow-links]].
