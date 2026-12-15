# DATA-STORAGE

**A multilingual local database manager built with Python and SQLite.**

DATA-STORAGE is a lightweight terminal-based application designed to organize and manage local records through a minimalist black and red interface.

## Features

- Add, view and organize records.
- Search records by title.
- Edit and delete records.
- Create database backups.
- Portuguese, English and Spanish languages.
- Local SQLite database.
- Linux and Windows support.
- User-specific data storage.

## Supported Platforms

- Kali Linux
- Debian-based Linux distributions
- Windows 10 and Windows 11

## Requirements

- Python 3
- SQLite (included with Python's standard library)

No external Python packages are required.

## Installation — Linux

```bash
git clone https://github.com/fsociety654/DATA-STORAGE.git
cd DATA-STORAGE
chmod +x instalar.sh
./instalar.sh
```

Start the application:

```bash
data-storage
```

## Installation — Windows

1. Download or clone this repository.
2. Open the project folder.
3. Run `instalar.bat`.
4. Launch DATA-STORAGE using the generated launcher.

## Data Storage

All records are stored locally on the user's computer.

- Linux: `~/.local/share/DATA-STORAGE/`
- Windows: `%LOCALAPPDATA%\DATA-STORAGE\`

The database is not automatically uploaded to the internet.

## Languages

- Português
- English
- Español

## License

This project is distributed under the MIT License.

## Credits

**Created by fsociety654 — DK Society.**
