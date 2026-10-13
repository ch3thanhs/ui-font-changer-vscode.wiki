If the extension reports that the VS Code installation directory is protected:

* **Windows:** Close VS Code, right-click its shortcut, select **Run as administrator**, and run the command again.
* **macOS:** Grant your account write access to the application bundle, then run the command again:

  ```bash
  sudo chown -R "$(whoami)" "/Applications/Visual Studio Code.app"
  ```

* **Linux:** Grant your account write access to the installation directory, adjusting the path if VS Code is installed elsewhere:

  ```bash
  sudo chown -R "$(whoami)" /usr/share/code
  ```