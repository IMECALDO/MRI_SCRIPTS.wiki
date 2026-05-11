# General Logbook
General Logbook of everything related to Linux, cluster management, (f)MRI analysis

## GENERAL – Functions
`ls` - list  
`cat <file_input>` - show txt  
`rm <file_input/path>` - remove  
`mv <file_input> <file_output>` - move  
`cp <file_input> <file_output>` - copy  
`ls -l` - show permissions  
`grep "string" <file_input>` - look for string in files  
`zip <file_input.zip> <files_input>` – zips files  
`unzip <file_input.zip>` – unzips file  
`browse file.html` – opens file in browser  
`r` - recursive  
`&` - run in background  
`ls <path> | wc -l` – prints number of files  
`du -h --max-depth=1` – print amount of space each folder occupies  
`tail -n 1 <file_input>` - print last line of a file  
`df -l` - show space in disk  
`du -sh <path>` - space of a folder   
`nano script_name.sh` - opens built in text editor   
`python3 -m json.tool file.json` – checks that .json file is valid  

## To remount an external hard disk
sudo mount -t drvfs E: /mnt/e