# Tools & Setup

This page lists the tools required to work on the team repositories.

If something here is missing or out of date, update the wiki.

## Code tools
- **WPILib VS Code**  
  Use the WPILib installer.  
  Do not install WPILib from the VS Code Marketplace.

- **Java**  
  Use the Java version bundled with the current WPILib release.

- **Git**  
  Used for version control and collaboration.

## CAD tools
- Use the team’s chosen CAD system (e.g., Onshape or SolidWorks).
- This repo uses **Git LFS** for CAD files and exports.

### Git LFS (required for CAD)
Git LFS must be installed on any machine that adds or pulls CAD files.

One-time setup per computer (Windows OS):
1. Install Git LFS: https://git-lfs.com
2. Run the installer (.exe) and accept defaults
3. Open Git Bash or PowerShell in VS Code and run:
   ```bash
   git lfs install
