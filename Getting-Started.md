# Getting Started

## 1. Prepare the phone

1. Upgrade Android to **V25**, following Planet's [firmware installation guide](https://support.planetcom.co.uk/index.php/Cosmo_Android_Firmware_Manual_Installation). The sequence is **V19 → V22 → V23 → V25**; start from your installed version.
2. Install [rooted Android V25](https://support.planetcom.co.uk/index.php/Rooted_Android_For_Cosmo) and boot **ROOTED_ANDROID**.
3. Insert a **FAT32 microSD card** containing the extracted rooted V25 installer.

### Update Magisk

Open **Magisk → App → Update app**. Install the update and reopen Magisk. Repeat until **Latest** and **Installed** match.

![Updated Magisk app](images/magisk/1-App-Install.png)

### Patch the rooted boot image

1. In Magisk's upper card, tap **Install**. Keep **Recovery mode** enabled and select **Patch firmware / image**.

   ![Patch firmware / image](images/magisk/2-Patch-Firmware-Image.png)

2. Choose **Select from storage → OK**.

   ![Select from storage](images/magisk/3-Select-From-Storage.png)

3. Select your **SD card** in the sidebar.

   ![Select the SD card](images/magisk/4-Pick-SD-Card.png)

4. Open **cosmo-customos-installer**.

   ![Open the installer directory](images/magisk/5-Pick-cosmos-custominstaller-Dir.png)

5. Select **root-boot.img** and wait for patching to finish.

   ![Select root-boot.img](images/magisk/6-Pick-root-boot-img.png)

### Replace the image on the SD card

1. Open **Files**.

   ![Files app](images/magisk/7-Open-Files-App.png)

2. In **Downloads**, long-press **magisk_patched-…img** and choose **Move to…** from the three-dot menu.

   ![Move the patched image](images/magisk/8-Downloads-Move-To.png)

3. Choose **SD card → cosmo-customos-installer → MOVE**.

   ![Choose the installer directory](images/magisk/9-Copy-To-customos-installer-Dir.png)

4. Delete the old **root-boot.img**.

   ![Delete root-boot.img](images/magisk/10-Delete-Old-Boot-Img.png)

5. Long-press **magisk_patched-…img** and choose **Rename**.

   ![Rename the patched image](images/magisk/11-Rename-New-Img.png)

6. Rename it to **root-boot.img**.

   ![Enter root-boot.img](images/magisk/12-Rename-To-root-boot-img.png)

### Resize the partitions

Boot into [Planet recovery](https://support.planetcom.co.uk/index.php/Rooted_Android_For_Cosmo). Choose **Change the partition table of your COSMO → Reserve all space for Linux**. **This erases the phone's data.**

### Install the patched rooted Android image

1. In recovery, select **Install custom OS → Install Rooted Android for Firmware V25 → ROOTED_ANDROID**.
2. Reboot into **ROOTED_ANDROID**.
3. Open **Magisk → Superuser → +**.

   ![Add a root permission](images/magisk/13-Superuser-Add.png)

4. Enable **Shell** (`com.android.shell`).

   ![Grant Shell root access](images/magisk/14-Grant-Superuser-Shell.png)

## 2. Prepare the computer

Use an x86-64 Linux computer with:

- Git, GNU Make, Python 3, OpenSSL, and XZ tools.
- [Docker Engine](https://docs.docker.com/engine/install/) with [access for your user](https://docs.docker.com/engine/install/linux-postinstall/).
- [QEMU/binfmt ARM64 support](https://docs.docker.com/build/building/multi-platform/#qemu) (`qemu-user-binfmt` and `binfmt-support` on Debian/Ubuntu).
- Device-tree tools (`device-tree-compiler`).
- [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools), with `adb` on your `PATH`.
- NetworkManager for USB deployment.

Clone the repository:

```sh
git clone --recurse-submodules https://github.com/SteffenBlake/CosmOS.git
cd CosmOS
```

On the phone, enable **Developer options → USB debugging**, connect a USB data cable, and accept the authorization prompt.

### Enable Linux USB access

Run on the computer from the repository:

```sh
sudo install -m 644 tools/70-cosmos-console.rules /etc/udev/rules.d/70-cosmos-console.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=tty --action=change
```

## 3. Install CosmOS

1. Keep the phone connected and booted into **ROOTED_ANDROID**, with the microSD card inserted.
2. From the repository on the computer, run:

   ```sh
   make install
   ```

3. Choose the device and SD card, enter account settings, and approve erasing the card.
4. Boot the phone into recovery. Select **Install custom OS → CosmOS (replaces Linux) → DEBIAN_KDE**. **This replaces the Linux partition's contents.**
5. Reboot into **DEBIAN_KDE**.
6. Log in with the account chosen during installation. The defaults are **cosmos / cosmos**; the default password must be changed at first login.
7. Connect to Wi-Fi, complete configuration, and select **Save and Apply**. Setup installs the software and opens Neovim.

The initial keyboard layout is **Japanese (Cosmo keyboard)**. Change it in the configuration tool's **System** tab.

## 4. Update packages

On the phone, open **Space → System → Packages**, or run:

```sh
sudo apt update
sudo apt upgrade
```

## Deploy a checkout over USB

Boot CosmOS, connect the phone to the computer, and close other USB serial terminals. From the repository, run:

```sh
git pull --recurse-submodules
make deploy
```

Deployment synchronizes changed files and deletions, installs changed local packages, and applies changed provisioning inputs. Session changes restart the desktop; kernel changes require a reboot.

## Change settings

On the phone:

```sh
cosmos config
```

Enable **Automatic login** in the System tab after changing the initial password.
For personal Neovim tweaks, see [Personal Neovim Configuration](Personal-Neovim-Configuration).
