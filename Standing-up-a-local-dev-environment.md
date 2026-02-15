If you want to contribute to the F3 Nation repo, you'll want to get a local instance running on your machine so you can develop code and test it locally. The below steps assume you're on Linux (or Mac). If your on Windows, expand the section below to set up WSL.

# Prerequisites

<details>
<summary>Install git</summary>
git is how you interact with GitHub from your instance of the code. You often already have git. If not, here's a link.

1. Go to https://git-scm.com/install/ and download the correct version. During install, if you don't know what anything means, just leave defaults and keep hitting Next.
</details>

<details>
<summary>Install VS Code (or other IDE)</summary>
You will need a code editor in order to edit code! The instructions assume you will be using VS Code. If you have a different IDE, you'll have to adjust accordingly.

1. Go to https://code.visualstudio.com/download and download the correct version.
</details>

<details>
<summary>Pre-Setup for Windows Users</summary>
In order to properly develop for the repo, you'll need to develop against Linux, not Windows. You can do this by installing Windows Subsystem for Linux (WSL). Think of it as a virtual Linux server on your Windows machine. You can connect to it and from there use git to interact with GitHub and your favorite IDE to develop.

1. Open PowerShell as an admin and run the following command to enable the WSL features and download an Ubuntu (a version of Linux) 'distro' (your virtual Linux environment). It will ask you for a default username and password. Don't forget those.

```bash
wsl --install
```

<img width="713" height="225" alt="image" src="https://github.com/user-attachments/assets/7597a8aa-214e-4b8d-b701-cdf8b0a5be2c" />

2. Run the command below to check that it's installed correctly. You should see Name = `Ubuntu` and Version = `2`. Version 2 means you have WSL2. This is important you're on WSL2.

```bash
wsl.exe --list --verbose
```

<img width="464" height="56" alt="image" src="https://github.com/user-attachments/assets/ef199882-f2ec-4596-ad0f-e025cf847b41" />


3. Open Linux. Go to your start menu and search for 'Ubuntu'. Select it. This will open a command prompt.

<img width="797" height="798" alt="image" src="https://github.com/user-attachments/assets/49976145-4994-42ba-99c2-ebc4b04d1ebf" />

<img width="784" height="484" alt="image" src="https://github.com/user-attachments/assets/8b0254ee-abbc-4802-b930-ea4c2aebfc55" />

You can interact with files in WSL via File Explorer. It should show up near where you see This PC. You'll go to Linux, then select the distro 'Ubuntu', then drill down to `home` > your username. This folder will be your base of operations. When you open Ubuntu from the Start menu, it defaults you to here.

<img width="847" height="462" alt="image" src="https://github.com/user-attachments/assets/784a79d5-85ea-44e3-925f-b0c295e76b7c" />

_You'll need git. Based on testing, git comes pre-installed with Ubuntu. If not, please update these instructions with how you installed it._

</details>

# Setup

1. Clone the mono repo
    - A lot of our apps are in this one repo.

```bash
git clone https://github.com/F3-Nation/f3-nation.git
```

2. Change directory to get into the repo folder

```bash
cd f3-nation
```

3. Install Node. The app is currently build on Node 20.19.0.

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.nvm/nvm.sh
nvm install 20.19.0
nvm use 20.19.0
```

4. Install PNPM (our package manager). You can ignore warnings about newer npm versions being available.

```bash
npm install -g pnpm
```

5. Install project dependencies

```bash
pnpm install
```

6. Create an empty .env file. This holds all the variables that the apps need to be able to run locally.

```bash
touch .env
```

7.Open VS Code

```bash
code .
```