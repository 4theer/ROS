# Assignment 4 – Installing a Linux System and Running ROS

## Overview

This assignment required installing a Linux system and getting ROS (Robot Operating System) running, then documenting the installation process and any problems encountered.

I chose **WSL2 (Windows Subsystem for Linux)** running **Ubuntu 22.04 LTS**, since it avoids dual-booting or setting up a full virtual machine. I installed **ROS 2 Humble**, which is the ROS 2 distribution used with Ubuntu 22.04.

## Installation Steps

### 1. Install WSL2 and Ubuntu 22.04

```powershell
wsl --install -d Ubuntu-22.04
```

After the installation completed, Ubuntu was launched and the Linux username and password were configured.

### 2. Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. Set the locale

```bash
sudo apt install locales -y
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
```

### 4. Add the ROS 2 apt repository

The official `ros2-apt-source` `.deb` package was used to configure the ROS 2 repository:

```bash
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infra/ros-apt-source/releases/download/<version>/ros2-apt-source_<version>_<codename>_all.deb"
sudo apt install /tmp/ros2-apt-source.deb -y
sudo apt update
```

### 5. Install ROS 2 Humble

```bash
sudo apt install ros-humble-desktop -y
```

The installation completed successfully after fixing the repository/package index issue described below.

### 6. Source ROS automatically

To make ROS available automatically whenever a new terminal is opened:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 7. Verify the ROS installation

The installation was verified using:

```bash
ros2 --version
echo $ROS_DISTRO
```

The ROS distribution was correctly detected as:

```text
humble
```

ROS 2 commands were also available from the terminal, confirming that the installation and environment setup were successful.

## Problems Faced

### 1. Distro not appearing after the first WSL installation

After the first:

```powershell
wsl --install -d Ubuntu-22.04
```

the output said that the changes would not be effective until the system was rebooted. Ubuntu did not appear in the Start Menu, and launching it manually failed with `WSL_E_DISTRO_NOT_FOUND`.

Running:

```powershell
wsl --list --verbose
```

confirmed that no distributions were registered.

**Fix:** Windows was rebooted and the installation command was run again. The second installation completed correctly and Ubuntu opened for the first-run setup.

### 2. Long commands were corrupted when pasted into the classic PowerShell console

Several long commands were accidentally modified while being pasted, including:

- A `curl` command split across two lines, causing `curl: option -o: requires parameter`.
- A filename typo where `ros-archive-keyring.gpg` was downloaded but the repository configuration referenced `ros-archive-keyrings.gpg`, resulting in `NO_PUBKEY` and repository signature errors.
- Additional typing/paste errors such as `rps-archive-keyring.gpg` instead of `ros-archive-keyring.gpg`, and `http:packages...` instead of a correctly formatted URL.

**Fix:** The console's right-click paste method was used, and long manual repository configuration commands were avoided where possible. The official `ros2-apt-source.deb` package was then used to simplify the repository setup.

### 3. Heredoc terminator typo

While creating the repository source file using a heredoc, `E0F` (zero) was accidentally entered instead of `EOF` (letter O). Bash therefore did not recognize the closing marker correctly, and the repository file became invalid. This resulted in an error similar to:

```text
Malformed line 2 ... (type)
```

**Fix:** The heredoc method was abandoned and the repository configuration was completed using a simpler single-line command.

### 4. `Unable to locate package ros-humble-desktop`

After configuring the ROS repository, the command:

```bash
sudo apt install ros-humble-desktop -y
```

initially returned:

```text
Unable to locate package ros-humble-desktop
```

This happened because the ROS package index had not been correctly picked up by `apt`.

**Fix:** The ROS repository configuration was corrected and the package lists were refreshed with:

```bash
sudo apt update
```

After the package index was refreshed successfully, the installation command was run again:

```bash
sudo apt install ros-humble-desktop -y
```

This time the package was found and ROS 2 Humble was installed successfully.

## Final Verification

After installation, the ROS environment was sourced:

```bash
source /opt/ros/humble/setup.bash
```

Then the following commands were used to verify the installation:

```bash
ros2 --version
echo $ROS_DISTRO
```

The output confirmed that the ROS 2 environment was available and that the active distribution was:

```text
humble
```

The ROS 2 command-line interface was therefore working correctly.

## Result

The assignment was completed successfully.

- **WSL2:** Installed and working
- **Ubuntu 22.04 LTS:** Installed and working
- **ROS 2 Humble:** Installed successfully
- **ROS 2 repository:** Configured correctly
- **ROS environment:** Sourced successfully
- **ROS distribution:** Confirmed as `humble`
- **Installation problems:** Resolved and documented

The main difficulties were related to the initial WSL installation, command-paste errors, repository configuration, and the ROS package index. After correcting these issues and refreshing the package lists, ROS 2 Humble was installed and verified successfully.
