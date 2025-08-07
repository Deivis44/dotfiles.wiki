# `stow-links.sh`

Este script gestiona enlaces simbólicos para los dotfiles en el sistema.

## Descripción

`stow-links.sh` permite crear, verificar y eliminar enlaces simbólicos para mantener configuraciones consistentes entre sistemas.

## Opciones

- `status`: Verifica el estado de los enlaces existentes.
- `apply`: Aplica los enlaces simbólicos definidos.
- `dryrun`: Muestra qué enlaces se crearían sin aplicarlos.

## Ejemplo de Uso
```bash
./stow-links.sh apply
```

## Configuraciones Soportadas

- `zsh`: `.zshrc`
- `nvim`: `.config/nvim`
- `tmux`: `.config/tmux/tmux.conf`
- Otros definidos en el script.
