# Rayterm 
#### Raycast for the terminal



https://github.com/user-attachments/assets/4d5fd884-e656-47e2-9e1b-5abd7f80470f



## Installation/Configuration

Install [pipx](https://pipx.pypa.io/latest/how-to/install-pipx.html) using the instructions for your operating system, then clone the repository:

```
git clone https://github.com/TopMyster/rayterm.git
cd rayterm
```

Install Rayterm from the project directory:

```bash
pipx install .
pipx ensurepath
```

Open a new terminal (or reload your shell configuration) so the pipx app directory is added to `PATH`. Then start Rayterm:

```bash
rt
```

On its first run, it will guide you through an interactive setup to configure your favorite apps, theme, location, and API key.

## Settings

Edit `config.py` to change your settings.

## Uninstall

Remove Rayterm with:

```bash
pipx uninstall rayterm
```

This removes Rayterm and its pipx virtual environment; it does not uninstall pipx itself or delete the cloned repository.

## Commands
Enter the index of your favorite apps to open them quickly
```
fav
```

Shows all apps on your computer (MacOS Only)
```
apps
```

Ask AI anything
```
ai
```

Search the web
```
/b
```

Performs simple calculations
```
/calc
```

Displays the weather in your location
```
weather
```

Shows list of commands
```
help
```
Exits rayterm
```
q
```





