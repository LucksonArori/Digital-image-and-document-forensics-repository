# Digital image and document forensics repository
Digital footprint investigation through image, video and document metadata extraction and anylisis using Kali Linux
# Project description
A practical digital forensics investigation that shows how to extract, analyse and interpret image, video and document metadata using Kali Linux with the tool ExifTool.
This project explores how metadata can reveal valuable digital footprints including but not limited to timestamps, device information, file properties and potential geographical data. These data supports digital investigations, analysis and evidence investigation
# Practical Guide
This practical demonstration shows how to investigate digital files by extraction and examination of embedded metadata to understand their properties and identify potential forensic information
# Objectives
By the end of this practical example you should:
1. Understand digital footprints and metadata of multimedia files and documents
2. Identify file properties using Kali
3. Install and use exiftool to extract metadata
4. Examine and analyse file information to identify possibly relevant information including but not limited to:
- Notable dates
- Device information
- GPS information
- File properties like ownership and size
5. Interpret identified data effectively
6. Remove metadata from sample files
7. Document and present your findings and observations
# Tools
- Operating system- Kali linux
- Tool- ExifTool
- Topic- Digital forensics
- Data- Images, Videos and Documents.
# Ethical considerations
Only work with legally obtained files and with full authorisation to investigate them. Handle the evidence obtained responsibly to maintain data privacy and integrity.
# Guide
# 1. Start Kali
- Start your kali virtual or physical machine.
- Log into your account.
- Open the terminal.

# 2. Install ExifTool
Run the following commands on your terminal.
Note: Kali is case sensitive and panctuations must be correct. 
Sudo commands will require root password.
```bash
sudo apt install libimage-exiftool-perl -y
```
# 3. Confirm installation
Run the command:
```bash
exiftool -ver
```
If the installation was successful it should display the installed version.
# 4. Create a working directory
Create a directory to us e as the working space for the pracrical on tour desktop.
- Move to the desktop
```bash
cd Desktop
```
create the directory
```bash
mkdir Forensics_lab
```
move to the Forensics_lab directory
```bash
cd Forensics_lab
```
create another directory called samples
```bash
mkdir samples
cd samples
```
# 5. Add the sample files
- One image
-One video
- one document
**Note** Use files you own or have full authorisation to use. 
- Transfer the files to the directory **samples** using the file manager.
# 6. Verify and identify the sample files
Run the command
```bash
ls -lh
```
This will list all files in the working directory and their properties.
Run the command
```bash
file *
```
The output should list
- files(image,video and document)
- Their sizes and formats
# 7. Extract the metadata