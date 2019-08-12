Using Linux Subsystem on Windows to copy files back and forth between windows file system and Linux Subsystem:

### To copy all files and subfolders to specific Linux Directory:

cp -a /mnt/c/users/bynum/documents/udacity/term1/project5_ekf_windows/src/. src/

### To copy all files and subfolders to current Linix Directory:

cp -a /mnt/c/users/bynum/documents/udacity/term2/DWB_BasicParticleFilter/. .


### make yourself owner of directory you are working in frequently for development by using

`sudo chown your_username directory`

for example:  if already in directory type sudo chown dbynum .


### ROS project, adding executable permissions to all Python files in the specified directory:

find /home/workspace/your/directory -type f -iname "*.py" -exec chmod +x {} "forward-slash";