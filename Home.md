# AM-Flow Converter

A fast, RAM-based tool that converts AM-Flow Excel batch sheets into upload-ready ZIP archives.
Designed for internal use by AM-Flow colleagues.

## Download (EXE)

You can find the executable in the repository’s Releases section.

Go to: Repository → Releases → Download “AM-Flow Converter.exe”

## Overview

The AM-Flow Converter automates the process of turning a batch Excel file and a collection of STL files into properly structured ZIP archives accepted by AM-Vision, AM-Quality, and AM-Sort.

## The converter:

Reads and cleans the Excel file

Builds an in-memory meta.csv

Validates and fixes filenames, extensions, and data

Scans STL files in root and subfolders

Creates ZIP archives up to a maximum of 900 MB

Writes all ZIP files to the root folder

Runs with no temporary output except the final ZIPs

Everything else is handled in memory (RAM).

## Key Features
Fast and Efficient

ZIP creation typically runs at 600–750 MB/s

Uses ZIP_STORED for maximum speed

Uses RAM for most temporary operations

Intelligent Processing

Auto-detects and removes empty Excel sheets

Auto-fixes missing .stl extensions

Auto-corrects empty/zero copy values

Sanitizes invalid filenames automatically

Flexible Folder Support

Works with all common AM-Flow folder layouts, including mixed layouts.

Clean and Safe

No leftover temporary files

Real-time progress logging in the GUI

Built-in cancellation support

## Supported Folder Structures
### STLs in the root folder

Example:

batch1.stl

batch2.stl

Excel file in the same folder

### STLs in subfolders

Example:

/PA12_BLUE/part1.stl

/TPU/part2.stl

### Mixed root + subfolders

Example:

loosePart.stl

/PA11_BLACK/partA.stl

### Multiple materials

Any number of subfolders are supported as long as they contain STL files.

Ignoring unrelated folders

Folders without STL files are skipped automatically.

## How It Works
### 1. Excel → meta.csv (in RAM)

First non-empty visible sheet is used

Empty sheets removed automatically

Excel is cleaned and processed fully in memory

meta.csv is never written to disk

### 2. Validation

Required columns checked

Missing .stl added

Invalid filenames sanitized

Copies default to 1 if missing

### 3. STL Scanning

Root folder checked

All subfolders checked

All STL files collected before zipping

### 4. Packaging

Separate ZIP sets per subfolder

Additional ZIP set for root-level STLs

Archives split automatically at 900 MB max

meta.csv embedded into each ZIP

ZIPs are always written to the root batch folder

## How to Use the Converter

Create a new folder

Place your Excel sheet inside

Place STL files in either:

The root folder

Subfolders

Or both

Run AM-Flow Converter.exe inside that folder

The tool runs automatically and places all ZIPs in the root.

### Output Example

The converter might generate files such as:

20250101_01_PA12_BLUE_part1.zip

20250101_01_PA12_BLUE_part2.zip

20250101_01_root_part1.zip

Subfolder archives are named after the folder.

## Troubleshooting
### The converter says “No Excel file found.”

Ensure the Excel file is in the same folder as the converter.

### ZIP files appear inside a subfolder

Make sure you're using the latest release; all ZIPs should now be written to the root folder.

### The converter freezes

Use the Cancel button, then restart. Issues can occur with huge Excel files containing empty sheets.

## Suggestions or Improvements

If you’d like more functionality or notice something unusual, feel free to reach out to Max or open an issue in the repository.