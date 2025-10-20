## 1. Device Preparation

### 1.1. Installing Termux

It is recommended to download Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/) or [GitHub](https://github.com/termux/termux-app/releases).
**The version from Google Play is outdated.**

---

### 1.2. Installing proot-distro

`proot-distro` is a utility for running Linux distributions in an isolated environment inside Android.

Install it using these commands:

```bash
pkg update
pkg install proot-distro
```

---

### 1.3. Installing a Linux Distribution

**Debian** or **Ubuntu** are recommended because they are lightweight and stable.

```bash
proot-distro install debian
# Or another distribution. To see available ones:
proot-distro list
```

---

### 1.4. Logging into the Installed Distribution

```bash
proot-distro login debian
```

---

### 1.5. Installing Dependencies

Required packages:

```bash
apt update && apt upgrade -y
apt install python3 curl
```

Install Python libraries:

```bash
pip install flask requests pyftpdlib
```

Additional packages:

```bash
apt install lxde tigervnc-standalone-server git -y
```

---

## 2. Deploying OBoard

### 2.1. Setting up VNC, Starting LXDE, and Connecting from a PC

Create the VNC configuration:

```bash
mkdir -p ~/.vnc
echo -e '#!/bin/sh\nxrdb $HOME/.Xresources\nstartlxde &' > ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
```

Set the VNC password:

```bash
vncserver :1
```

Then stop the process to apply the password:

```bash
vncserver -kill :1
```

---

### 2.2. Starting LXDE

Start the VNC server with your desired screen resolution:

```bash
vncserver :1 -geometry 2160x1080 -depth 24 -localhost no
```

The `-localhost no` parameter allows connections from other devices on the network.

---

### 2.3. Connecting from a PC

#### Linux

Install TigerVNC Viewer:

```bash
sudo apt install tigervnc-viewer
```

Find your device's IP address (from termux):

```bash
ifconfig
```

Example output:

```bash
eno1: flags=<...><UP,BROADCAST,RUNNING,MULTICAST>  mtu <...>
        inet 192.168.1.12  netmask <...>  broadcast <...>
```

You need the `inet` address (in the example, it's `192.168.1.12`).

Start TigerVNC Viewer and enter:

```
192.168.1.12:5901
```

Enter the password you set earlier with `vncserver :1`.

![viewerGUI](https://github.com/yaragirodev/oboard-project/blob/main/instructions/tigervncviewer.png?raw=true)

---

#### Windows

1. Download **TigerVNC Viewer** from the [official website](https://sourceforge.net/projects/tigervnc/files/stable/).
2. Install and run it.
3. In the *VNC Server* field, enter:

   ```
   <your-IP>:5901
   ```

   For example: `192.168.1.12:5901`
4. Click **Connect** and enter the password.

---

#### macOS

Install via Homebrew:

```bash
brew install tigervnc-viewer
```

Or download the `.dmg` file from the TigerVNC website.
In the server field, enter:

```
<your-IP>:5901
```

---

**Important:** Your PC and phone must be connected to the **same Wi-Fi network**, otherwise VNC will not connect.

---

#### After Connecting

![lxterm](https://github.com/yaragirodev/oboard-project/blob/main/instructions/lxterm.png?raw=true)

Open LXTerminal and run:

```bash
git clone https://github.com/yaragirodev/oboard-project.git
```

Next, open the file manager (PCManFM) and navigate to the `oboard-project` folder:

![pcman-folder](https://github.com/yaragirodev/oboard-project/blob/main/instructions/folders.png?raw=true)

You can delete the `instructions` folder if you want.

Navigate to the project directory and start the Flask server:

```bash
cd oboard-project
python app.py
```

The server is now running successfully.

---

### 2.4. Launching the OBoard Interface

After starting, you will see a log:

```bash
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://192.168.1.12:5000
```

Copy the address (e.g., `http://127.0.0.1:5000`) and run:

```bash
firefox --kiosk <your_URL>
```

Firefox will open in kiosk mode with the OBoard interface.

---

### 2.5. Running on the Device's Own Screen

Minimize Termux (do not close it!).
Install the **AVNC** app from [GitHub](https://github.com/gujjwal00/avnc) or Google Play.

In AVNC:

1. Enter your device's IP address.
2. Port: `5901`.
3. Enter the VNC password.
4. Save the connection and select it from the list.

![avnc\_login](https://github.com/yaragirodev/oboard-project/blob/main/instructions/avnc1.png?raw=true)

After connecting, you will see LXDE directly on your device's screen.

Done — OBoard is running!