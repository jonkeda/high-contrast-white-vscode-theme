# High Contrast White

A light VS Code theme built for readability:

- White editor background
- Black editor text
- Strong contrast in sidebars, panels, tabs, and menus
- Restrained syntax colors that stay readable on white

## Use Locally

Install the packaged theme:

```powershell
code --install-extension .\high-contrast-white-theme-0.1.0.vsix --force
```

Or copy this folder to your VS Code extensions folder:

```powershell
Copy-Item -Recurse .\high-contrast-white-vscode-theme "$env:USERPROFILE\.vscode\extensions\high-contrast-white-theme"
```

Then restart VS Code and choose:

```text
Preferences: Color Theme -> High Contrast White
```

## Package As VSIX

If you have `vsce` installed:

```powershell
cd .\high-contrast-white-vscode-theme
vsce package
```
