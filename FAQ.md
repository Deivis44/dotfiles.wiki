# Preguntas Frecuentes (FAQ)

## ¿Qué son los dotfiles?

Los dotfiles son archivos de configuración para herramientas de línea de comandos y aplicaciones. Su nombre proviene del punto (.) que los precede, haciéndolos archivos ocultos en sistemas Unix/Linux.

## ¿Cómo funcionan los enlaces simbólicos?

Un enlace simbólico (symlink) es un archivo especial que apunta a otro archivo o directorio. Permite mantener las configuraciones en un repositorio centralizado mientras las aplicaciones las leen desde sus ubicaciones esperadas.

## ¿Qué pasa si ya tengo configuraciones?

El script `stow-links.sh` detecta archivos existentes y te pregunta si quieres crear un backup antes de reemplazarlos.

## ¿Puedo usar solo algunas configuraciones?

Sí, el script es interactivo. Puedes elegir qué configuraciones aplicar cuando ejecutes `stow-links.sh`.

## ¿Funciona en distribuciones que no sean Arch?

El instalador completo (`full_installer_v2.sh`) está optimizado para Arch Linux, pero las configuraciones individuales funcionan en cualquier distribución Linux.

## ¿Cómo actualizo las configuraciones?

Simplemente haz `git pull` en el directorio del repositorio. Los cambios se reflejarán automáticamente gracias a los enlaces simbólicos.

## ¿Qué hago si algo se rompe?

1. Revisa los backups en `~/.config/backup/`
2. Usa `stow-links.sh` opción 2 para verificar el estado
3. Restaura manualmente los archivos originales si es necesario

## ¿Cómo contribuyo al proyecto?

Consulta la [guía de contribuciones](Contributing.md) para saber cómo colaborar.
