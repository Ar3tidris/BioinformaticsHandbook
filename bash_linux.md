# Chapter 1: Bash/Linux Basics

## What is Bash?
Bash is a command-line interface used in Linux and macOS to interact with your computer by typing commands. It is widely used in bioinformatics for running scripts and processing large datasets.

## Navigating the File System
pwd - Show current directory
ls - List files
cd folder_name - Enter a folder
cd .. - Go up one level
cd ~ - Go to home directory

## Working with Files
mkdir folder_name - Create a folder
touch file.txt - Create an empty file
cp file.txt copy.txt - Copy a file
mv file.txt folder/ - Move or rename a file
rm file.txt - Delete a file (permanent!)

## Viewing Files
cat file.txt - Print file contents
head file.txt - Show first 10 lines
tail file.txt - Show last 10 lines
wc -l file.txt - Count lines

## Useful Shortcuts
Tab - Auto-complete names
Up/Down arrows - Scroll command history
Ctrl + C - Cancel a command
Ctrl + L - Clear the screen

## Searching
grep "word" file.txt - Search for a word
grep -i "word" file.txt - Search case-insensitive

## Redirecting Output
> - Save output to a file (overwrites)
>> - Append output to a file
| - Pipe output from one command to another

Example: grep "gene" file.txt > results.txt

## File Permissions
chmod +x script.sh - Make a script executable
chmod 755 file - Set read/write/execute permissions

## Running Scripts
bash script.sh - Run a bash script
./script.sh - Run an executable script

## Compression and Archives
gzip file.txt - Compress a file
gunzip file.txt.gz - Decompress a file
tar -xvf archive.tar - Extract a tar archive

## Downloading Files
wget URL - Download a file from the internet
curl -O URL - Alternative download command

## Checking System Resources
top - Show running processes
df -h - Show disk space
du -sh folder/ - Show folder size


## Comparing Files
diff file1.txt file2.txt - Compare two files and show the differences between them.
## Counting Words and Bytes
wc -w file.txt - Count the number of words in a file
wc -c file.txt - Count the number of bytes in a file
## Viewing File Information
ls -lh file.txt - Display file information and size in an easier-to-read format
stat file.txt - Display detailed information about a file including its size and permissions



## Loops
```bash
for file in *.fasta; do
    echo "Processing $file"
done
```
## If / Else
```bash
if [ -f file.txt ]; then
    echo "File exists"
else
    echo "File not found"
fi
```
## More Archive Options
```bash
tar -czvf archive.tar.gz folder/    # Create a compressed archive
zip -r archive.zip folder/          # Create a zip file
unzip archive.zip                   # Extract a zip file
```


