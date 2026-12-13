# Money_Manager — Desktop App Downloads

**Money_Manager** is a local-first personal finance application with a Liquid Glass UI, multi-user **Liquid Sign-In**, isolated per-user SQLite databases, and 11 customizable 60·30·10 color themes.

This repository hosts the **compiled desktop releases only** for **macOS** and **Windows**.

---

## Download & Install

### macOS

1. Open the [**Releases**](https://github.com/junkit0918-JJJ/Money_Manager-Releases/releases) page and click the latest release.
2. Under **Assets**, download **`Money_Manager-macOS.zip`**.
3. Open **Downloads** in Finder and double-click **`Money_Manager-macOS.zip`** to unzip it. You will see **`Money_Manager.app`**.
4. Drag **`Money_Manager.app`** into your **Applications** folder.
5. Open **`Money_Manager.app`**:
   - **First launch only (macOS Gatekeeper):** Because the app is not signed with a paid Apple Developer certificate, macOS may show a warning that the developer cannot be verified.
     - **Option A (Finder):** **Right-click** (or `Control`-click) `Money_Manager.app` → click **Open** → click **Open** in the confirmation dialog.
     - **Option B (Terminal, if macOS still blocks it):** Run:
       ```bash
       xattr -cr /Applications/Money_Manager.app
       ```
       Then double-click `Money_Manager.app` normally.
6. On launch, click **Create an account** on the Liquid Sign-In screen to set up your username, login email, and password (or sign in to an existing account).

#### Updating on macOS
1. Download the new **`Money_Manager-macOS.zip`** from the latest Release and unzip it.
2. Drag the new **`Money_Manager.app`** into **Applications** and click **Replace**.
3. Your saved accounts, transactions, and settings stay intact in `~/Library/Application Support/Money_Manager/`.

---

### Windows

1. Open the [**Releases**](https://github.com/junkit0918-JJJ/Money_Manager-Releases/releases) page and click the latest release.
2. Under **Assets**, download **`Money_Manager-Windows.zip`**.
3. Locate **`Money_Manager-Windows.zip`** in **Downloads**, right-click it, choose **Extract All...**, and extract it to a permanent folder (for example, `Documents\Money_Manager` or `Desktop\Money_Manager`).
4. Open the extracted **`Money_Manager`** folder and double-click **`Money_Manager.exe`**.
   - **First launch only (Windows SmartScreen):** If Windows Defender SmartScreen shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
   - *(Keep `Money_Manager.exe` together with the `_internal` folder inside the extracted directory—do not move the `.exe` out on its own.)*
5. On launch, click **Create an account** on the Liquid Sign-In screen to set up your username, login email, and password (or sign in to an existing account).

#### Updating on Windows
1. Download and extract the new **`Money_Manager-Windows.zip`** from the latest Release.
2. Replace your old extracted **`Money_Manager`** folder with the new one.
3. Your saved accounts, transactions, and settings stay intact in `%LOCALAPPDATA%\Money_Manager\`.
