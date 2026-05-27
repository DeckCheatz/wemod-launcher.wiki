# The Main Flow

The main flow is a simple part of the wand-launcher.
The wand-launcher is in its core just a fancy argument parser.
Here is the main flow of the script:

## Bootstrap

    The script runs root checks and resolves any pending updates.
    After that the migration manager checks if the schema version
    of the config/database is behind the expected version and
    runs pending migrations if needed.
    Then we detect the user interface (PyQt6 by default, or CLI
    if --cli or --no-prompt flags are set) and enter the main
    execution block.

## Argument Parsing

    There we enter the engine which gets all args.
    We analyze the arguments for wine/proton to find the game.

## Prefix Setup

    We make shure that the prefix is set up, that is probably the most complex task,
    its not relevant after wand is installed. The explanation of that is here:
    [The Launcher Installs Wand](#the-launcher-installs-wand)

## Data Sync

    We sync the data of the installed app.
    This is done so all games share the same app data folder.
    For details see [Download EXE and Sync Data](#download-exe-and-sync-data).

## Monitor Launch

    We change the command to run the [monitor](#the-monitor-start-file) instead of the game and pass the game behind the monitor.
    So the game exe path is send to the monitor via ipc as json.
    We run the monitor with the wine tool (proton in steam) which receives the game args.
    The monitor starts the game that is send in as well as wand.
    At this point the monitor finished executing.

## Troubleshooter

    All we do now is bring up a simple troubleshooter,
    that can do common things, that help to fix the problem that wand is not getting started.
    It can offer options like redownloading the prefix, redownloading wand,
    or deleting the prefix entirely to start fresh.
    By default this is a PyQt6 GUI with progress bars, buttons, and dialogs.
    With --cli it falls back to text-based prompts and line-overwrite progress.
    After the troubleshooter is done we exit the wand-launcher script.


# The Launcher Installs Wand

This is probably the most complex part of the wand laucher. In essence this:

    Downloads wand
    Copies working prefixes for wand to run
    Builds the prefix for wand to run
        For this it also grabs winetricks
    Or downloads the prefix for wand to run
        For this the closest online version
        to the active proton version will get downloaded
    Syncs the wand data (For example login data)
    Can also zip a prefix so it can be uploaded

## Checking the Prefix

    We check if the prefix is a wand-launcher prefix.
    This info is easy to get since the prefix will have a file named
    .wand_installer in the same folder where the drive_c folder is located.
    So its inside the prefix if the wand-launcher was previously added.
    If this file is found we are done with the prefix install, so now we install the app
    and sync the app data folder into the launcher's data directory.
    Following xdg standards this goes to ~/.local/share/wand/.
    So we will then continue with:
    [Download EXE and Sync Data](#download-exe-and-sync-data)

## Scanning for Existing Prefixes

    If this file is missing the interesting part starts.
    To install the prefix the wand-launcher script
    will scan the entire parent dir of the base folder.
    This is in hopes of finding a prefix in that folder
    that has this magic .wand_installer file.
    If we find a folder that has this file
    then we copy the folder to the prefix we want to install the prefix on.
    So we copy the working prefix to the new game prefix.
    At this point we are also done with the prefix.
    the .wand_installer was also copied over after all.
    So we contiune right here:
    [Download EXE and Sync Data](#download-exe-and-sync-data)

## Downloading or Building

    The scan results (valid prefixes, their proton versions, game names)
    are stored in a persistent database at ~/.local/share/wand/prefixes.json
    so future launches skip the scan and just validate the registered paths.
    Missing prefixes are marked but kept in the database until explicitly cleaned.

    But if we do not find anything we have 2 options:
        Download a wand ready prefix i have uploaded on github.
        Or Build the prefix

### Download

    If the Download is selected we just download a fitting version from github
    and unpack the prefix into the game.
    Now we have the .wand_installer file and are done with the prefix so we go to:
    [Download EXE and Sync Data](#download-exe-and-sync-data)

### Building from Scratch

    If Building was selected we install winetricks
    So we now run winetricks -q sdl cjkfonts vkd3d dxvk2030 dotnet48
    This will install all dependencys of wand to the game prefix.
    After this was successful we add the .wand_installer file to mark wand as installed.
    Now since the prefix is done, we go to:
    [Download EXE and Sync Data](#download-exe-and-sync-data)


# The Monitor Start File

As was mentioned the monitor is not doing a lot, Is mostly used so processes can be managed in the wine / proton environment. All it is doing is the following:

    Receives a LaunchConfig via TCP from the launcher.
    The config defines which processes to start, in what order, and dependency rules.
    Connect to the launcher on the given port.
    Start wand.exe (or other app defined in config).
    Start the game executable (passed in config) and wait.
    At this point the game is closed since the wait for the game end.
    We tell the launcher that the game has exited via a session_complete event.
    The launcher cleans up and the monitor exits.

This replaces the old bat file approach. Instead of a hardcoded batch script,
the monitor uses a config-driven system where the launcher sends a structured
LaunchConfig via JSON over TCP. This means the monitor is not limited to wand —
it can manage any set of processes with proper lifecycle handling,
dependencies, and startup order.


# Download EXE and Sync Data

As mentioned in [The Launcher Installs Wand](#the-launcher-installs-wand)
the app data will then need to be synced and the app files will need to get setup.
The order might seem strange, but it doesn't matter since the data files will only
exist after the app has been started once. So:

## Packaging a Prefix

    We check if the prefix should be packaged into a zip.
    This is used when a prefix needs to be uploaded.

## Syncing App Data

    All persistent data follows xdg standards:
    - ~/.local/share/wand/       for app data, binaries, prefix database
    - ~/.config/wand/            for config files
    - ~/.cache/wand/             for downloads and temporary caches

    We copy the app data folder to ~/.local/share/wand/wand_login/.
    If it doesn't exist we make an empty folder there.
    Next we symlink the folder where the app saves the data inside the prefix
    to that central wand_login folder.
    Now any app data will be saved in the central folder (on all games).
    Therefore its synced by basically using the same folder on all games.

## Installing the App

    Next we check if the app exe exists
    If not then we run the setup. This will essentially download and extract the app.
    The exe contains all files to run the app.
    Of course the dependency's are not part of this they are handled in:
    [The Launcher Installs Wand](#the-launcher-installs-wand)
    After that we are done with the setup and can return to:
    [The Main Flow](#the-main-flow)
