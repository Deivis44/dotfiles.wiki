# **Device-Specific Branching Strategy**
> This repository uses a branch-based workflow to manage custom configurations on a per-device basis. The desktop and laptop branches contain specific configurations, while the main branch acts as the consolidated base for stable and tested configurations. Changes are first developed and tested in the specific branches, and once validated, they are merged into main. This approach ensures a clean, organized and adaptable environment for each device.

***

1. Clone the repository (default: `main`)
```
git clone https://github.com/Deivis44/dotfiles.git
cd dotfiles
```

2. Switch to the device specific branch (`desktop`/`laptop`)
```
git checkout `branch`
```

3. Work on the specific branch
```
nvim `file` # Make changes
git add .
git commit -m “Changes specific to branch”
git push origin `branch`
```

4. Merge the changes from the specific branch into main WITHOUT changing branch
```
git fetch origin main # Make sure you have the latest changes to main
git push origin `branch`:main # Push changes from specific branch to main on the remote
```