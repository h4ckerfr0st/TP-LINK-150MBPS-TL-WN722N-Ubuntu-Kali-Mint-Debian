

# 📡 RTL8188EUS on Ubuntu/Kali

## Monitor Mode & Packet Injection (TP‑Link TL‑WN722N v2/v3)

### Author: vip3r

### Adapter: TP‑Link TL‑WN722N v2/v3

### Chipset: Realtek RTL8188EUS

### OS: Ubuntu (20.04 / 22.04 / 24.04 tested)

---

## 1. Introduction

Modern versions of Ubuntu ship with a generic Realtek driver (`rtl8xxxu`) that **does not support proper monitor mode or packet injection**.

This tutorial shows how to:

* Install the **SimplyCEO rtl8188eus driver**
* Enable **monitor mode**
* Enable **packet injection**
* Use **aircrack‑ng**
* Keep **NetworkManager running** so internet access is not lost

---

## 2. Hardware Requirements

✅ USB Wi‑Fi adapter with **RTL8188EUS chipset**

Known compatible adapters:

* TP‑Link TL‑WN722N **v2 / v3**
* Any USB adapter using **RTL8188EUS**

❌ Internal laptop Wi‑Fi cards will NOT work

---

## 3. Verify Adapter Detection

Plug in the USB adapter and run:

```bash
lsusb
```

Expected output example:

```
Bus 007 Device 002: ID 2357:010c TP-Link TL-WN722N v2/v3 [Realtek RTL8188EUS]
```

If you do **not** see RTL8188EUS, stop here.

---

## 4. Install Required Packages

```bash
sudo apt update
sudo apt install -y build-essential git dkms \
linux-headers-$(uname -r)
```

---

## 5. Install the RTL8188EUS Driver (SimplyCEO)

### 5.1 Clone the repository

```bash
git clone https://gitlab.com/SimplyCEO/rtl8188eus.git
cd rtl8188eus
```

---

### 5.2 Build the driver

```bash
make -j$(nproc)
```

---

### 5.3 Install the driver

```bash
sudo make install clean
```

---

## 6. Blacklist Conflicting Drivers (CRITICAL)

Ubuntu auto‑loads the wrong driver unless we stop it.

Create blacklist file:

```bash
sudo tee /etc/modprobe.d/rtl8188eus.conf <<EOF
blacklist rtl8xxxu
blacklist r8188eu
EOF
```

---

## 7. Reboot (Required)

```bash
sudo reboot
```

After reboot, confirm the wrong driver is gone:

```bash
lsmod | grep rtl
```

You should **NOT** see `rtl8xxxu`.

---

## 8. Verify Driver Loaded Correctly

Plug in the adapter and run:

```bash
ip link
```

You should see a new interface similar to:

```
wlx503dd1c69c20
```

This is your **USB RTL8188EUS interface**.

---

## 9. Enable Monitor Mode

Replace `wlx503dd1c69c20` with your interface name.

```bash
sudo ip link set wlx503dd1c69c20 down
sudo iw dev wlx503dd1c69c20 set type monitor
sudo ip link set wlx503dd1c69c20 up
```

Verify:

```bash
iwconfig
```

Expected:

```
Mode:Monitor
```

---

## 10. Install Aircrack‑ng

```bash
sudo apt install aircrack-ng
```

Verify:

```bash
aireplay-ng --help
```

---

## 11. Prevent NetworkManager From Breaking Monitor Mode

### (Keep Internet Working)

Instead of stopping NetworkManager (which kills internet), we mark **only the USB adapter as unmanaged**.

### 11.1 Create NetworkManager config

```bash
sudo nano /etc/NetworkManager/conf.d/unmanaged-rtl8188eus.conf
```

Paste:

```
[keyfile]
unmanaged-devices=interface-name:wlx503dd1c69c20
```

Save and exit.

---

### 11.2 Restart NetworkManager (one time)

```bash
sudo systemctl restart NetworkManager
```

---

### 11.3 Verify

```bash
nmcli device status
```

Expected:

```
wlx503dd1c69c20  unmanaged
wlo1             connected
```

✔ Internet still works
✔ Monitor mode works

---

## 12. Test Packet Injection (Correct Method)

### 12.1 Scan for networks

```bash
sudo airodump-ng wlx503dd1c69c20
```

Wait until APs appear.

---

### 12.2 Lock to an AP channel

Example (channel 6):

```bash
sudo iw dev wlx503dd1c69c20 set channel 6
```

---

### 12.3 Test injection

```bash
sudo aireplay-ng -9 -c 6 wlx503dd1c69c20
```

Expected:

```
Injection is working!
```

or APs detected.

---

## 13. Optional Optimizations

### Disable power saving

```bash
sudo iw dev wlx503dd1c69c20 set power_save off
```

---

### Increase TX power (region dependent)

```bash
sudo iw reg set BO
sudo iw dev wlx503dd1c69c20 set txpower fixed 3000
```

---

## 14. Common Issues & Fixes

### ❌ No interface appears

* Blacklist not applied
* Reboot missing

### ❌ aireplay-ng shows “No Answer”

* Not locked to a channel
* No APs nearby
* Normal behavior if scanning not active

### ❌ Monitor mode resets

* NetworkManager still managing interface
* Check unmanaged config

---

## 15. Final Setup Summary

✔ Correct driver installed
✔ Wrong drivers blacklisted
✔ Monitor mode enabled
✔ Packet injection working
✔ Internet preserved

---

## ⚠️ Legal Notice

This guide is for **educational and authorized testing only**.
Only test networks you own or have explicit permission to audit.

---

## 🎯 Conclusion

You now have a **fully functional Ubuntu Wi‑Fi auditing setup**, equivalent to Kali — without breaking your daily internet connection.

---
