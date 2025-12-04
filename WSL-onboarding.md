# UTOSS RISC-V Project Onboarding

The purpose of this document is to quickly and seamlessly get set up and begin contributing to the RISC-V open-source processor project with the University of Toronto Open-Source Society.

![risc-v-top-diagram](images/riscv_top_diagram.png)

# Table of Contents
1. [Installing WSL](#installing-wsl)
2. [Adding an SSH Key to your GitHub Account](#adding-an-ssh-key-to-your-github-account)
3. [Cloning the RISC-V Project](#cloning-the-risc-v-project)
4. [Installing VSCode and Opening the Repo in WSL](#installing-vscode-and-opening-the-repo-in-wsl)
5. [Installing GitKraken (Optional)](#installing-gitkraken-optional)
6. [Working with Branches](#working-with-branches)


## Installing WSL

The first step is to install Windows Subsystem for Linux, which will be a convenient tool for using VSCode and Git. Details of how to install it can be found here: [Installing WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
1. Open a Windows commmand prompt terminal as an Administrator
2. Install WSL
    ```
    wsl --install Ubuntu-22.04
    ```
3. You will be prompted to create a new UNIX username and password
4. Set the default version to WSL2 
    ```
    wsl --set-default-version 2
    ```
5. Once registered, the installation will be complete. Close the terminal
6. To open WSL2 again 
    ```
    wsl -d Ubuntu-22.04
    ```

## Adding an SSH Key to your GitHub Account

GitHub uses Git to manage repositories. Some common actions you can perform in GitHub will be:
1.	Cloning a repository with ```git clone <url>```
2.	Pulling from a repository to update where you are on a branch with ```git pull```
3.	Checking out a branch with ```git checkout <branch_name>```
4.  Staging changes with ```git add <file>```
5.	Committing changes with ```git commit <file> -m "message"```
6.	Pushing changes with ```git push origin <branch_name>```
6.	Creating branches with ```git branch <branch_name>```
7.	Checking which branch you are on with ```git branch```
8.	Creating and reviewing pull (merge) requests on the GitHub website

To be able to perform anything on a repository using Git, you need to attach an SSH key to your computer and your GitHub account. Secure-Shell Protocol is a way to securely communicate between your remote repository and your local system. I have found that adding an SSH key can be tricky on the first try, so please follow these instructions and hopefully it will work:
1. Open WSL 
    ```
    wsl -d Ubuntu-22.04
    ```
    - This will open the WSL2 terminal for you, which should look like this: ![wsl_terminal](images/wsl_terminal.png)

### Generating an SSH Key

Follow this page for more information: [Generating an SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

2. In WSL command prompt
    ```
    ssh-keygen -t ed25519 -C “example@example.com”
    ```
    And replace the email with your GitHub account email
3. Press Enter when it says `Enter file in which to save the key (/home/$USER/.ssh/id_ed25519)` to save your key to the default directory
4. When prompted, enter a passphrase you will remember (or enter to continue without a passphrase) and verify that that is your passphrase by typing it again when prompted
    - It is not recommended to proceed without a passphrase for security reasons

### Adding the SSH Key
Then, follow this guide: [Adding a New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

5. In your WSL terminal, navigate to the home directory
    ```
    cd /home/USER/
    ``` 
    Where `USER` is your WSL username that you configured when you installed WSL
6. Copy the contents of your public key to your clipboard
    ```
    clip.exe < ~/.ssh/id_ed25519.pub
    ```
7. Go to GitHub -> My Account -> Settings -> SSH and GPG Keys and add your key
    - Add the SSH key, name it, and paste the contents of the public key you copied into the field specified

### Testing your SSH Connection
Lastly, follow this guide as well: [Testing your SSH Connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

8. Test your SSH connection
    ```
    ssh -T git@github.com
    ``` 
    which should then say:
    - `“The authenticity of host 'github.com (140.82.114.4)' can't be established.`
    - `ED25519 key fingerprint is <your_key_fingerprint_here>`
    - `This key is not known by any other names`
    - `Are you sure you want to continue connecting (yes/no/[fingerprint])? yes`
    - `Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.`
    - `Enter passphrase for key '/home/USER/.ssh/id_ed25519':`
    - `Hi <GitHub_username>! You've successfully authenticated, but GitHub does not provide shell access.`

If you reach this point, then you have successfully added your SSH key to your WSL system, which will allow you to interact with the RISC-V project repository and all other repos you want to work with in the future. You must open WSL to use Git in this configuration, which can be done with Step 1 of this section.

## Cloning the RISC-V Project
Once you have configured your SSH keys, you can now clone the risc-v repository to your own local WSL storage. To do so, use your WSL terminal to:
1. Clone the repo
    ```
    git clone https://github.com/UTOSS/risc-v.git
    ```
    - It should then clone the project as follows:
    - ![cloning-the-repo](images/clone_repo.png)
2. Once that is done, check first that you are up to date on the branch 
    ```
    git branch
    ```
    - This should tell you that you are on the main branch:
    - ![check-on-main-branch](images/on_main_branch.png)
3. To update your branch 
    ```
    git pull
    ```
    - This should show you that the branch either has been updated or was already up-to-date

## Installing VSCode and Opening the Repo in WSL 
Once you have cloned the repo in WSL, you can open it using VSCode. To do so, you need to:
1. Install VSCode through this link: [Download VSCode](https://code.visualstudio.com/download)
2. Open VSCode and download the WSL extension
3. Restart VSCode when prompted to enable WSL in VSCode
4. In the bottom-left corner, there is this button: ![wsl-connect-button](images/wsl_button.png), click on it and you will get this menu:
![connect-to-wsl-vscode](images/connect_to_wsl_vscode.png)
5. Click on “Connect to WSL” and it will open your WSL
6. Once WSL opens in VSCode, click on "Open Folder" and navigate to the directory in which you cloned the repo
7. This should allow you to open the repo in VSCode and now you can view the repo, edit it, and push your changes

## Installing GitKraken (Optional)
One nice (optional) tool for visualizing the RISC-V repo (and any public repo, at least for the free plan) is to use GitKraken. To install GitKraken, follow the instructions [here](https://help.gitkraken.com/gitkraken-desktop/windows-subsystem-for-linux/) or as below:
1. Install GitKraken with the following commands in your WSL terminal
    ```bash
    wget https://api.gitkraken.dev/releases/production/linux/x64/active/gitkraken-amd64.deb
    sudo apt install ./gitkraken-amd64.deb
    ```
2. Fix any broken dependencies:
    ```bash
    sudo apt --fix-broken install
    ```
3. Launch GitKraken
    ```bash
    gitkraken
    ```
4. Log in to your GitHub account

To learn more about what comes with GitKraken plans, see this link to [GitKraken Plans](https://www.gitkraken.com/pricing?source=paid_search&utm_term=gitkraken%20pro&utm_campaign=GKC+-+Search+-+Brand&utm_source=adwords&utm_medium=ppc&hsa_acc=1130375851&hsa_cam=14828190375&hsa_grp=171906152632&hsa_ad=748764784719&hsa_src=g&hsa_tgt=kwd-1187925951978&hsa_kw=gitkraken%20pro&hsa_mt=b&hsa_net=adwords&hsa_ver=3&gad_source=1&gad_campaignid=14828190375&gbraid=0AAAAADeUjDHBc4HcBaQ7XLYo_UvFju1YH&gclid=Cj0KCQiA_8TJBhDNARIsAPX5qxTA6mFzWedsJDfkxoKriHzhOVAYJZbGjrskMwIUhVj7EyOBax5nGOYaAoy_EALw_wcB). Since we are a team who emphasizes open-source tools, it is recommended to keep the GitKraken free plan.

## Working with Branches
It should be noted that we do not push to the main branch. Rather, you must create your own branch, make your changes, and then create a pull request (PR) to merge your changes with the main branch. To create your own branch, do the following in your WSL terminal:
1. Create your branch
    ```
    git branch <branch_name>
    ```
2. Switch from the main branch to the branch that you just made
    ```
    git checkout <branch_name>
    ```
3. Make your changes to the repo
4. Stage each file that you changed/added/deleted, separating files by a space
    ```
    git add <file>
    ```
5. Commit your staged changes and replace `<message>` with a description of your changes 
    ```
    git commit <file> -m "<message>"
    ``` 
6. Push your changes to your branch 
    ```
    git push origin <branch_name>
    ```