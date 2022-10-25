### Journal Entry - System Administration Tools #1

I opened the VM through viewportal and downloaded the sysinternals server programs. This has many different programs for server administration.

	There were a few different tools that I used in the lab, the first of which was Psinfo. This tool shows the general information about the system like the CPU, uptime, and owner. This would be helpful in the context of a server administrator because it would allow someone to quickly see general information about all computers.

A common theme with many of the programs was that a /? could be typed after the program name to bring up a help menu.

The Du command will show information about a disk or directory. When run, it will return the files, directories, and size of the files on the disk. There are also many switches with Du, additional instructions that change how the program runs.

I also figured out how to change numbers between decimal and hexadecimal. This was done with the tool Hex2dec. 

The first tool that I ran was called streams and when I ran it on du.exe it gave me an output that looked confusing. I believe it shows where the data is coming from when the file was made but I’m not sure. I was able to figure out what to do because when I ran just “streams” it gave me instructions. This tool could be useful to see the origin of files.

I ran a program called Accesschk which I think checks who has access to read and write the file. I put the program then the file for processes.txt after that. This program would be helpful to be able to see who has access to curtain files, especially on servers where you might want to restrict file access.
