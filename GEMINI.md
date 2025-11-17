# Project Overview

This repository contains custom commands for the Gemini CLI. The primary goal is to extend Gemini's functionality with specialized workflows.

The project currently includes one command:

*   **`/gemini-collab`**: A command designed to orchestrate multiple Gemini instances for collaborative analysis tasks.

## Key Files

*   `README.md`: Provides a general overview and detailed installation instructions for the custom commands.
*   `commands/gemini-collab.toml`: The configuration file for the `/gemini-collab` command. It defines the command's description and points to the Python script that executes its logic.
*   `scripts/collaborate.py`: The Python script that implements the functionality for the `/gemini-collab` command. It uses `argparse` to handle command-line arguments.

## Running the Command

There is no build process for this project. To use the custom commands, follow the installation instructions in the `README.md` file. The basic steps involve copying the `.toml` configuration file to the user's or project's `.gemini/commands/` directory.

## Development Conventions

*   **Commands**: Each custom command is defined by a `.toml` file in the `commands/` directory.
*   **Scripts**: The logic for the commands is implemented in Python scripts located in the `scripts/` directory.
*   **Argument Parsing**: The `collaborate.py` script uses Python's standard `argparse` library to handle arguments passed to the command.
*   **Modularity**: The separation of configuration (`.toml`) and logic (`.py`) allows for clear and maintainable command creation.
