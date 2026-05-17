# FLAC3D-PFC Geomechanics Research Skill

This repository hosts a Codex skill for research-grade geomechanics numerical modeling with FLAC3D, PFC3D/PFC2D, and FLAC3D-PFC coupling.

## What This Skill Helps With

- loess slope stability and rainfall infiltration,
- tunnel excavation and support,
- jointed rock/soil triaxial simulation,
- PFC micro-parameter calibration,
- seepage and fluid-mechanical coupling,
- creep analysis,
- FLAC3D-PFC coupled modeling,
- SCI-style numerical methodology writing,
- `.dat` and FISH script scaffolding.

## Install

Copy the skill folder into your Codex skills directory:

```text
~/.codex/skills/flac3d-pfc-geomechanics-research/
```

The folder to copy is:

```text
skills/flac3d-pfc-geomechanics-research/
```

Then restart Codex or reload skills if needed.

## Important: Update Local Itasca Paths

The skill can use installed Itasca example files to avoid inventing command syntax. The default paths in `SKILL.md` are the original author's Windows paths:

```text
D:\Program Files\Itasca\FLAC3D700\DataFiles3D
D:\Program Files\Itasca\PFC700\DataFiles3D
D:\Program Files\Itasca\PFC700\DataFiles2D
```

After downloading, replace these paths with your own FLAC3D/PFC installation paths. For example, your installation may be under:

```text
C:\Program Files\Itasca\...
```

If Codex cannot find the configured paths, it should ask you for your local Itasca `DataFiles3D` / `DataFiles2D` directories and fall back to official Itasca documentation when available.

## Official References

- FLAC3D 7.0: https://docs.itascacg.com/flac3d700/flac3d/docproject/source/flac3dhome.html
- PFC 7.0: https://docs.itascacg.com/pfc700/pfc/docproject/source/manual/pfchome.html

## License Note

This repository does not include Itasca software, manuals, or bundled example files. It only provides a Codex skill framework and references local Itasca example directories when available.
