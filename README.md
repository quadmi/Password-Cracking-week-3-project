# Password-Cracking-week-3-project
Password Cracking with Johnny, John the Ripper and NetworkWalks


# Password Cracking with Johnny, John the Ripper and NetworkWalks

## About

A hands-on cybersecurity project focused on password hash analysis and password recovery using Johnny (John the Ripper) on Kali Linux and NetworkWalks tools.

During this exercise, I worked with password-protected PDF files, explored hash extraction and password recovery, and learned how to transfer files between Windows and Linux using VirtualBox Shared Folders.

## Objectives

- Understand how password hashing works.
- Explore password recovery techniques.
- Practice using Johnny and John the Ripper on Kali Linux.
- Work with NetworkWalks hash calculation and password-cracking tools.
- Learn how to share and access files between Windows and a Linux virtual machine.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Linux environment used for the practical exercises. |
| Johnny | Graphical interface used to run John the Ripper on Linux. |
| John the Ripper | Password-cracking tool used to test password hashes. |
| NetworkWalks Hash Calculator | Used to calculate password hashes. |
| NetworkWalks Password Cracker | Used to attempt password recovery from hashes. |
| Oracle VirtualBox | Used to run Kali Linux as a virtual machine. |
| VirtualBox Shared Folders | Used to transfer files between Windows and Linux. |

## Procedure

### 1. Downloading the Password-Protected PDF Files

I started by downloading the folders containing password-protected PDF files to my Windows computer. These files were used for the password-cracking exercises.

### 2. Configuring VirtualBox Shared Folders

Since I downloaded the files on Windows but wanted to work with them in Kali Linux, I explored the VirtualBox Shared Folders feature.

**What I did:**
- Configured a shared folder between Windows and Kali Linux.
- Selected the folder containing the downloaded PDF files.
- Enabled file sharing between the host and guest operating systems.
- Accessed the shared files directly from my Linux environment.

This step helped me understand how to transfer files between different operating systems without manually downloading them again inside Linux.

### 3. Accessing the Files Through the Linux Terminal

After configuring the shared folder, I used the Linux terminal to locate and access the transferred files.

Commands practiced:

```bash
pwd
ls
cd
find
```

I also explored the shared folder location to identify the files that I needed for the next exercise.

Example:

```bash
ls /media/
```

### 4. Password Cracking Using Johnny on Kali Linux

After accessing the required files from my shared folder, I opened Johnny on Kali Linux to perform the password-cracking exercise.

**What I did:**
- Launched Johnny in my Linux environment.
- Selected the text file containing the extracted password hash.
- Loaded the hash file into Johnny.
- Started the password-cracking process.
- Examined the results returned by the tool.

I also practiced using John the Ripper directly through the Linux terminal.

Commands:

```bash
john hash1.txt
```

To display recovered passwords:

```bash
john --show hash1.txt
```

### 5. Hash Calculation Using NetworkWalks

I also explored the NetworkWalks Hash Calculator to generate password hashes from the provided PDF files.

**What I did:**
- Opened the NetworkWalks Hash Calculator.
- Uploaded the provided PDF files.
- Generated the corresponding hash values.
- Used the generated hashes for the password recovery exercise.

### 6. Password Recovery Using NetworkWalks Password Cracker

After obtaining the hash values, I used the NetworkWalks Password Cracker to attempt password recovery.

**What I did:**
- Copied the generated hash value.
- Pasted it into the Password Cracker.
- Selected the provided password list.
- Started the cracking process.
- Reviewed the results.

## Skills & Concepts Learned

- Kali Linux and Linux terminal commands.
- Password hashing and hash analysis.
- Password recovery techniques.
- Using Johnny and John the Ripper on Linux.
- Working with NetworkWalks security tools.
- Configuring VirtualBox Shared Folders.
- Transferring files from Windows to Linux.
- Accessing shared directories and files.
- Understanding dictionary-based password cracking.

## Conclusion

This practical exercise gave me the opportunity to work with password-cracking tools in a Linux environment and better understand how password hashes are processed and analyzed.

One of the main parts of this exercise was learning how to configure VirtualBox Shared Folders and transfer downloaded files from Windows to Kali Linux. This allowed me to access the password-protected PDF files directly from Linux and load the required hash files into Johnny.

I also gained practical experience with John the Ripper and NetworkWalks tools, improving my understanding of password security, Linux file management, and password recovery techniques.

## Author

**Sabine Mohamad**

Cybersecurity Learner | Information Security Enthusiast

GitHub: [Your GitHub Profile](https://github.com/quadmi)

## Disclaimer

This project was conducted for educational purposes in a controlled lab environment. The demonstrated tools and techniques should only be used on files and systems that you own or have explicit permission to test.

