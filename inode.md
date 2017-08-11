A typical allocation heuristic for inodes in a file system is one percent of total size

A file's inode number can be found using the ls -i command. The ls -i command prints the i-node number in the first column of the report.



An inode may have no links. An unlinked file is removed from disk, and its resources are freed for reallocation but deletion must wait until all processes that have opened it finish accessing it. This includes executable files which are implicitly held open by the processes executing them.



If for some reason a file system did reach 100 percent of its inodes used, you won't be able to create additional files, devices, directories, and so on in the file system. One solution is to add more space to the file system through the smitty chfs command, as shown in Figure 1. Another solution is to create smaller inode extents. IBM AIX 5L now allows for inode extends smaller than the default size of 16KB on enhanced journal file systems. Please keep in mind, though, that if you use this option in AIX 5L, the file system will not be accessible from previous versions of AIX. 


3.To determine the total inode count for your account, type the following command:

find . | wc -l

4.To view a breakdown of inode usage for all directories located in the current directory, type the following command:

find . -printf "%h\n" | cut -d/ -f-2 | sort | uniq -c | sort -rn