# MiningStarterProgram

MiningStarterProgram is a Windows desktop utility for launching an existing cryptocurrency miner when you sign in. It copies the miner and its configuration to `C:\MiningPool\` and adds a per-user Startup shortcut that runs `StartMining.bat`.

[Download the beta release][download] · [Release details][release] · [Build from source](#build-from-source)

## Quick start

You’ll need Windows, a compatible .NET Framework 4.x runtime, and a working miner with its launch command. Your Windows account needs write access to `C:\MiningPool\` and its Startup folder.

1. Download and open `MiningStarterProgram.exe` from the [beta release][release].
2. Click **Select Your Mining Folder** and choose the folder containing your miner and its configuration.
3. Click **Start Copy Progress** to copy the files and register the Startup shortcut.
4. Click **Edit Mining .bat File** to open `StartMining.bat` in Notepad. Add or review your miner’s launch command, then save the file.
5. Sign out and sign back in to verify that your miner starts automatically.

> [!IMPORTANT]
> Running **Start Copy Progress** again overwrites matching files in `C:\MiningPool\`. If your source folder includes `StartMining.bat`, it replaces the destination script. Keep a copy of any local edits you want to retain.

## How startup works

| Item | Location or behavior |
| --- | --- |
| Mining files | The app copies the selected folder’s contents and subfolders into `C:\MiningPool\`. |
| Launch script | `C:\MiningPool\StartMining.bat` holds your miner’s launch command. The app creates a blank script when neither the source nor the destination contains one. |
| Startup shortcut | `StartMining.lnk` lives in your account’s Startup folder and points to `C:\MiningPool\StartMining.bat`. Windows runs the shortcut when you sign in to that account. |

If the miner fails to start, run the batch file manually to check the command and its output. Use absolute paths or set the working directory in the script if the miner expects files at relative paths.

### Disable automatic startup

Press **Win + R**, enter `shell:startup`, and delete `StartMining.lnk`. The copied miner and script remain in `C:\MiningPool\`.

## Build from source

The application uses C# and Windows Forms and targets **.NET Framework 4.5**. Build it on Windows using Visual Studio with .NET desktop tooling and the .NET Framework 4.5 reference assemblies.

1. Clone the repository and open [`sourcefile/MiningStarterProgram.sln`](sourcefile/MiningStarterProgram.sln).
2. Select the **Release** configuration and choose **Build > Build Solution**.
3. Find `MiningStarterProgram.exe` in `sourcefile\MiningStarterProgram\bin\Release\`.

## License

MiningStarterProgram is distributed under the [GNU General Public License v3.0](COPYING.txt).

[download]: https://github.com/berksemerci/MiningStarterProgram/releases/download/v210515.615-beta/MiningStarterProgram.exe
[release]: https://github.com/berksemerci/MiningStarterProgram/releases/tag/v210515.615-beta
