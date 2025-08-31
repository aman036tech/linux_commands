1 ] System Information Commands !!!

# a) uname -a

             Displays system information such as kernel name, version, and machine details.

![alt text](image.png)

# b) hostname

                print the name of the current machine

![alt text](image-1.png)

# c) date

            print the date  day , month , and time  in the terminal

![alt text](image-2.png)

# d) whoami

             Prints the current logged-in username.

![alt text](image-3.png)

# e) free -h`

              Displays memory (RAM + swap) usage in human-readable format.

![alt text](image-4.png)

# f) `ifconfig` or `ip addr`

                            Displays network interfaces and IP addresses.

![alt text](image-5.png)

# 2 ] File Operation commands !!

# a) cat

        isplays the content of a file on the terminal. It can also be used to create or concatenate files.
        - **Example**:
            cat file.txt

![alt text](image-6.png)

# b) touch

            Create  an empty file or update the timestamp of an existing file !!

![alt text](image-7.png)

# c) mv

            This is used to rename or move the file and the directory

# d) rm

            This is used is to delete the file or the directory
            example
            rm fileName
            rm -r folderName

![alt text](image-8.png)

# e) chmod

            Changes file permissions (read, write, execute) for user, group, and others.

![alt text](image-9.png)

# f) umask

            Sets default file permission for newly created files and directories

![alt text](image-10.png)
![alt text](image-11.png)

# g) cp

             Copies files and directories.

![alt text](image-12.png)

# 3) more File Operations

## 1. `mkdir`

        Creates a new directory (folder).

        mkdir myfolder

![alt text](image-13.png)

## 2. rmdir

         Removes an empty directory.

![alt text](image-14.png)

## 3 cd

        change the  current working directory

        cd /home/user/Documents

![alt text](image-15.png)

## 4 pwd

        prints the current working directory (path).

![alt text](image-16.png)

# 4 Disk Management Commands

        # a )  df

                Displays disk space usage of file systems.

![alt text](image-17.png) #

 b ) du

                Description: Shows disk usage of files and directories.

                du -sh foldername       (-s = summary, -h = human-readable)

![alt text](image-18.png) #

 c ) mount

                    Description: Mounts a filesystem or device to a directory

![alt text](image-19.png) #

 d ) umount

                    Description: Unmounts a mounted filesystem or device.

        # e ) mkfs

                    Description: Creates a new filesystem on a disk or partition.

        # f ) fsck

                    Description: Checks and repairs filesystem errors.

# 5 ) # Redirection and Piping Notes

## 🔹 Redirection

1. `>`

   - Redirects output to a file (overwrites).
   - Example: `ls > output.txt`
     ![alt text](image-25.png)

2. `>>`

   - Redirects output to a file (appends).
   - Example: `echo "hello" >> notes.txt`
     ![alt text](image-26.png)

3. `<`

   - Takes input from a file.
   - Example: `cat < file.txt`
     ![alt text](image-27.png)

4. `2>`

   - Redirects error messages to a file (overwrite).
   - Example: `ls /notexist 2> error.log`
     ![alt text](image-30.png)

5. `2>>`

   - Redirects error messages to a file (append).
   - ## Example: `ls /notexist 2>> error.log`
     ![alt text](image-31.png)

## 🔹 Piping

1. `|`

   - Sends output of one command as input to another.
   - Example: `ls -l | less`
     ![alt text](image-32.png)

2. `ls | grep text`

   - Shows only files that match "text".
     ![alt text](image-33.png)

3. `cat file.txt | wc -l`

   - Counts number of lines in a file.
     ![alt text](image-34.png)

4. `df -h | grep sda1`

   - Filters disk usage info for `sda1`.
     ![alt text](image-35.png)

5. `ps aux | grep bash`

   - Finds all running processes containing "bash".

---

![alt text](image-36.png)

# 6 Process Management Commands

These commands help in monitoring, managing, and controlling processes in Linux.H

---

## 🔹 Viewing Processes

1. `ps`

   - Shows currently running processes.
   - Example:
     `bash
     ps aux      # Show all processes with detailed info
     `
     ![alt text](image-20.png)

2. `top`

   - Displays real-time running processes, CPU, and memory usage.
   - Interactive: press `q` to quit.

![alt text](image-21.png)

3. `htop` (if installed)

   - Improved version of `top` with color interface.
   - Allows scrolling and killing processes interactively.
   - Example:
     `bash
     htop
     `
     ``
     ![alt text](image-22.png)

---

## 🔹 Controlling Processes

5. `kill PID`

   - Terminates a process by its PID.
   - Example:
     `bash
     kill 1234
     `
     ![alt text](image-23.png)

6. `killall process_name`

   - Kills all processes with the given name.
   - Example:
     `bash
     killall firefox
     `
     ![alt text](image-24.png)

---

## 🔹 Process Priority (Scheduling)

8. `nice -n value command`

   - Starts a process with a given priority (default = 0, range = -20 to 19).
   - Lower value = higher priority.
   - Example:
     ```bash
     nice -n 10 python script.py
     ```

## ![alt text](image-28.png)

## 7 # 'Network Commands'

These commands are used to configure, monitor, and troubleshoot networking in Linux.

---

## 🔹 Basic Network Information

1. `ifconfig`

   - Shows network interfaces and their IP addresses.
   - Example:
     `bash
     ifconfig
     ip addr
     `
     ![alt text](image-29.png)
   

NETWORK COMMANDS 

1.     ping – Tests network connectivity using ICMP. (Network system call)
          Example: ping google.com

![alt text](image-37.png)

2.     netstat – Shows network connections and routing tables. (File I/O + Network)
         Example: netstat -tuln

![alt text](image-38.png)

3.       host – Performs DNS lookups. (Network system call)
               Example: host openai.com
![alt text](image-39.png)

4.       ip route – Views or modifies IP routing table. (Network system call)
            Example: ip route show
![alt text](image-40.png)



ADMINISTRATION COMMANDS 

1.       adduser – Adds a new user to the system. (File system call)
            Example: sudo adduser john
![alt text](image-41.png)

2.       passwd – Changes user password. (File system call)
            Example: sudo passwd john
![alt text](image-42.png)

3.       deluser – Removes a user from the system. (File system call)
               Example: sudo deluser john
![alt text](image-43.png)

4.       usermod – Modifies existing user info. (File system call)
Example: sudo usermod -aG sudo john

5.       groupadd – Adds a new group. (File system call)
            Example: sudo groupadd devs!
[alt text](image-44.png)


FILE COMPRESSING COMMANDS 

1.       tar
         Create/extract archive files (usually .tar)
         Example to create: tar -cvf archive.tar folder/
         Example to extract: tar -xvf archive.tar  file/folder's path 

![alt text](image-45.png)

2.       gzip
            Compress files using gzip (.gz)
            Example to compress: gzip file.txt (creates file.txt.gz)
            Example to decompress: gzip -d file.txt.gz or gunzip file.txt.gz

![alt text](image-46.png)

3.          zip
            Compress files into .zip archives
            Example to create: zip archive.zip file1 file2
            Example to extract: unzip archive.zip

![alt text](image-47.png)

4.       unzip
         Extract files from .zip archives
         Example: unzip archive.zip

![alt text](image-48.png)