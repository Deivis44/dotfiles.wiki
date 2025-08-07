# Frequently Asked Questions (FAQ)

## What are dotfiles?

Dotfiles are configuration files for command-line tools and applications. Their name comes from the dot (.) that precedes them, making them hidden files in Unix/Linux systems.

## How do symbolic links work?

A symbolic link (symlink) is a special file that points to another file or directory. It allows configurations to be stored in a centralized repository while applications read them from their expected locations.

## What if I already have configurations?

The `stow-links.sh` script detects existing files and asks if you want to create a backup before replacing them.

## Can I use only some configurations?

Yes, the script is interactive. You can choose which configurations to apply when running `stow-links.sh`.

## Does it work on distributions other than Arch?

The full installer (`full_installer_v2.sh`) is optimized for Arch Linux, but individual configurations work on any Linux distribution.

## How do I update the configurations?

Simply run `git pull` in the repository directory. Changes will automatically reflect thanks to the symbolic links.

## What should I do if something breaks?

1. Check backups in `~/.config/backup/`
2. Use the `stow-links.sh` option 2 to verify the status
3. Manually restore the original files if necessary

## How do I contribute to the project?

Check the [Contribution Guide](Contributing.md) to learn how to collaborate.
