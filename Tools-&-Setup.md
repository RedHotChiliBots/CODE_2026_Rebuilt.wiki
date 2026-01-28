# Tools & Setup

This page lists the tools required to work on the team repositories.

If something here is missing or out of date, update the wiki.

## Code tools
- **WPILib (Windows OS)**  
  - Use the [WPILib installer](https://packages.wpilib.workers.dev/installer/v2026.1.1/Win64/WPILib_Windows-2026.1.1.iso).  
  - Do not install WPILib from the VS Code Marketplace.
  - Official [installation guide](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) and [release notes](https://github.com/wpilibsuite/allwpilib/releases/tag/v2026.1.1).

- **Set-up Instructions After Download of WPILib Installer**  
  Mount the .iso file using right click -> mount. Then navigate to the mounted drive and run the install application.

  IMPORTANT:  The WPILib install contains all the coding tools you will need (VS Code, Java, WPILib, git)

  - **VS Code**  
  Use the VS Code bundled with the current WPILib release.

  - **Java**  
  Use the Java version (Java 21) bundled with the current WPILib release.

  - **Git**  
  Used for version control and collaboration.  Comes bundled with the packaged install.

- **Available from VSCode -> Ctrl-Shift-P -> Start Tool**
  - **AdvantageScope**
  - **Elastic**

- **PathPlanner**
  Use the install links found [here](https://pathplanner.dev/home.html).

## CAD tools
- Use the team’s chosen CAD system (SolidWorks).
- This repo uses **Git LFS** for CAD files and exports.

### Git LFS (required for CAD)
Git LFS must be installed on any machine that adds or pulls CAD files.

One-time setup per computer (Windows OS):
1. Install Git LFS: https://git-lfs.com
2. Run the installer (.exe) and accept defaults
3. Open Git Bash or PowerShell in VS Code and run:
   ```bash
   git lfs install

### GitHub basics (what you should be able to do)

You do not need to be a Git expert to contribute.

At a minimum, you should be able to:
- clone a repository
- create a branch
- push changes to your branch
- open a pull request
- respond to review comments

If you’re not sure how to do one of these yet, that’s normal.  
Ask, pair with someone, or look at an existing pull request as an example.
