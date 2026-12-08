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
![alt text](Installation.png)
# 3. Confirm installation
Run the command:
```bash
exiftool -ver
```
![alt text](Verification.png)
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
![alt text](Directory.png)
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
![alt text](Listing.png)
This will list all files in the working directory and their properties.
Run the command
```bash
file *
```
![alt text](List2.png)
The output should list
- files(image,video and document)
- Their sizes and formats
# 7. Extract the metadata
# a. For the image
Run the command:
```bash
exiftool 'image name'
```
**Note:** The image name should be coppied in complete including the format like '.jpg' or '.png'
- The resulting information shows the available metadata for the image as shown below
![alt text](jpg1.png)
- investigation also includes geographical information that is: longitude and latitude
![alt text](jpg2.png)
# b. For the video
Run the command:
```bash
exiftool 'video name'
```
**Note:** The video name should be coppied in complete including the format like '.mp4' or '.mkv'
- The resulting information shows the available metadata for the video as shown below
![alt text](mp41.png)
- investigation also includes geographical information that is: longitude and latitude
![alt text](mp42.png)
# c. For the document
Run the command: 
```bash
exiftool 'document name'
```
**Note:** The document name should be coppied in complete including the format like '.doc' or '.pdf'
- The resulting information shows the available metadata for the document as shown below
![alt text](pdf1.png)
# 8. Extracting file metadata
- Metadata extracted from a file requires creating a .txt file that carries the information
# a. For the image
Run the command:
```bash
exiftool 'image name'>imagedata.txt
```
# b. For the video
Run the command:
```bash
exiftool 'video name'>videodata.txt
```
# c. For the document
Run the command:
```bash
exiftool 'document name'>documentdata.txt
```
![alt text](<extract data-1.png>)
Once done confirm that the data has been extracted to the relevant text files by running the command
```bash
ls -lh *txt
```
![alt text](confirmextract-1.png)
# 9. Metadata removal
Run the command :
```bash
exiftool -all= -o 'new file name' 'current file name'
```
![alt text](removal.png)
**Note:** When entering file names include the formats as shown below.
- The new file with the metadata removed is called first then the file being worked on follows.
- To confirm if successfully done check the metadata for the new file by running the command
```bash
exiftool 'new file name'
```
![alt text](removalresult.png)
- Also run the following command to check against the original file and compare the difference
```bash
exiftool 'Original file name'
```
![alt text](jpg1-1.png)
- **NOTE:** The sample above shows the image .jpg that i used to review metadata in step 7. The displayed result is only partial and the complete results can be viewed on the metadata view part.
# 10. Conclusion and Take aways
This forensics lab can be used for forensic research, personal research and evidence handling.
The process requires several **ethical considerations** including:
- Always work with copies and not the original files or data.
- Always keep clear documentation of chain of custody handling for all data
- Use write blockers to mantain data integrity
- Only investigate on data you own or have clear authorization to work on
- Metadata is used and created for every file and data we handle on a daily basis. It can be used to create and trace digital footprints. Professionals should be keen on the data they create and use digitally.
- **NOTE:** Because metadata can be altered or deleted be sure to trust the sources of any data you are trying to investigate.
