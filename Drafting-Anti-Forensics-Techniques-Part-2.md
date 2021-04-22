What happens when a file is deleted in Windows?

Remember that nothing truly disappears, it just cannot be seen under all circumstances.

The critical question is whether or not the original location has been overwritten or not.
FAT File System:

The OS replaces the first letter of a deleted file name with a hex byte code: E5h (E5h is a special tag that indicates that the file has been deleted)

The corresponding cluster of that file in FAT is marked as unused, although it will continue to contain the information until it is overwritten

NTFS File System:

When a user deletes a file, the OS marks the file as deleted in the master file table (MFT) The clusters allocated to the deleted file are marked as free in the $BitMap ($BitMap file is a record of all used and unused clusters) The computer now notices those empty clusters and avails that space for storing a new file The deleted file can be recovered if the space is not allocated to any other file

Note: On a Windows system, performing normal Delete operation sends the files to the Recycle Bin. Whereas performing the Shift+Delete operation bypasses the Recycle Bin.

Windows Recycle Bin - FAT vs. NTFS

1. Deleted files in older FAT file system (Windows 98 and prior) are stored
	in Drive:\RECYCLED whereas in NTFS file system (Windows 2000, XP, NT)
	these are stored in Drive:\RECYCLER folder

2. All recycled files on a FAT system are dumped into a single C:\RECYCLED
	directory, whereas in an NTFS system, these are categorized into
	directories named C:\RECYCLER\S-.... (prior to Windows Vista)
	and post Vista, C:\$Recycle.Bin\S-.... based on the user's SID

3. There is no size limit for Recycle Bin in Vista and later versions of Windows whereas in older versions it was limited to a maximum of 3.99 GB Windows Vista and later OS's rename the files stored in the Recycle Bin as $Ry.ext, whereas in older versions of Windows, it used to be Dxy.ext.

In this naming process, “x” represents the drive name, “y” a sequential number starting from 0, and “.ext” being the original file’s extension such as .doc, .docx, .pdf, etc.

When a user deletes a file or folder, the OS stores all the details of the file such as its complete path, including the original file name, in a special hidden file called “Info” or “Info2” in the Recycle Bin folder. The OS uses this information to restore the deleted file to its original location. The Recycled hidden folder contains files deleted from My Computer, Windows Explorer, and some Windows applications.

Check out the following example: (Windows XP)

Dh3.pdf = (h drive, fourth file deleted, a .pdf file)

INFO file path: C:\Windows\Desktop\ITPROtv.pdf

Check out the following example: (Windows 10)

$R7.pdf=(eighth file deleted, a .pdf file)

What to do if the recycle bin seems to have stopped working:

If the Recycle Bin is not working or damaged, then delete the hidden INFO file from the Recycled folder and restart Windows to re-create the INFO file; this will enable you to access the deleted files in the Recycle Bin.

The steps to delete the INFO file:

1. Open a command prompt window (with administrative rights)
2. Type cd C:\RECYCLER\S-..User SID (Change directory to Recycle Bin folder)
3. Type attrib -h info*
4. Type del info2

Damaged files in the Recycle Bin folder (C:\RECYCLER, C:\RECYCLER\S- or C:$Recycle.Bin\S-) do not appear in the Recycle Bin. In such cases, follow the steps below to restore or recover the deleted files:

1. Create a copy of the Desktop.ini file in the Recycle Bin folder and save it in another folder, and then delete the entire contents of the Recycle Bin folder
2. Delete all files in the Recycle Bin
3. Restore the Desktop.ini file to the Recycled folder
4. If there is no Desktop.ini file or if it is damaged, then re-create it by adding the information to blank Desktop.ini file: [.ShellClassInfo]CLSID={645FF040-5081-101B-9F08-00AA002F954E}

Create the blank Desktop.ini file by following the procedure below:

1. Right-click any empty space on the Windows desktop
2. Select New Text Document
3. Name it "Desktop.ini" (if you get a change of file extension warning,ignore it)
4. Copy all the information given above into the newly created file
5. Save it and move it to the Recycled folder
Damaged Recycle Bin Folder:

In this case, users can delete a file and send it to the Recycled folder, even though the Recycle Bin on the desktop appears full. But, they will not be able to view the contents of the Recycle Bin or empty Recycle Bin as the damage will disable the Empty Recycle Bin command.

In Windows 10, follow the steps below to repair a damaged or corrupted recycle bin folder:

1. Open a command prompt with administrative privileges
2. Run rd /s /q C:\$Recycle.bin command
3. Restart the computer

You use this command to repair the $Recycle.bin folder on the C drive. Perform the same operation to repair the Recycle Bin of every partition on the hard disk separately, by replacing C with the respective drive letter.

MAC OS X file recovery

1. Files move to trash folder if you delete them.

2. If Shift+delete is used, you bypass trash, but files can still be
	recovered using local or forensic tools such as TIMEMACHINE or
	REMO Recover or MacKeeper
        Apple introduced the Time Machine utility as a built-in feature in its Mac OS X systems 
  starting with the 10.5 “Leopard” version.

Linux file recovery

1. Files deleted using /bin/rm remain on the disk, and are recoverable.

2. If an executable is deleted, its contents can be retrieved from
	/proc memory image; the command "cp /proc/$PID/exe /tmp/file"
	creates a copy of a file in /tmp
Disk Partition (where is my stuff anyway?)

The space defined on a hard drive to store data and for the system to store
all files needed to boot Windows
What happens when a partition is deleted?

1. All data on that deleted partition or logical drive is "lost"
	(but not forgotten)

2. Deleting a partition on a dynamic disk can delete all the dynamic volumes
	on the disk, thus leaving the disk in a corrupt state
BUT ....

All is not lost (literally !!!)

1. When a hard drive partition is deleted, what really happens is that the
	parameters that specify how the partition is setup are deleted, but the data
	stays intact and is waiting on you to recover it !!
Partition Recovery in Windows

1. Recovery console through the install media
2. Remove HD from source machine, mount it as a slave in another machine
3. Use third-party recovery software