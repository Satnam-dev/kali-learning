# Commands used in kali 

## User Management  
1.### whoami ### :- which user account you are currently using
2. id     :- Show user ID and group information
3. who    :- Who is currently logged into the system
4. passwd :- Change password
5. su     :- Switch to another user account like su kali 
6. sudo   :- Super User Do,let run a command with administrator permission
7. sudo adduser username :- Add new user
8. sudo deluser username :- Delete user
9. sudo -i               :- Root mode ( exit or Ctrl+D to exit from root) 

## Navigation commands
1. Pwd   :- Show current directory
2. ls    :- list files and folders
3. ls -l :- Show detailed list
4. ls -a :- Show hidden files
5. cd .. :- Go to the parent directory
6. cd ~  :- Go to home directory
7. clear :- Clear terminal

## File and folder management commands
1. mkdir :- Create folder 
2. rmdir :- Remove empty folder
3. rm -r folder   :- Delete folder
4. touch file.txt :- Create empty file
5. nano file.txt  :- Edit file (Save: Ctrl+O, Exit: Ctrl+X)
6. cat file.txt   :- view file content in terminal 
6. cp file 1 file 2       :- Copy file
7. cp -r folder1 folder 2 :- Copy folder 
8. mv old.txt new.txt     :- Rename file
9. mv file.txt folder/    :- Move file

## Terminal History

1. Show previous commands :- history
2. Run previous command again :- !!

## Installing and updating software
1. sudo apt update :- Update packet list
2. sudo apt upgrade:- Upgrade packages
3. sudo apt install package-name :- Install a program
4. sudo apt remove package-name  :- Remove a program

## Network commands 
1. ip addr            :- Show IP address
2. ping google.com    :- Test connection
3. netstat -tulnp     :- Show network connections
4. wget URL           :- Download files from the internet 
5. nslookup           :- Check DNS(Domain Name System), DNS is like the phonebook of the internet.
