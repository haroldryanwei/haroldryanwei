# Local Itasca Environment

This skill can use installed Itasca example files to avoid inventing command syntax. The default paths below are from the original author's Windows workstation and will not match every user.

## Default Example Paths

- FLAC3D 7.0 DataFiles3D: `D:\Program Files\Itasca\FLAC3D700\DataFiles3D`
- PFC 7.0 DataFiles3D: `D:\Program Files\Itasca\PFC700\DataFiles3D`
- PFC 7.0 DataFiles2D: `D:\Program Files\Itasca\PFC700\DataFiles2D`

## What New Users Should Change

After downloading this skill, replace the paths in `SKILL.md` with the local paths on their own machine.

Common alternatives:

- Windows default install under another drive, such as `C:\Program Files\Itasca\...`
- A custom Itasca install folder selected during installation.
- A copied official example directory in a research project folder.

## How Codex Should Behave

Before relying on local examples, check whether the configured folders exist. If they do not exist:

1. Tell the user the configured Itasca example paths were not found.
2. Ask the user to provide their FLAC3D/PFC example directory paths.
3. Fall back to official Itasca documentation when web access is available.
4. Avoid generating final command-level scripts from memory alone when syntax uncertainty affects correctness.
