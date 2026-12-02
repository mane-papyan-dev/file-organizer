# File Organizer

A small Python tool that organizes the files in a folder. It looks at each file's extension, creates a folder for that extension, and moves the file into it.

## Features

- Takes one or more folders as input
- Groups files by extension (for example `pdf`, `jpg`, `txt`)
- Creates the extension folders automatically
- Puts files without an extension into a folder called `No extension`
- Never overwrites files: duplicates are renamed (`photo.jpg` becomes `photo_1.jpg`)
- Skips the script itself if it is inside the folder
- Checks that the folder exists before doing anything
- Only needs the Python standard library

## Requirements

- Python 3.8 or newer
- No extra packages needed

## How to run

Pass the folder you want to organize as an argument:

```bash
python main.py <folder>
```

You can also organize several folders at once:

```bash
python main.py <folder1> <folder2>
```

If the path has spaces, put it in quotes:

```bash
python main.py "C:\Users\Mane\Downloads"
```

## Example

Before:

```
Downloads/
├── report.pdf
├── notes.txt
├── photo.jpg
├── resume.pdf
└── LICENSE
```

After running `python main.py Downloads`:

```
Downloads/
├── pdf/
│   ├── report.pdf
│   └── resume.pdf
├── txt/
│   └── notes.txt
├── jpg/
│   └── photo.jpg
└── No extension/
    └── LICENSE
```

## Duplicate files

If a file with the same name is already in the target folder, the new file gets a number added to its name:

```
jpg/
├── photo.jpg
├── photo_1.jpg
└── photo_2.jpg
```

## Messages

| Message | Meaning |
|---|---|
| `No parameters provided.` | You ran the script without a folder |
| `Invalid folder name.` | The path doesn't exist or is not a folder |

## Notes

- Only files directly inside the folder are moved. Existing subfolders and their contents are left alone.
- Folder names match the extension exactly, so `JPG` and `jpg` end up in separate folders.
- Files like `archive.tar.gz` are sorted by the last extension (`gz`).
- Hidden files such as `.gitignore` have no extension, so they go into `No extension`.

## Project structure

```
.
├── main.py
└── README.md
```
