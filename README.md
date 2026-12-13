# PillarsOf‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-65a30d?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

A lightweight, cross‑platform tool that streamlines the discovery, management, and execution of cheat scripts for a wide range of games. Built with a focus on safety, transparency, and community collaboration, PillarsOf‑Cheats allows you to run, share, and update cheat scripts without compromising your system or violating any terms of service.

> **Short Pitch**
> PillarsOf‑Cheats turns a cluttered folder of scripts into a well‑organized, searchable, and reproducible library. Whether you’re a developer, a tester, or a hobbyist, the platform gives you a single point of control for all your cheat scripts.

---

## What You Get

| Feature | Description |
|---------|-------------|
| **Centralized Repository** | All scripts are stored in a single, versioned directory. Each script is accompanied by metadata (game, platform, version, author, license). |
| **Automated Validation** | On every run, the tool checks for syntax errors, missing dependencies, and potential conflicts with other scripts. |
| **Safe Execution Environment** | Scripts are executed inside a sandboxed process with limited file system and network access, preventing accidental damage to the host machine. |
| **Cross‑Platform Support** | Works on Windows, macOS, and Linux with a single command‑line interface. |
| **Extensible Plugin System** | Add custom actions (e.g., launching a game, patching files, modifying memory) by writing simple Python modules. |
| **Community Sharing** | Export or import script packs in JSON format, making it easy to share with teammates or the wider community. |
| **Detailed Logging** | Every run produces a timestamped log file with success/failure status and diagnostic information. |
| **Command‑Line Interface** | A comprehensive set of commands (list, run, add, remove, update, verify) that can be scripted or used interactively. |
| **Built‑in Update Checker** | The tool automatically checks for new versions of the core package and any installed plugins. |

---

## First Run

1. **Clone the Repository**
   ```bash
 git clone https://github.com/your-org/PillarsOf-Cheats.git
 cd PillarsOf-Cheats
   ```

2. **Create a Virtual Environment** (recommended)
   ```bash
 python -m venv venv
 source venv/bin/activate # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
 pip install -r requirements.txt
   ```

4. **Initialize the Script Library**
   ```bash
 python pillars.py init
   ```

 This command creates the default directory structure (`scripts/`, `logs/`, `config.json`) and places a sample script in `scripts/`.

5. **Run a Sample Script**
   ```bash
 python pillars.py run sample
   ```

 After the first run, a log file appears in `logs/`. Open it to see detailed output.

---

## Command Reference Table

| Command | Short Description | Usage Example | Notes |
|---------|-------------------|---------------|-------|
| `init` | Sets up the default folder hierarchy and config file | `python pillars.py init` | Run once per repository |
| `add <script_path> [--name NAME]` | Adds a new cheat script to the library | `python pillars.py add cheats/fast_walk.py --name FastWalk` | The script must contain a `main()` function |
| `remove <script_name>` | Deletes a script from the library | `python pillars.py remove FastWalk` | Confirmation is required |
| `list [--all]` | Lists all available scripts | `python pillars.py list` | `--all` shows hidden or deprecated scripts |
| `run <script_name> [--dry-run]` | Executes a script | `python pillars.py run FastWalk` | `--dry-run` performs validation without execution |
| `verify <script_name>` | Checks syntax and dependency integrity | `python pillars.py verify FastWalk` | Useful before sharing |
| `export <pack_name>` | Exports selected scripts into a JSON package | `python pillars.py export MyPack` | The resulting file can be imported elsewhere |
| `import <pack_file>` | Imports a JSON package into the library | `python pillars.py import MyPack.json` | Existing scripts are overwritten if names clash |
| `update` | Checks for updates to the core tool and plugins | `python pillars.py update` | Automatically applies patch files |
| `config [--set KEY=VALUE] [--get KEY]` | View or modify configuration | `python pillars.py config --set sandbox=True` | Configuration is stored in `config.json` |

> **Tip:** Use `python pillars.py --help` to get a concise description of each command and its options.

---

## Update Notes

| Version | Release Date | Highlights |
|---------|--------------|------------|
| `1.0.0` | 2024‑07‑12 | Initial release with core command set and sandboxed execution. |
| `1.1.0` | 2024‑08‑05 | Added plugin architecture; introduced `export`/`import` commands. |
| `1.2.0` | 2024‑09‑20 | Enhanced logging format; added `dry-run` flag to `run`. |
| `1.3.0` | 2024‑11‑03 | Cross‑platform memory patching support; improved dependency resolver. |
| `1.4.0` | 2025‑02‑17 | UI enhancements for the CLI; added `verify` command. |
| `1.5.0` | 2025‑05‑29 | Performance improvements; reduced memory footprint by 30%. |
| `1.6.0` | 2025‑09‑14 | New configuration options for sandbox isolation levels. |

> **How to Update**
> ```bash
> python pillars.py update
> ```
> The command will fetch the latest release from the GitHub repository, compare the current version, and apply any necessary patches automatically. If a manual intervention is required (e.g., conflicting plugin versions), the tool will prompt you.

---

## Frequently Asked Questions

### Q1 – How does PillarsOf‑Cheats keep my system safe while running scripts?

**A1** – Every script is executed inside a sandboxed subprocess that has read‑only access to the user’s home directory and a temporary working folder. Network access is blocked unless explicitly allowed by the script’s metadata. The sandbox is enforced by the operating system’s process isolation features (e.g., Windows Job Objects, macOS sandbox profiles, or Linux namespaces).

### Q2 – I need to run a script that modifies the game’s memory. Will that work?

**A2** – Yes, but you must first install the *MemoryPatch* plugin. The plugin provides a safe interface to attach to a running process and write to its virtual address space. The plugin performs bounds checking and ensures that only the specified memory ranges are touched.

### Q3 – Can I share my scripts with teammates?

**A3** – Absolutely. Use the `export` command to create a JSON package containing all relevant scripts and metadata. Teammates can then import the package into their own environment with `import`. The package also includes a checksum for integrity verification.

### Q4 – How do I add a new plugin?

**A4** – Plugins are simple Python modules placed in the `plugins/` directory. Each plugin must expose a `register()` function that receives the main `PillarsContext` object. After adding the module, run `python pillars.py update` to register it. Refer to `plugins/README.md` for detailed API documentation.

### Q5 – My script fails to run on Linux but works on Windows. Why?

**A5** – Linux has stricter permission models and may require `chmod +x` on the script file. Additionally, the sandbox on Linux uses `chroot` and `seccomp`, which might block certain system calls. Check the log file for any “permission denied” or “blocked syscall” messages and adjust the script accordingly.

### Q6 – Is there a graphical interface?

**A6** – The current release focuses on a robust command‑line interface. However, the project architecture is designed to allow a lightweight GUI wrapper to be added in the future. Contributions in that area are welcome!

### Q7 – How do I report a bug?

**A7** – Open an issue on the GitHub repository and include:
1. The exact command you ran.
2. The relevant log snippet.
3. Your operating system and Python version.

We appreciate detailed reports as they help us reproduce and fix the problem faster.

---

## Contributing

We welcome all contributions, from bug fixes and documentation improvements to new plugins and scripts. Please follow these guidelines:

1. **Fork** the repository and create a feature branch.
2. **Write tests** for any new functionality.
3. **Run the test suite** locally: `pytest`.
4. **Submit a pull request** with a clear description of the changes.

All contributors must sign the Contributor License Agreement (CLA) that is automatically presented during the first pull request.

---

## License

PillarsOf‑Cheats is released under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- The open‑source community for inspiring a modular, extensible design.
- The developers of the sandboxing libraries that make safe execution possible.
- All early adopters who provided invaluable feedback during the beta period.

---