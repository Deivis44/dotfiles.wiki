# Contributing to the Project

Thank you for your interest in contributing to this dotfiles project! Your help is greatly appreciated.

## Ways to Contribute

### 🐛 Report Bugs

- Use the [GitHub Issues](https://github.com/Deivis44/dotfiles/issues) to report bugs
- Include information about your system (distribution, version, shell)
- Describe the steps to reproduce the issue

### ✨ Suggest Improvements

- Propose new configurations or tools
- Suggest improvements to existing scripts
- Share ideas to optimize workflows

### 🔧 Contribute Code

#### Before You Start

1. Fork the repository
2. Clone your fork locally
3. Create a branch for your feature: `git checkout -b feature/new-feature`

#### Code Standards

**Bash Scripts:**
- Use `#!/bin/bash` as the shebang
- Include descriptive comments
- Validate user inputs
- Handle errors appropriately

**Configurations:**
- Document significant changes
- Maintain compatibility where possible
- Use relative paths when appropriate

#### Pull Request Process

1. Ensure your code works
2. Update documentation if necessary
3. Commit with descriptive messages
4. Push to your branch
5. Open a Pull Request with a clear description

### 📚 Improve Documentation

- Fix typos or grammar errors
- Add usage examples
- Improve clarity of explanations
- Translate documentation into other languages

## Development Setup

### Requirements

- Git
- Bash 4+
- Text editor or IDE

### Local Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/dotfiles.git
cd dotfiles

# Add upstream
git remote add upstream https://github.com/Deivis44/dotfiles.git

# Create a development branch
git checkout -b dev
```

### Testing Changes

```bash
# Make changes in dry-run mode
./Scripts/stow-links.sh 3

# Verify status
./Scripts/stow-links.sh 2
```

## Commit Style

Use the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
type(scope): short description

More detailed description if necessary.

- Specific change 1
- Specific change 2
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting/style changes
- `refactor`: Code refactoring
- `test`: Adding or modifying tests

## Code of Conduct

- Be respectful and constructive
- Accept feedback and constructive criticism
- Help other contributors
- Maintain a collaborative environment

## Acknowledgments

All contributors will be recognized in the project's main README.

Have questions? Feel free to open an issue or contact me directly.
