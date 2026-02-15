If you want to contribute to the F3 Nation repo, you'll want to get a local instance running on your machine so you can develop code and test it locally. The below steps assume you're on Linux (or Mac). If your on Windows, expand the section below to set up WSL.

<details>
<summary>Pre-Setup for Windows Users</summary>
In order to properly develop for the repo, you'll need to develop against Linux, not Windows. You can do this by installing Windows Subsystem for Linux (WSL). Think of it as a virtual Linux server on your Windows machine. You can connect to it and from there use git to interact with GitHub and your favorite IDE to develop.

1. Open PowerShell as an admin and run the following command to enable the WSL features and download an Ubuntu (a version of Linux) 'distro' (your virtual Linux environment). I think at some point it will ask you for a default username and password. Don't forget those.

`wsl --install`

2. Run the command below to check that it's installed correctly. You should see Name = `Ubuntu` and Version = `2`. Version 2 means you have WSL2. This is important you're on WSL2.

`wsl.exe --list --verbose`

3. Open Linux. Go to your start menu and search for 'Ubuntu'. Select it. This will open a command prompt
<img width="797" height="798" alt="image" src="https://github.com/user-attachments/assets/49976145-4994-42ba-99c2-ebc4b04d1ebf" />

</details>