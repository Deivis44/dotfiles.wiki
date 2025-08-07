# Contribuir al Proyecto

¡Gracias por tu interés en contribuir a este proyecto de dotfiles! Tu ayuda es muy valiosa.

## Formas de Contribuir

### 🐛 Reportar Errores

- Usa las [Issues de GitHub](https://github.com/Deivis44/dotfiles/issues) para reportar bugs
- Incluye información sobre tu sistema (distribución, versión, shell)
- Describe los pasos para reproducir el problema

### ✨ Sugerir Mejoras

- Propón nuevas configuraciones o herramientas
- Sugiere mejoras a los scripts existentes
- Comparte ideas para optimizar el flujo de trabajo

### 🔧 Contribuir Código

#### Antes de empezar

1. Haz fork del repositorio
2. Clona tu fork localmente
3. Crea una rama para tu feature: `git checkout -b feature/nueva-funcionalidad`

#### Estándares de Código

**Scripts de Bash:**
- Usa `#!/bin/bash` como shebang
- Incluye comentarios descriptivos
- Valida inputs del usuario
- Maneja errores apropiadamente

**Configuraciones:**
- Documenta cambios significativos
- Mantén compatibilidad cuando sea posible
- Usa rutas relativas cuando sea apropiado

#### Proceso de Pull Request

1. Asegúrate de que tu código funciona
2. Actualiza la documentación si es necesario
3. Haz commit con mensajes descriptivos
4. Haz push a tu rama
5. Abre un Pull Request con descripción clara

### 📚 Mejorar Documentación

- Corrige errores de ortografía o gramática
- Añade ejemplos de uso
- Mejora la claridad de las explicaciones
- Traduce documentación a otros idiomas

## Configuración de Desarrollo

### Requisitos

- Git
- Bash 4+
- Editor de texto o IDE

### Configuración Local

```bash
# Clonar tu fork
git clone https://github.com/TU_USUARIO/dotfiles.git
cd dotfiles

# Añadir upstream
git remote add upstream https://github.com/Deivis44/dotfiles.git

# Crear rama de desarrollo
git checkout -b dev
```

### Probar Cambios

```bash
# Hacer cambios en modo dry-run
./Scripts/stow-links.sh 3

# Verificar estado
./Scripts/stow-links.sh 2
```

## Estilo de Commits

Usa el formato de [Conventional Commits](https://www.conventionalcommits.org/):

```
tipo(alcance): descripción breve

Descripción más detallada si es necesaria.

- Cambio específico 1
- Cambio específico 2
```

**Tipos:**
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bugs
- `docs`: Cambios en documentación
- `style`: Cambios de formato/estilo
- `refactor`: Refactorización de código
- `test`: Añadir o modificar tests

## Código de Conducta

- Sé respetuoso y constructivo
- Acepta feedback y críticas constructivas
- Ayuda a otros contribuidores
- Mantén un ambiente colaborativo

## Reconocimientos

Todos los contribuidores serán reconocidos en el README principal del proyecto.

¿Tienes preguntas? No dudes en abrir una issue o contactarme directamente.
