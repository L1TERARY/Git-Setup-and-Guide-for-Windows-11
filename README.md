# ///// - Git Setup & Guide for Windows 11

Illustrated guide to installing and using Git on Windows 11

## /// - 1 - How to Set Up

In this section, we will download and install Git.

### 1.1 - Download

Go to [git-scm.com](https://git-scm.com) and click the "Install" or "Install for Windows" button.

<img src="images/git-install-button1.png" alt="Install button on the Git website" height="71"> <img src="images/git-install-button2.png" alt="Install for Windows button on the Git website" height="71">

Here we have two choices:

- **x64:** choose this for computers with an Intel or AMD processor. This is the right choice for most people.
- **ARM64:** choose this for computers with an ARM processor, such as Snapdragon models.

If you're not sure, open **Settings > System > About** and look at **System type**.

### 1.2 - Install

Run the installer. Keep the default settings for any screen that is not listed here. The order and wording may change slightly between versions.

#### 1.2.1 Select Components

![Select Components screen in the Git installer](images/setup-components.png)

**Our choice:** keep the default selection, as shown in the image. It covers what most people need.

Selected by default:

- **Windows Explorer integration:** adds **"Open Git Bash here"** and **"Open Git GUI here"** to the right-click menu, so you can start Git directly in a folder.
- **Git LFS (Large File Support):** helps Git work with large files, such as videos and design files. Some projects require it.
- **Associate .git\*:** opens files such as `.gitignore` in a text editor when you double-click them.
- **Associate .sh:** runs shell scripts with Git Bash when you double-click them. Clear it if you prefer to open these files in an editor.
- **Scalar:** adds a tool for managing very large repositories.

Not selected by default:

- **Additional icons:** select it if you want a Git Bash shortcut on the desktop.
- **Check daily for Git for Windows updates:** select it if you want to be told about new versions.
- **Add a Git Bash Profile to Windows Terminal:** select it if you use Windows Terminal and want to open Git Bash in it.

#### 1.2.2 Default Editor

![Default editor screen in the Git installer](images/1-2-2.png)

Git opens this editor when it needs text from you, for example a commit message.

- **Our choice:** **Visual Studio Code**, because it is beginner-friendly. Install it before Git if you don't have it.
- **Vim:** choose it only if you know how to use Vim. Its keyboard commands are hard for beginners.
- **Notepad, Notepad++, Nano and others:** choose the one you are already comfortable with.

#### 1.2.3 Initial Branch

![Initial branch name screen in the Git installer](images/1-2-3.png)

This is the name of the first branch in repositories you create with `git init`.

- **Our choice:** **Override the default branch name** with `main`, because GitHub uses the same name.
- **Let Git decide:** the name then depends on Git's own default. Choose it only if you don't need a specific name.

#### 1.2.4 PATH Environment

![PATH environment screen in the Git installer](images/1-2-4.png)

This decides where you can use the `git` command.

- **Our choice:** **Git from the command line and also from 3rd-party software**. It works in PowerShell, Command Prompt and Visual Studio Code.
- **Use Git from Git Bash only:** choose it if you don't want Git to be available in other terminals.
- **Use Git and optional Unix tools from the Command Prompt:** choose it only if you need Unix tools there. It replaces some Windows commands, such as `find` and `sort`.

#### 1.2.5 SSH Executable

![SSH executable screen in the Git installer](images/1-2-5.png)

SSH is one way to connect to GitHub. This guide uses HTTPS, so this setting does not affect our steps.

- **Our choice:** **Use bundled OpenSSH**, because it works without extra setup.
- **Use external OpenSSH:** choose it if you already use another OpenSSH installation, such as the one in Windows.

#### 1.2.6 HTTPS Transport Backend

![HTTPS transport backend screen in the Git installer](images/1-2-6.png)

This decides which certificates Git trusts when it connects to a server.

- **Our choice:** **Use the native Windows Secure Channel library**. It uses the certificates Windows already trusts, including those added by a company or school.
- **Use the OpenSSL library:** it uses a separate certificate list that comes with Git. Choose it if your organization or tools require it.

#### 1.2.7 Line Ending Conversions

![Line ending conversions screen in the Git installer](images/1-2-7.png)

Windows and Linux/macOS mark the end of a line differently: Windows uses CRLF, the others use LF.

- **Our choice:** **Checkout Windows-style, commit Unix-style line endings**. Files use CRLF on your computer and LF in the repository, which suits projects shared between systems.
- **Checkout as-is, commit Unix-style:** choose it if your editor and tools work with LF and you don't want files converted on your computer.
- **Checkout as-is, commit as-is:** Git converts nothing. Choose it only if the project manages line endings itself.

#### 1.2.8 Terminal Emulator

![Terminal emulator screen in the Git installer](images/1-2-8.png)

- **Our choice:** **Use MinTTY**. Its window is easy to resize and it displays Unicode text well.
- **Use Windows' default console window:** choose it if you often run interactive Windows programs, such as Python or Node.js, inside Git Bash.

#### 1.2.9 Default Behavior of `git pull`

![Default behavior of git pull screen in the Git installer](images/1-2-9.png)

This decides what happens when both you and GitHub have new commits.

- **Our choice:** **Merge**. It combines both sides and does not rewrite your commits.
- **Rebase:** places your commits on top of the latest ones for a straight history. Choose it if your team works this way.
- **Fast-forward only:** stops if the histories have split, so you can decide what to do. Choose it if you want full control.

#### 1.2.10 Credential Helper

![Credential helper screen in the Git installer](images/1-2-10.png)

- **Our choice:** **Git Credential Manager**. It lets you sign in to GitHub through the browser and remembers you.
- **None:** choose it only if you use SSH or another credential tool. Otherwise, Git asks you to sign in again and again.

#### 1.2.11 Extra Options

![Extra options screen in the Git installer](images/1-2-11.png)

- **Enable file system caching:** keep it on. It makes Git faster.
- **Enable symbolic links:** keep the default. Turn it on only if a project uses symbolic links and your Windows account is allowed to create them.

Select **Install** and wait for the setup to finish.

## /// - 2 - Settings

In this section, we will check that Git is ready and configure its settings.

### 2.1 - Check the Installation

In this guide, we use **PowerShell** as the terminal. (Not Command Prompt)

Open a new PowerShell window and run this command:

```
git --version
```

If you see a version number, Git is ready.

### 2.2 - Set Your Name and Email

Git writes this information into every commit.

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
> **Tip:** Your email is visible in the commits of a public repository. To hide it, follow section 2.3 before making your first commit.

Use an email address that is registered on your GitHub account, so that GitHub can link the commits to you.

Using `--global` is optional. It decides where the setting applies:

- **With `--global`:** the setting applies to all repositories of your Windows user account. You only need to set it once, and you can run the command in any folder.
- **Without `--global`:** the setting applies only to the current repository. Choose this if you want to use a different name or email for each project, such as work and personal projects.

Without `--global`, the command works only inside a repository, so create or clone one repository first. You also need to repeat it for each new repository. If both settings exist, Git uses the one set for the repository.

To see which name and email Git will use in the current folder, run:

```
git config user.name
git config user.email
```

### 2.3 - Keeping Your Email Private

GitHub can give you a `noreply` address to use in your commits instead of your real email and your commits are still linked to your account.

1. On GitHub, select your profile picture, then open **Settings > Emails**.
2. Find **Keep my email addresses private** and switch it to **On**.
3. Copy your `noreply` address. It is easy to miss: look at the small text under the setting, right after **"We'll remove your public profile email and use"**. The white box in the image shows where it is.

![Keep my email addresses private setting, with a white box covering the noreply address](images/private-email.png)

The address usually looks like this. Copy only the address, without the text around it:

```
12345678+username@users.noreply.github.com
```

4. Set it in Git on your computer. Replace the example with your own address. Leave out `--global` if you want to set it only for the current repository:

```
git config --global user.email "12345678+username@users.noreply.github.com"
```

5. Check the result:

```
git config user.email
```

6. Turn on **Block command line pushes that expose my email** as extra protection. If your latest commit contains your private email, GitHub stops the push and warns you.

> **Important:** Turning on the GitHub setting is not enough. Git on your computer keeps using the old address until you complete step 4. Commits you have already made also keep the old address.

## /// - 3 - Repository

In this section, we will create a repository on GitHub, clone it to our computer, make a change, commit it and push it back.

Git and GitHub are not the same thing:

- **Git** is the program on your computer. It tracks the changes in your files.
- **GitHub** is a website that stores repositories online.

For a project to appear on GitHub, there must be a repository for it there. Git cannot create that one for you, so we do the first step on the GitHub website. After that, we use Git commands in the terminal.

| Part | Step | Where |
| --- | --- | --- |
| 3.1 | Create a repository | GitHub website |
| 3.2 | Clone it | Terminal |
| 3.3 | Make a change and commit it | Terminal |
| 3.4 | Push it | Terminal |

### 3.1 - Create a Repository on GitHub

A repository is a project folder whose history is tracked by Git.

1. On GitHub, select **+ > New repository** in the upper-right corner.
2. Fill in the form:
   - <img src="images/new-repo.png" alt="New repository option in the + menu on GitHub" width="395" align="right"> **Repository name:** give a name like `my-repo`.
   - **Description:** optional. One sentence is enough.
   - **Visibility:** choose **Private** if only you and people you invite should see it, or **Public** if anyone can see it. You can change this later.
   - **Add README:** turn it on. The repository then starts with a file like the one you are reading now.
   - **.gitignore, license and hash algorithm:** keep the defaults. We don't need them for this guide.
3. Select **Create repository**.

### 3.2 - Clone the Repository

Cloning downloads the repository, including its history, and keeps it connected to GitHub.

1. On the repository page, select **Code**, choose **HTTPS** and copy the address.
2. Open a terminal and go to the folder where you want to keep your projects. For example:

```
cd $HOME\Documents
```

3. Clone the repository. Replace the address with your own:

```
git clone https://github.com/username/my-repo.git
```

The first time, a GitHub sign-in window may open. Choose to sign in with your browser and approve it. Git remembers you after that.

4. The repository is now in a new folder, inside the folder you chose. Go into it before you continue:

```
cd my-repo
```

> **Note:** If you did not use `--global` in section 2.2, set your name and email before your first commit.

### 3.3 - Make a Change and Commit It

A commit is a saved point in the history of your project. It stays on your computer until you push it.

1. Open the README file, add a line and save it:

```
notepad README.md
```

2. See what has changed:

```
git status
```

`README.md` should appear as **modified**.

3. Choose the changes to include in the commit. This is called staging:

```
git add README.md
```

To stage all changes in the current folder, use `git add .` instead. Check the list with `git status` first, so that you don't add passwords or other private files by mistake.

4. Create the commit with a short message that explains the change:

```
git commit -m "Update README"
```

### 3.4 - Push to GitHub

Pushing sends your commits to GitHub:

```
git push
```

Refresh the repository page on GitHub. You should see your change and your commit message.

The next time you change something, repeat only sections 3.3 and 3.4.

### 3.5 - If You Already Have a Project Folder

If your project is already on your computer, you can connect that folder to GitHub instead of cloning.

1. Create a repository on GitHub as in section 3.1, but leave **Add README** turned off. The repository must be empty, otherwise the push below will be rejected.
2. Open a terminal, go to your project folder and turn it into a Git repository. Replace the path with your own:

```
cd "D:\Projects\my-repo"
git init
```

> **Note:** If you did not use `--global` in section 2.2, set your name and email for this repository now.

3. Check which files will be added, then create the first commit:

```
git status
git add .
git commit -m "First commit"
```

4. Name the branch `main`, connect the folder to GitHub and push. Replace the address with your own:

```
git branch -M main
git remote add origin https://github.com/username/my-repo.git
git push -u origin main
```

`origin` is the usual name for the connection to GitHub. `-u` remembers it, so next time `git push` is enough.

### 3.6 - Pull from GitHub

`git push` sends your commits to GitHub. `git pull` does the opposite: it brings new commits from GitHub to your computer.

```
git pull
```

You need it when the repository on GitHub has changes that your computer doesn't have. For example:

- you edited a file on the GitHub website,
- you pushed from another computer,
- someone else pushed to the same repository.

If you work on one computer and never edit on the website, there is usually nothing to pull. Otherwise, run `git pull` before you start working. If an editor opens with a merge message, save the file and close it.

### 3.7 - Alternative: Visual Studio Code

Visual Studio Code uses the same Git in the background, so you can do the same steps with buttons:

| Terminal | Visual Studio Code |
| --- | --- |
| `git clone` | Press `Ctrl+Shift+P` and run **Git: Clone** |
| `git status` | Open **Source Control** with `Ctrl+Shift+G` |
| `git add` | Select **+** next to a file |
| `git commit` | Write a message and select **Commit** |
| `git push` | Select **Sync Changes**. It also gets new commits from GitHub |
| `git pull` | Open the **...** menu in **Source Control** and select **Pull** |

# END