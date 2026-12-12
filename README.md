# Downloads Folder Organizer

A lightweight Python utility (in progress) that automatically organizes files in your `Downloads` directory into clean folders based on file type.

> **Status:** Work in progress — currently building out the core file-sorting logic in `main.py`.

## Goal

Keep a cluttered `Downloads` folder tidy by scanning files and moving them into extension-based subfolders:

| Category | Example Extensions |
| --- | --- |
| `Images` | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.svg` |
| `Documents` | `.pdf`, `.docx`, `.txt`, `.md`, `.csv`, `.xlsx` |
| `Archives` | `.zip`, `.tar`, `.gz`, `.rar`, `.7z` |
| `Media` | `.mp4`, `.mkv`, `.mp3`, `.wav`, `.flac` |
| `Installers` | `.exe`, `.msi`, `.dmg`, `.deb`, `.AppImage` |
| `Other` | Everything else |

## Roadmap

- [ ] Scan the target `Downloads` directory safely without touching subfolders
- [ ] Move files into category folders (creating folders on demand)
- [ ] Handle duplicate filenames without overwriting existing files
- [ ] Support dry-run mode (`--dry-run`) and custom target paths
- [ ] Package as a standalone executable

## Usage (Planned)

```bash
python3 main.py
```

## License

Licensed under the [GNU General Public License v2.0](./LICENSE).
