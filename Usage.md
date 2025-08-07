# Usage

This section describes how to use the scripts in this project.

## Prerequisites

- Bash 4+ (for associative arrays)
- Read permissions for `~/dotfiles/Config`
- Ensure the configuration content is copied into folders under `Config/`

## Running the `stow-links.sh` Script

1. Make sure the `DOTFILES_DIR` variable in the script points to your dotfiles folder (`~/dotfiles/Config`).
2. Grant execution permissions:

   ```bash
   chmod +x Scripts/stow-links.sh
   ```

3. Run the script and select an option:

   ```bash
   ./Scripts/stow-links.sh
   ```


### Menu Options

- **1) Apply Links**: Prompts one by one and creates symlinks.
- **2) General Status**: Displays files/folders and link statuses with symbols:
  - ✅ Existing and correct
  - ⚠️ Existing but diverged
  - ❌ Missing
- **3) Dry-run**: Shows which links would be created without making changes.
- **4) Help**: Displays this screen.

## Examples

- Apply all links:

  ```bash
  ./Scripts/stow-links.sh 1
  ```


- Check status without changes:

  ```bash
  ./Scripts/stow-links.sh 2
  ```


- Simulate changes:

  ```bash
  ./Scripts/stow-links.sh 3
  ```

> More details in [stow-links Script](Scripts/stow-links.md).
