# Installing

1. Download the latest version of LPLauncher from the [public releases](https://github.com/PavoTeam/limitlesspotential-launcher/releases) page.

2. Install the [.NET Runtime](https://dotnet.microsoft.com/en-us/download) 10.0 or newer.

3. Unzip the LPLauncher anywhere and run the executable.

4. Press "Check for new releases", then install the game project. Use the package version list to install a specific release.

5. Install the packages you want and the launcher will start the conversion.

6. Press the "Launch game" button and you're all set.

# Public release catalog and release promotion

The launcher reads releases from several GitHub repositories at once:

| Package | Source | Visibility | Tag format |
| --- | --- | --- | --- |
| `game` | `PavoTeam/limitlesspotential` | public, no login required | `game-<major>.<minor>.<patch>` |
| `launcher` | `PavoTeam/limitlesspotential-launcher` | public, no login required | `launcher-<major>.<minor>.<patch>` |
| `editor` | `PavoTeam/limitlesspotential-editor` | public, no login required | `editor-<major>.<minor>.<patch>` or `v<major>.<minor>.<patch>` |
| `utils` | `PavoTeam/limitlesspotential-utils` | public, no login required | `utils-<major>.<minor>.<patch>` or `v<major>.<minor>.<patch>` |
| `unified` | `PavoTeam/Unified-SDK-Tools` | public, no login required | `unified-<major>.<minor>.<patch>` or `v<major>.<minor>.<patch>` |
| all of the above | `PavoTeam/limitlesspotential-sdk` | private, requires GitHub sign-in with read access | `game-*`, `launcher-*`, ... |

Public releases are available without an account.

Sign in with GitHub only if you have access to the internal [limitlesspotential-sdk](https://github.com/PavoTeam/limitlesspotential-sdk) repository, The launcher shows them as "`internal`" when your account has been granted read access.

> <span style="background-color:orange; color: black">Warning
> </br>
> Due to how some SDK features are implemented demos will not work properly.

Use an external program like OBS to record the game.</span>

> <span style="background-color:darkseagreen; color: black">
> Note
></br>
> Maps made for the original games need to be upgraded using the launcher tools before they can be played in this mod.</span>
