## Why this workflow?

Managing dotfiles for multiple devices often requires handling unique configurations for each one. For example, a desktop might use a different monitor setup or keyboard layout compared to a laptop. By utilizing a branching workflow, each device has its own dedicated branch to house its specific configuration. The `main` branch serves as the central, stable repository for thoroughly tested and approved configurations.

This approach ensures that configurations remain clean, organized, and tailored to each device, while also making it easy to merge changes when needed.

---

## How it works:

### 1. Device-Specific Branches (`desktop` / `laptop`):
- Each device has its own branch.
- Changes are made and tested locally on the branch specific to the device.
- These branches allow for flexibility and experimentation without affecting the other device.

### 2. Main Branch (`main`):
- Acts as the stable, consolidated source of truth.
- Only configurations that have been validated in device-specific branches are merged here.
- Ensures the overall consistency and reliability of the dotfiles.

### 3. Updating Between Branches:
- Changes made on a device-specific branch can be merged into `main` when ready.
- Other device-specific branches (e.g., `desktop`) can then pull from `main` to stay up-to-date with validated configurations.

---