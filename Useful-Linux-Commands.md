Using Linux Subsystem on Windows to copy files back and forth between windows file system and Linux Subsystem:

cp -a /mnt/c/users/bynum/documents/udacity/term1/project5_ekf_windows/src/. src/
cp -a /mnt/c/users/bynum/documents/udacity/term2/DWB_BasicParticleFilter/. .


make yourself owner of directory you are working in frequently for development by using

`sudo chown your_username directory`

for example:  if already in directory type sudo chown dbynum .