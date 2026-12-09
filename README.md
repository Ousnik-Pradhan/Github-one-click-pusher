# GitHub One-Click Pusher

A small Python utility that uploads the **folder containing `push.py`** to GitHub. Run the script, enter a repository name, choose public or private visibility, and it will initialize Git if needed, commit your files, create the GitHub repository if it does not already exist, and push the `main` branch.

The project uses Python's standard library. No `pip` packages are required.

## Features

- Detects the project folder automatically (the folder containing `push.py`).
- Initializes Git if the folder is not already a repository.
- Stages new, modified, and deleted files.
- Asks for a commit message when there are staged changes.
- Creates a GitHub repository if it does not already exist.
- Supports public and private repositories.
- Reuses an existing repository when possible.
- Uses a separate Git remote named `github`; it does not overwrite an existing `origin`.
- Never force-pushes.

## Requirements

You need:

1. **Python 3.8 or newer**
2. **Git**
3. **GitHub CLI (`gh`)**
4. A GitHub account, with GitHub CLI authenticated

The script itself has no third-party Python dependencies.

---

## 1. Install Python

If Python 3 is not already installed:

- **Windows:** Download Python from [python.org/downloads](https://www.python.org/downloads/). During installation, enable **Add Python to PATH**.
- **macOS:** Download the installer from [python.org/downloads](https://www.python.org/downloads/), or install with Homebrew: `brew install python`.
- **Linux:** Use your distribution's package manager. For Debian/Ubuntu: `sudo apt update && sudo apt install python3`.

Check the installation:

```bash
python --version
```

On macOS/Linux, you may need:

```bash
python3 --version
```

## 2. Install Git

### Windows

**Option A — Official installer (recommended)**

1. Visit [git-scm.com/download/win](https://git-scm.com/download/win).
2. Download and run the installer.
3. The default installation options are suitable for most users.
4. Open a new PowerShell or Command Prompt window.

**Option B — winget**

```powershell
winget install --id Git.Git -e --source winget
```

Verify:

```powershell
git --version
```

### macOS

**Option A — Xcode Command Line Tools**

```bash
xcode-select --install
```

Follow the installation prompt. This installs Git and other developer command-line tools.

**Option B — Homebrew**

If Homebrew is installed:

```bash
brew install git
```

Verify:

```bash
git --version
```

### Linux

Use the package manager for your distribution.

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install git
```

**Fedora:**

```bash
sudo dnf install git
```

**Arch Linux:**

```bash
sudo pacman -S git
```

**openSUSE:**

```bash
sudo zypper install git
```

Verify:

```bash
git --version
```

---

## 3. Install GitHub CLI

GitHub CLI is the official `gh` command-line tool. It lets the script create repositories and authenticate with GitHub without you manually creating a personal access token.

### Windows

With WinGet:

```powershell
winget install --id GitHub.cli -e
```

Alternatively, use the installer linked at [cli.github.com](https://cli.github.com/).

### macOS

With Homebrew:

```bash
brew install gh
```

### Linux

**Ubuntu / Debian:** Follow GitHub's current installation instructions at [GitHub CLI installation](https://github.com/cli/cli/blob/trunk/docs/install_linux.md). Package availability and repository setup can vary by distribution/version.

For Fedora:

```bash
sudo dnf install gh
```

For Arch Linux:

```bash
sudo pacman -S github-cli
```

For openSUSE:

```bash
sudo zypper install gh
```

Verify:

```bash
gh --version
```

Official installation guide: [https://github.com/cli/cli#installation](https://github.com/cli/cli#installation)

---

## 4. Authenticate with GitHub (one time)

Open Terminal, PowerShell, or Command Prompt and run:

```bash
gh auth login
```

Follow the prompts:

1. Select **GitHub.com**.
2. Select **HTTPS** (recommended for the simplest setup).
3. Choose to authenticate with a web browser.
4. Copy the one-time code shown in the terminal.
5. Complete authorization in your browser.

Check that authentication worked:

```bash
gh auth status
```

You normally only need to authenticate once per computer/user account.

---

## 5. Configure your Git identity (one time)

Git records a name and email address on each commit. Set them once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the email address you want associated with your commits. If you use GitHub's private `noreply` email, you can find it in your GitHub email settings.

Check the configuration:

```bash
git config --global --list
```

---

## 6. Install and use the project

1. Download and extract this ZIP file.
2. Copy `push.py` into the root of the project folder you want to upload.
3. Keep `push.py` in that folder; the script uploads the folder containing itself.
4. Open a terminal in that folder.
5. Run the command for your system:

**Windows:**

```powershell
py push.py
```

If `py` is unavailable:

```powershell
python push.py
```

**macOS / Linux:**

```bash
python3 push.py
```

The script will:

1. Check that Git and GitHub CLI are installed.
2. Check your GitHub CLI authentication.
3. Ask for the repository name (or `owner/repository`).
4. Ask whether the repository should be public. Press Enter for private.
5. Initialize Git if needed.
6. Stage the folder's changes and ask for a commit message if there are changes.
7. Create the GitHub repository if it does not already exist.
8. Push the `main` branch.

### Example session

```text
================================================
             GITHUB ONE-CLICK PUSHER
================================================

Project folder: /path/to/MyProject

Enter the GitHub repository name (or owner/repository): my-awesome-project
Make the repository public? [y/N]: n

Initializing Git repository...

Staging project files...

Commit message [Update project]: First upload

Checking GitHub repository...
Creating private GitHub repository...

Pushing to GitHub...

================================================
                 PUSH SUCCESSFUL
================================================

GitHub repository: https://github.com/your-username/my-awesome-project
```

The exact output will differ depending on whether the Git repository and GitHub repository already exist.

---

## 7. Using it for future updates

After the first successful push, keep `push.py` in your project folder.

Whenever you want to upload changes:

1. Save your project files.
2. Run `push.py` again.
3. Enter the same repository name.
4. Enter a commit message if there are changes.

The script will reuse the Git repository and the `github` remote. If there are no new changes, it will simply push the current `main` branch.

You can also create a desktop shortcut or a small launcher that runs this command:

- Windows: `py "C:\path\to\project\push.py"`
- macOS/Linux: `python3 "/path/to/project/push.py"`

---

## 8. Important: protect private files

The script stages all non-ignored files in the project folder. Before your first push, review what you are uploading.

Create a `.gitignore` file in your project folder to exclude secrets, generated files, and large folders. For example:

```gitignore
# Secrets
.env
.env.*
!.env.example
secrets/
*.pem
*.key

# Python
__pycache__/
*.py[cod]
.venv/
venv/
.pytest_cache/

# Editors and operating systems
.DS_Store
Thumbs.db
.vscode/
.idea/

# Common generated folders
build/
dist/
```

Adapt this list to your project. **Never commit passwords, API keys, private certificates, access tokens, or personal data.** If a secret was committed previously, adding it to `.gitignore` does not remove it from Git history; rotate/revoke that secret.

The example `.gitignore` included with this utility is a starting point, not a universal rule.

---

## 9. Troubleshooting

### `git` or `gh` was not found

Install the missing program using the instructions above. Close and reopen your terminal so that its PATH is refreshed.

### `gh auth status` fails

Run:

```bash
gh auth login
```

Then retry the script.

### Commit fails because name/email is unknown

Configure Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Repository creation fails

- Check that the repository name is valid.
- Check that you are signed into the intended GitHub account: `gh auth status`.
- If using `owner/repository`, make sure you have permission to create repositories under that owner.
- If a repository with that name already exists, make sure your account has access to it.

### Push is rejected

The script intentionally does not force-push. A rejection can happen if the remote repository has commits that your local folder does not have (for example, a README was created on GitHub separately). Resolve the histories deliberately before retrying. Do not use force-push unless you understand that it can overwrite remote history.

### Existing `origin` remote

The script uses a remote named `github` and leaves `origin` untouched. You can inspect remotes with:

```bash
git remote -v
```

### No new changes

If the project already has a commit and no files have changed, the script skips creating a new commit and pushes the existing `main` branch.

---

## 10. Project structure

```text
github-one-click-pusher/
├── push.py
├── README.md
└── .gitignore
```

## How it works

The Python script uses `subprocess` to run Git and GitHub CLI commands. It does not upload files through a custom server, store a GitHub token in the project, or require a Python package installation. GitHub CLI manages authentication on your computer.

## License

This project is provided as-is. You may modify it for your own workflow. Add a license file if you want to grant others explicit reuse rights.
