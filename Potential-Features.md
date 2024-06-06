## Planned and Potential Features for WeMod Launcher

### Add some important info on the launcher
- Add the info that Proton also works as well as GE-Proton
  - Add on wiki and potentially on readme 
  - **Status:** Planed next / Working on it
- Move changelog to wiki
  - **Status:** Planed next / Working on it
- Change the optional config like on readme to tutorial link
  - **Status:** Planed
- Add wiki page fro environment variables 
  - **Status:** Planed

### Environment Variable and Path Handling 
- **Get Proton Command Location by Environment Variable**
  - **Reason:** This is a better way to get game start point in the arguments
  - Utilize the `STEAM_COMPAT_TOOL_PATHS` environment variable to locate the Proton command.
  - **Method**:
    - Split `STEAM_COMPAT_TOOL_PATHS` by `os.pathsep` to get individual paths.
    - Check the argument list for `proton_tool_dir` to find the correct list entry for game start.
    - Use `os.path.dirname` or `os.path.commonprefix` on the argument list to determine the Proton runner's location.
   - **Status**: Add if I want to

### Wine-GE Integration
- **Wine-GE Support**
  - **Reason:** To have support for running with Lutris wine ge / custom wine launchers
  - Implement support for Wine-GE (Glorious Eggroll) builds.
  - **Method**:
    - Use `WINEPREFIX` to specify the Wine path as a fallback for `STEAM_COMPAT_DATA_PATH`.
    - Then, use `WINE` to specify the Wine path.
    - Optionally, use `os.path.dirname` on `WINE` to set `STEAM_COMPAT_TOOL_PATHS`.
    - Check the argument list for the first instance of the Wine runner's location.
  - **Status**: Add if I want to


### Possible Features
- **GUI Progress Function**
  - Generalize all progress functions into a single GUI-based progress indicator.
  - **Status**: Maybe work on this if I'm somehow interested

- **ZIP and Unzip in Python**
  - Implement functionality to handle ZIP and unzip operations directly within Python.
  - **Status**: Maybe work on this if I'm somehow interested

- **Separate Virtual Environment (venv) Function**
  - Develop a separate venv function, potentially within `setup.py`, to manage virtual environments.
  - **Status**: Maybe work on this if I'm somehow interested