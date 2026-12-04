# Security-journey
Day 1 -  19/11/2026 Goal: AI security
Today: GitHub set up, starting OverTheWire Bandit

19/11 – Bandit level 2 reached.
- Level 1→2: "-" means stdin for most commands; use ./- to refer to a file named "-".
- SSH format: user@server -p 2220 (dot vs @ mistake cost me 2 min).

20/11 – Level 2→3:
- filenames with spaces → escape with "\ " or use quotes; Tab autocomplete does it automatically.
-  A trailing \ means "line continues."

20/11 – Level 3→4: 
- hidden files start with "." → ls -a shows them; options combine (-la). 
- Permissions: -rw-r----- = owner rw, group r, others nothing. Group membership decides access.

 20/11 – Level 5→6: find (hardest level so far)

### Structure
find <where> <condition> <condition> ...
- where: . = current folder + ALL subfolders (recursive)
- conditions are combined with AND by default

### Most useful conditions
- -type f        → only files (d = only directories)
- -name "x*"     → by name, wildcards allowed (use quotes)
- -size 1033c    → exact size in BYTES (c = bytes!)
    - +1000c = bigger than, -1000c = smaller than
    - b = 512-byte blocks (default!), k = KB, M = MB, G = GB
- -readable      → I can read it
- -executable    → it can be executed
- ! <condition>  → NOT (e.g. ! -executable)
- -user bandit7 / -group bandit6 → by owner/group

### Combining with other commands
- -exec file {} +       → run 'file' on every result ({} = the result)
- | grep text           → pipe: send output to grep, keep matching lines
- 2>/dev/null           → hide error messages (e.g. "Permission denied")

### Full solution pattern
find . -type f -size 1033c ! -executable -exec file {} + | grep text

### Lessons
- read the level conditions → translate each one into a find option
- size without a unit letter is NOT bytes
- find gives full paths → cat ./folder/.file (folder/file)
- ./ only needed for names starting with "-" or to run scripts

_## 21/11 – Level 6→7: searching the whole server_

### Situation
- Home folder empty → password is "somewhere on the server"
- Clue: when ls shows nothing useful, switch from exploring to searching

### Command pattern
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
- /                → search the ENTIRE filesystem (root)
- -user bandit7    → file owner
- -group bandit6   → file group
- -size 33c        → exactly 33 bytes (c = bytes!)
- 2>/dev/null      → hide error messages
    - 2 = error output (stderr), > = redirect, /dev/null = "trash can"

### Then
cat /full/path/from/find   → copy the path find gives you

### Mistakes I made
- cd./ → needs a SPACE: cd ./
- . = current folder; cd . / cat . / ls . all point to the same place
- I explored my home folder instead of reading the level hints first

### Lesson
Read the level → list the properties → 1 property = 1 find option.
I don't need to remember everything, I need to know where my notes are.

## 24/11 – Bandit level 7→8 + networking day

### Bandit 7→8
grep millionth data.txt
- grep searches inside a file and prints only matching lines
- no need to open a huge file: search it

### Networking (modules 3, 14, 15)
- OSI model: 7 layers; TCP/IP model: 4 layers
- Layer 4 (transport): TCP = reliable (3-way handshake SYN → SYN-ACK → ACK), UDP = fast, no guarantee
- Ports: HTTP 80, HTTPS 443, DNS 53, DHCP 67/68, SSH 22, FTP 20/21, SMTP 25
- Exercises 14.8.1 / 15.4.8: not fully correct → redo Saturday



## 27/11 – Bandit level 8→9: finding the unique line

### Goal
The password is the only line in data.txt that appears exactly once.

### Solution
sort data.txt | uniq -u

### How it works
- sort data.txt → puts lines in alphabetical order, so identical lines end up next to each other
- | (pipe) → sends the sorted output to the next command
- uniq -u → shows only lines that appear exactly once (-u = unique)

### Why separately didn't work
- sort alone → shows all lines, duplicates included
- uniq alone → only compares ADJACENT lines; in an unsorted file duplicates are scattered
- uniq without -u → shows one copy of every line, not just the unique one

### Mistakes I made
- cd data.txt → cd only works on folders, not files
- grep = data.txt → grep searches for a word; this level isn't about a word, it's about counting

### Lesson
Small commands chained with | can do what no single command can.
Read the goal carefully: "appears once" = counting, not searching.


## 04/12 - Bandit level 9->10

docs(bandit): complete level 9 → 10

- Learned that grep only reports "Binary file matches" on binary files
- Used `strings` to extract the human-readable text from data.txt
- Piped the output into grep to filter for the line with repeated '='
- Takeaway: combine small tools with pipes instead of forcing one command
