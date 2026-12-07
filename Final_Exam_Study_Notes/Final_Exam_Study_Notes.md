# Final_Exam_Study_Notes

## First set of Questions

### How to clone a GitHub repository 
- Install git first: `sudo apt update` then `sudo apt install -y git`
- Copy the repository URL from GitHub (green Code button)
- Run `git clone <url>`
- Your repo: `git clone https://github.com/slumpisaac/cis106.git`
- This creates a new folder named `cis106` in the folder you ran the command from. Move into it with `cd cis106`
- Check that it worked with `ls` and `git status`
- Note: the URL has one `/` after `github.com`, not two

### How to use the git commands
One-time setup (so your commits are labeled with your name):
- `git config --global user.name "slumpisaac"`
- `git config --global user.email "your-email@example.com"`

Typical workflow in your `cis106` repo:
- `git status` shows which files changed
- `git add lab1.md` stages a file (`git add .` stages everything)
- `git commit -m "Add lab 1 notes"` saves the staged changes with a message
- `git push` uploads your commits to https://github.com/slumpisaac/cis106
- `git pull` downloads new changes from GitHub
- `git log` shows the commit history

Full example:
```bash
cd cis106
touch lab1.md
git add lab1.md
git commit -m "Add lab 1 notes"
git push
```

### How to write a Markdown file that contains images and proper formatting
- `#` makes a heading (`##` and `###` make smaller headings)
- `bold` makes bold text
- `` `code` `` makes inline code
- `-` or `*` starts a bullet point
- Images use `![description](path/to/image.png)`
- Example from your notes: `![img](../../labs/lab4/q2.1.png)`
- The path is relative, so `../../` means go up two folders before finding `labs/lab4/`
- Create the file with `touch lab1.md` and open it in a text editor

### How to convert a Markdown file to PDF
- One common way is `pandoc`: `sudo apt install -y pandoc texlive-latex-base`
- Then run `pandoc lab1.md -o lab1.pdf`
- Another option is a VS Code extension that exports Markdown to PDF. Use whichever method your class showed.

## How to compress (zip) a directory/folder in Debian
- Install zip: `sudo apt install -y zip`
- Compress a folder: `zip -r CIS_106.zip CIS_106`
- `-r` means recursive, so it includes everything inside the folder
- Unzip it later: `sudo apt install -y unzip`, then `unzip CIS_106.zip`

## What are Absolute paths and relative paths?

Absolute path: starts at `/` (the root directory) and works from anywhere.
- `cd /home/isaac/projects/report`
- Create a file with an absolute path: `touch /home/isaac/Documents/lab1.md`
- Create a directory with an absolute path: `mkdir /home/isaac/Documents/CIS_106`

Relative path: starts from the folder you are currently in, so it does not begin with `/`.
- `cd projects/report` (from `/home/isaac`, this goes to `/home/isaac/projects/report`)
- Create a file with a relative path: `touch Documents/lab1.md` (from `/home/isaac`)
- `cd ..` goes to the parent directory, and `cd ../..` goes up two levels
- `.` is the current directory, and `~` is your home directory

Tip: run `pwd` to see where you are, which tells you what a relative path will mean.

## How to work with the manual pages (man command)?
- `man <command>` opens the full manual for a command
- Example: `man ls` or `man free`
- If you get "man: command not found," install it: `sudo apt install man-db`
- Moving around inside a man page:
- `Space` goes down one page, `b` goes back one page
- `Up` and `Down` arrows scroll line by line
- `q` quits and returns to the terminal
- Other ways to get help:
- `whatis <command>` gives a one-line description (example: `whatis free`)
- `<command> --help` shows a quick summary of options
- `tldr <command>` and `cheat <command>` show quick examples

## How to parse (search) for specific words in the manual page
- Inside a man page, type `/word` and press Enter (example: `/human`)
- Press `n` to jump to the next match
- To search across all man pages by keyword: `man -k <keyword>` or `apropos <keyword>`
- Example: `man -k memory`

## How to redirect output (>, >>, and |)
- `>` sends output into a file. If the file exists, it is overwritten. If it doesn't exist, it is created.
- `ls -l /home/isaac > /home/isaac/note1.md`
- `>>` appends output to the end of a file without erasing what is there.
- `date >> /home/isaac/note1.md`
- `|` (pipe) sends the output of one command into another command.
- `ls /home/isaac/*.md | wc -l`

## How to append the output of a command to a file
- Use `>>`: `command >> file`
- Examples:
- `echo "New line" >> /home/isaac/note1.md` adds a line to the end of the file
- `cat /home/isaac/note2.md >> /home/isaac/note1.md` adds the contents of one file to the end of another
- `date >> /home/isaac/note1.md` adds the current date and time
- If the file doesn't exist, `>>` creates it.
- Careful: `>` overwrites and `>>` appends.

## How and when to redirect the output of a command to another (pipes)
- A pipe `|` takes the output of the command on its left and uses it as the input of the command on its right.
- Format: `command1 | command2 | command3`
- When to use it: when you want to chain small commands together without making temporary files.
- Examples:
- `cat /home/isaac/note1.md | grep Linux | sort` finds lines containing `Linux`, then sorts them
- `head -n 10 notes7.txt | tail -n 6` shows lines 5 through 10 of the file
- `cut -d':' -f1 /etc/passwd | sort -u | wc -l` counts the unique usernames on the system
- `ls | wc -l` counts the files in the current directory

## How to use echo and output redirection to create a new file that contains some text
- `echo "Hello, Linux!" > /home/isaac/note3.md` creates `note3.md` in `/home/isaac` containing `Hello, Linux!`
- Check it with `cat /home/isaac/note3.md`
- Add more text with `echo "Second line" >> /home/isaac/note3.md`
- Warning: running the `>` version again on an existing file overwrites it.

## How to use wildcards (for copying and moving multiple files at the same time)
Wildcards are shell patterns that let one pattern match many filenames. The shell expands them before the command runs.

- `*` means zero or more characters. Example: `cp *.jpg backup/` copies all `.jpg` files
- `?` means exactly one character. Example: `mv img?.png pics/` moves `img1.png` and `img2.png`, but not `img10.png`
- `[abc]` means one character from the set. Example: `ls file[123].txt` matches `file1.txt`, `file2.txt`, `file3.txt`
- `[a-z]` means one character in a range. Example: `rm log[1-5].txt` removes `log1.txt` through `log5.txt`
- `[!abc]` means one character NOT in the set. Example: `cp [!.]* backup/` copies files that don't start with a dot

More examples for copying and moving:
- `mv [fhns]*.html components/` moves `footer.html`, `header.html`, `navbar.html`, and `sidebar.html`
- `ls *.txt` lists `notes.txt` and `todo.txt`, but not `photo.jpg`
- Gotcha: if nothing matches, some commands get the literal pattern (`ls *.xyz` complains the file doesn't exist).

## How to use brace expansion (for creating entire directory structures in a single command)
- `{a,b,c}` builds several names from one pattern. A comma separates siblings, and a `/` goes one level deeper.
- `mkdir -p` creates parent directories, and `-v` prints each directory as it's created.

Every combination:
```bash
mkdir -pv assets/{imgs,video}/{large,small}
```
Creates `assets/imgs/large`, `assets/imgs/small`, `assets/video/large`, `assets/video/small`.

Nested branches:
```bash
mkdir -pv project/site/{old,new}/{code/{scripts,markup},assets/{imgs,mp3,mp4}}
```
Inside both `old` and `new`, it creates `code/scripts`, `code/markup`, `assets/imgs`, `assets/mp3`, `assets/mp4`.

Several top-level directories:
```bash
mkdir -pv {app,components,data,pages,assets/{css,images},config/deploy}
```

## How to create a simple "hello world" shell script
1. Open the terminal (Activities, type "Terminal," press Enter)
2. Create the file: `touch hello.sh`
3. Open it in an editor: `nano hello.sh`
4. Type:
```bash
#!/bin/bash
echo "Hello, World!"
```
5. Save and exit nano: `Ctrl + O`, Enter, then `Ctrl + X`
6. Make it executable: `chmod +x hello.sh`
7. Run it: `./hello.sh`

- The first line `#!/bin/bash` tells the system to run the script with bash.
- You can also run it with `bash hello.sh` without `chmod`.
- If you lose the file, find it with `find ~ -name "hello.sh"`.

## How to use variables in a shell script
Your notes cover how variables work in the shell, and the same rules apply inside a script:
- Give a variable a value with `=` and no spaces: `name="Isaac"`
- Use it by putting `$` in front of the name: `echo "Hello, $name"`
- Environment variables are made by the system, like `HOME`, `PATH`, and `USER` (`echo $HOME`)
- User-defined variables are ones you make yourself. Add `export` if child processes need them: `export course`

Example script (the script layout is standard, not from your notes):
```bash
#!/bin/bash
name="Isaac"
course="CIS 165"
echo "Hello, $name"
echo "Welcome to $course"
echo "Your home directory is $HOME"
```

## Commands

### awk
- Definition: processes text by splitting each line into fields (columns), then printing or filtering them.
- Syntax: `awk 'pattern { action }' file`
- `$0` is the whole line, and `$1`, `$2`, `$3` are the first, second, and third fields
- Examples:
- `awk '{ print $1, $2 }' /home/isaac/note1.md` prints the 1st and 2nd words of every line
- `awk '/Linux/ { print NR ": " $0 }' /home/isaac/note1.md` prints each line containing `Linux` with its line number

### cat
- Definition: views, combines, or creates files right in the terminal.
- Syntax: `cat [options] file...`
- `-n` numbers all lines, `-b` numbers only non-blank lines, `-s` squeezes multiple blank lines into one
- Examples:
- `cat notes7.txt` prints the whole file
- `cat notes1.txt notes2.txt notes3.txt` displays all three files one after another
- `cat -n notes7.txt` prints the file with line numbers
- `cat /home/isaac/note2.md >> /home/isaac/note1.md` appends one file to another

### cp
- Definition: copies files or directories from one location to another, leaving the original in place.
- Syntax: `cp [options] source destination`
- `-r` copies a directory and everything inside it
- Examples:
- `cp lab1.md Downloads/` copies a file into the Downloads folder
- `cp lab1.md lab2.md Downloads/` copies multiple files at once
- `cp -r CIS_106 Downloads/` copies the full directory and its contents
- `cp *.jpg backup/` copies all `.jpg` files using a wildcard

### cut
- Definition: pulls out parts of each line, like a column from a CSV file or the first few characters.
- Syntax: `cut [options] file`
- `-d 'X'` sets the delimiter to X (default is Tab)
- `-f LIST` selects fields (columns)
- `-c LIST` selects character positions
- Examples:
- `cut -d',' -f1 data.csv` shows the 1st column of a CSV file
- `cut -d':' -f1 /etc/passwd` lists all the usernames on the system

### grep
- Definition: searches a file or input for lines that match a pattern.
- Syntax: `grep [options] pattern file`
- `-i` ignores upper and lower case
- `-v` shows lines that do not match
- `-n` shows the line number of each match
- Examples:
- `grep Linux /home/isaac/note1.md` prints every line containing `Linux`
- `grep -in "linux" /home/isaac/note1.md /home/isaac/note2.md` finds `linux` in any case in both files, with line numbers
- `cat /home/isaac/note1.md | grep Linux | sort` uses grep in a pipe
- `grep Linux /home/isaac/note1.md > /home/isaac/note2.md` saves only the matching lines to a file

### head
- Definition: shows the beginning of a file. By default it shows the first 10 lines.
- Syntax: `head [options] file`
- `-n N` shows the first N lines
- `-c N` shows the first N bytes
- `-n -N` shows everything except the last N lines
- Examples:
- `head notes7.txt` prints the first 10 lines
- `head -n 3 notes7.txt` prints only the first 3 lines
- `head -n 10 notes7.txt | tail -n 6` shows lines 5 through 10

### ls
- Definition: shows what files and folders are inside a folder.
- Syntax: `ls [options] [path]`
- `-l` long format, `-a` shows all files including hidden ones, `-h` human-readable sizes
- Examples:
- `ls` lists the current directory
- `ls -l` shows details
- `ls -a` shows hidden files
- `ls -lh` shows details with readable sizes
- `ls *.txt` lists only `.txt` files

### man
- Definition: displays the manual page for a command.
- Syntax: `man <command>`, or `man -k <keyword>` to search all pages
- Examples:
- `man ls` opens the manual for `ls`
- `man free` opens the manual for `free`
- `man -k memory` searches all man pages for "memory"
- Inside a page: `/word` searches, `n` goes to the next match, `q` quits

### mkdir
- Definition: creates one or more new directories.
- Syntax: `mkdir [options] directory...`
- `-p` creates parent directories as needed, `-v` prints each directory as it's created
- Examples:
- `mkdir CIS_106` creates a directory named `CIS_106`
- `mkdir folder1 folder2` makes two separate folders
- `mkdir -p CIS_106/Labs/lab1` creates a nested path in one command
- `mkdir -pv assets/{imgs,video}/{large,small}` uses brace expansion

### mv
- Definition: moves files to another location or renames them.
- Syntax: `mv source destination`
- Examples:
- `mv lab1.md lab2.md` renames `lab1.md` to `lab2.md` (if no `lab2.md` exists yet)
- `mv lab1.md ~/Downloads/` moves the file to another directory
- `mv lab1.md lab2.md ~/Downloads/` moves both files into Downloads
- `mv img?.png pics/` moves several files using a wildcard

### tac
- Definition: `cat` spelled backwards. It prints a file with the last line first.
- Syntax: `tac file`
- Examples:
- `tac notes7.txt` prints the last line first and the first line last
- `tac notes1.txt notes2.txt` shows `notes1.txt` backwards, then `notes2.txt` backwards (file order stays the same)

### tail
- Definition: shows the end of a file. By default it shows the last 10 lines.
- Syntax: `tail [options] file`
- `-n N` shows the last N lines
- `-n +N` starts at line N and shows everything to the end
- `-f` follows the file as it grows (useful for live logs)
- Examples:
- `tail notes7.txt` prints the last 10 lines
- `tail -n 3 notes7.txt` prints only the last 3 lines
- `tail -n +5 notes7.txt` prints from line 5 to the end

### touch
- Definition: creates a new empty file, or updates the access and modification timestamps of an existing file without changing its content.
- Syntax: `touch file...`
- Examples:
- `touch lab1.md` creates an empty file
- `touch lab1.md lab2.md lab3.md` creates three files at the same time
- `touch lab1.md` on an existing file updates its timestamp

### tr
- Definition: translates or deletes characters from input. It reads from a pipe or redirect, not from a filename.
- Syntax: `tr [options] set1 [set2]`
- `-d` deletes characters, `-s` squeezes repeated characters into one
- Examples:
- `echo "hello" | tr 'a-z' 'A-Z'` outputs `HELLO`
- `echo "hello world" | tr -d 'o'` outputs `hell wrld`
- `echo "a    b" | tr -s ' '` squeezes the repeated spaces into one
- `cat notes7.txt | tr 'a-z' 'A-Z'` converts a file's text to uppercase

### tree
- Definition: displays directories and files as an indented tree structure. It may not be installed by default.
- Install and verify (from your notes):
- `sudo apt update` then `sudo apt install tree`
- `which tree` shows `/usr/bin/tree` if it's installed
- `tree --version` shows the version number
- Syntax: `tree [options] [directory]` options below are
- `-a` shows hidden files, `-L N` limits the depth to N levels, `-d` shows directories only
- Examples:
- `tree` shows the current directory as a tree
- `tree -L 2` shows only two levels deep
- `tree CIS_106` shows the tree for a specific directory
- `tree -d` shows only directories