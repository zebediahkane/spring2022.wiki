# Volatility lab journal

This lab was about accessing the data that is stored in computer RAM. The first step I took was to download the vol software for the link. There was a warning when I tried to download it, but there is a selection to download anyway. 

	I opened the file location once it had finished downloading and extracted it to the memory-images folder. I opened cmd by typing cmd in the address bar of the new folder I created. This made cmd open up to my current directory. 

	By running the vol command pslist it shows the list of processes that were running when this memory dump was completed. This gave me a list and I was able to locate firefox.exe. Firefox had 189 handles and a Process ID of 3276. 

	By running the vol command cmdline I was able to see the fill path to the programs running, and I once again located firefox.exe. Firefox was located at “C:\Program Files\Mozilla Firefox\firefox.exe”. 

	The hashdump command lets you see the hashed passwords for all users on the computer. It is not in plain text so it can not easily be read, but it can be cracked.

	It was a bit more complicated to extract Firefox from memory. The first step was to create a new Firefox directory. Then I ran a long command in which I included the PID for Firefox. After that was done I was able to list the new Firefox directory.
	
	After this I ran vol.exe -h to get the help menu and then ran another command from the list, ssdt. The first time it did not work with just the command and it gave me the error “'ssdt' is not recognized as an internal or external command, operable program or batch file.” I believe this is because it first needed the vol.exe before it. After I tried using the command with the vol.exe it needed more arguments and gave me the error “ERROR   : volatility.debug    : Please specify a location (-l) or filename (-f)”. I added a -l to the end and it said I needed more arguments for that so I added a route to firefox.exe. I am pretty sure it then worked.
