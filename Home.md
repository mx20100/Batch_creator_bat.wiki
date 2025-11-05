# Welcome to the Batch_creator_bat wiki!

## Usage:
- Download the exe file from the latest releases page.
- Drag that file into the folder with the stl files and xlsx/xlsm file. 
- Open it and keep an eye on the converter page that opens up.

If any errors come up, take a look at the logs the converter shows and fix the issues described.

The converter will split up zip files and intelligently fix the splitting in the csv and stl files themselves so the 1GB limit of the uploader is never reached.
STL files are only allowed to have the following characters: "A-Z", "a-z", "1-9" and "_". The converter will replace any non compatible characters with underscores and avoid double underscores.

The converter will use the name of the xlsx file as the name of the zip folder and include material name in the zip folder name as well. 
### Example:
xlsx file is named 20251105_B2 and material folder is called PA12_White. The zip folder will be called 20251105_B2_PA12_White
### Things to keep in mind
* Folders containing stl files must have the same name as the materials of those stl files.
* If stl files are missing, yet mentioned in the csv file, that row will be removed from the csv file.
* Different zip folders will be made for different materials.
* The Excel file can contain multiple batch names and materials.
* The converter groups rows by (batch, material) combination.
* For each unique pair, it looks for a subfolder matching the material name.

The folder structure needs to be one of the following:

Multi material jobs:
```📁 JobFolder
├── 20251105_B2.xlsx
├── 📁 PA12_WHITE
│   ├── part_001.stl
│   ├── part_002.stl
│   └── ...
├── 📁 PA12_BLACK
│   ├── part_050.stl
│   ├── part_051.stl
│   └── ...
```
Single material jobs:
```📁 JobFolder
├── 20251104_19BIC.xlsx
└── 📁 PA12_WHITE
    ├── part_001.stl
    ├── part_002.stl
    └── ...
```