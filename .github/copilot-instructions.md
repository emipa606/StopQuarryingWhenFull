# GitHub Copilot Instructions for Stop Quarrying When Full (Continued) Mod
## Mod Overview and Purpose
Stop Quarrying When Full (Continued) is an update of Ben Lubars' mod that removes the HugsLib requirement. This mod prevents pawns from quarrying when more than a certain percentage (75% by default) of the tiles have items on them.
## Key Features and Systems
The mod includes the following key features and systems:

  * A settings window to adjust the percentage threshold for when quarrying should stop.
  * A harmony patch to modify the behavior of the quarrying process.
  * A postfix patch to get the inspect string of a quarry building.

## Coding Patterns and Conventions
The mod follows the following coding patterns and conventions:

  * The mod is written in C# and uses the Harmony library for patching.
  * The mod has a single XML file, `About.xml`, which includes metadata about the mod.
  * The mod has five C# files, each containing a single class or method.
  * The mod uses the `ExposeData` method to serialize and deserialize settings.
  * The mod uses the `Prefix` and `Postfix` methods to modify the behavior of existing RimWorld code.

## XML Integration
The mod has a single XML file, `About.xml`, which includes metadata about the mod. This file is used by the RimWorld modding API to display information about the mod in the mod manager.
## Harmony Patching
The mod uses the Harmony library for patching. The `Harmony` method in the `StopQuarryingWhenFull.cs` file initializes the Harmony instance and applies the necessary patches.
## Suggestions for Copilot
Here are some suggestions for using Copilot with this mod:

  * When working with Harmony patches, use the `Prefix` and `Postfix` methods to modify the behavior of existing RimWorld code.
  * When working with settings, use the `ExposeData` method to serialize and deserialize settings.
  * When working with XML, use the `About.xml` file to include metadata about the mod.
  * Use Copilot to generate code snippets for Harmony patches, settings, and XML integration.
  * Use Copilot to generate code for new features and systems, but make sure to review and test the generated code thoroughly.

By following these guidelines, you can use Copilot to efficiently develop and maintain the Stop Quarrying When Full (Continued) mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

