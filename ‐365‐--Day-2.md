## Day 2 - SCP and Basic Linux Commands

*Date:* April 6, 2025

### What I Learned:
- How to use scp (Secure Copy Protocol) to upload and download files between local machine and a remote AWS server.
- Basic Linux commands:
  - cd – Change directory
  - mkdir – Make a new directory
  - touch – Create a new file
  - mv   - move file
  - cp - copy file

📄 File Content Utilities

head – View the first few lines of a file

tail – View the last few lines of a file

📍 File Navigation

pwd – Print current working directory

find – Search for files and directories

### SCP Commands Used:

# Uploading a file to remote server
scp -i  Download/key.pem Desktop\file.txt ec2-user@-ec2-ip:.
![2025-04-06_16-22](https://github.com/user-attachments/assets/2b919d71-2def-4bee-b5fb-eb129de9bb4d)
# Downloading a file from remote server
![2025-04-06_16-28](https://github.com/user-attachments/assets/a229fba9-751f-4caf-b4b0-bf81b4b0e329)

scp -i Download/key.pem ec2-user@-ec2-ip:file.txt Desktop\