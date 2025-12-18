

## Shorten the path displayed in the Visual Studio Code
### PowerShell
1. Open the PowerShell profile file: In the VS Code terminal, run the command `notepad $PROFILE` (on Windows) or `code $PROFILE` to open the file in the editor. If the file doesn't exist, the command will prompt you to create a new one.
2. Add the function: Add one of the following lines to the profile file and save it:
    1. To display only the current folder name followed by a >  
    `function prompt { "$( ( get-item $pwd). Name )> " }` 
    <!-- You can use this method for the session only as well -->
    2. To display a specific symbol (e.g., a simple >):
    `function prompt { "> " }`
3. Restart: Close and reopen the PowerShell terminal in VS Code. 

### Bash or Zsh
1. Open the profile file: Depending on your shell, open the relevant file (e.g., `~/.bashrc`, `~/.zshrc`, `~/.bash_profile`) using the `code` command in the terminal (e.g., `code ~/.zshrc`).
2. Modify the `PS1` variable: Find where the `PS1` or `PROMPT` variable is set and modify it. For example, to show only the current directory name and a prompt symbol in Zsh:
#### bash
``PROMPT='%1~ %# '``
To only show the last two directories in Bash, you might use more complex configuration. Many users use prompt themes like Oh My Zsh or Starship which offer easy configuration for this.
3. Apply changes: Run `source ~/.zshrc` (or the file you edited) and restart the terminal. 

---
- `function prompt { "$( ( get-item $pwd). Name )> " }`
- `dotnet restore` (for nuget packages)
- `dotnet tool list -g`
- `dotnet tool install -g dotnet-ef`
- `dotnet-ef -h`
- `dotnet-ef migrations -h`
- `dotnet-ef migrations remove`
- `dotnet-ef migrations add InitialCreate -o Data/Migrations`
- `dotnet-ef database update`
