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

Git opens this editor when it needs text from you, for example a commit message.

- **Our choice:** **Visual Studio Code**, because we use it throughout this guide.
- **Vim:** choose it only if you know how to use Vim. Its keyboard commands are hard for beginners.
- **Notepad, Notepad++, Nano and others:** choose the one you are already comfortable with.

#### 1.2.3 Initial Branch

This is the name of the first branch in repositories you create with `git init`.

- **Our choice:** **Override the default branch name** with `main`, because GitHub uses the same name.
- **Let Git decide:** the name then depends on Git's own default. Choose it only if you don't need a specific name.

#### 1.2.4 PATH Environment

This decides where you can use the `git` command.

- **Our choice:** **Git from the command line and also from 3rd-party software**. It works in PowerShell, Command Prompt and Visual Studio Code.
- **Use Git from Git Bash only:** choose it if you don't want Git to be available in other terminals.
- **Use Git and optional Unix tools from the Command Prompt:** choose it only if you need Unix tools there. It replaces some Windows commands, such as `find` and `sort`.

#### 1.2.5 SSH Executable

SSH is one way to connect to GitHub. This guide uses HTTPS, so this setting does not affect our steps.

- **Our choice:** **Use bundled OpenSSH**, because it works without extra setup.
- **Use external OpenSSH:** choose it if you already use another OpenSSH installation, such as the one in Windows.

#### 1.2.6 HTTPS Transport Backend

This decides which certificates Git trusts when it connects to a server.

- **Our choice:** **Use the native Windows Secure Channel library**. It uses the certificates Windows already trusts, including those added by a company or school.
- **Use the OpenSSL library:** it uses a separate certificate list that comes with Git. Choose it if your organization or tools require it.

#### 1.2.7 Line Ending Conversions

Windows and Linux/macOS mark the end of a line differently: Windows uses CRLF, the others use LF.

- **Our choice:** **Checkout Windows-style, commit Unix-style line endings**. Files use CRLF on your computer and LF in the repository, which suits projects shared between systems.
- **Checkout as-is, commit Unix-style:** choose it if your editor and tools work with LF and you don't want files converted on your computer.
- **Checkout as-is, commit as-is:** Git converts nothing. Choose it only if the project manages line endings itself.

#### 1.2.8 Terminal Emulator

- **Our choice:** **Use MinTTY**. Its window is easy to resize and it displays Unicode text well.
- **Use Windows' default console window:** choose it if you often run interactive Windows programs, such as Python or Node.js, inside Git Bash.

#### 1.2.9 Default Behavior of `git pull`

This decides what happens when both you and GitHub have new commits.

- **Our choice:** **Merge**. It combines both sides and does not rewrite your commits.
- **Rebase:** places your commits on top of the latest ones for a straight history. Choose it if your team works this way.
- **Only ever fast-forward:** stops if the histories have split, so you can decide what to do. Choose it if you want full control.

#### 1.2.10 Credential Helper

- **Our choice:** **Git Credential Manager**. It lets you sign in to GitHub through the browser and remembers you.
- **None:** choose it only if you use SSH or another credential tool. Otherwise, Git asks you to sign in again and again.

#### 1.2.11 Extra Options

- **Enable file system caching:** keep it on. It makes Git faster.
- **Enable symbolic links:** keep the default. Turn it on only if a project uses symbolic links and your Windows account is allowed to create them.

Select **Install** and wait for the setup to finish.

## /// - 2 - Settings

In this section, we will check that Git is ready and configure its settings.

### 2.1 - Check the Installation

Open a new terminal and run this command. 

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
