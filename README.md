# MiningStarterProgram

MiningStarterProgram is a C# Windows Forms utility that sets up an existing cryptocurrency miner to launch automatically when you sign in to Windows. It copies your mining files to a fixed folder and adds a shortcut to your account’s Startup folder.

## Requirements

- Windows with a compatible .NET Framework 4.x runtime. The project targets .NET Framework 4.5.
- An existing miner folder and the launch command for your miner.
- Write access to `C:\MiningPool\` and your Windows Startup folder.

## Getting started

1. Open [`MiningStarterProgram.exe`](MiningStarterProgram.exe) from the repository.
2. Click **Select Your Mining Folder** and choose the folder containing your miner and its configuration.
3. Click **Start Copy Progress**. The app copies the folder contents, including subfolders, to `C:\MiningPool\` and creates a `StartMining` shortcut in your Windows Startup folder. Files with the same relative path are overwritten.
4. Click **Edit Mining .bat File** to open `C:\MiningPool\StartMining.bat` in Notepad. Add or review your miner’s launch command, then save it. Use absolute paths or set the working directory in the script if your miner relies on relative paths.
5. Sign out and back in to verify that the miner starts with your Windows session.

If the selected folder already contains `StartMining.bat`, that file is copied into the destination. Otherwise, the app creates an empty script if one does not already exist.

## Disable automatic startup

Press **Win + R**, enter `shell:startup`, and remove the `StartMining` shortcut. The copied files stay in `C:\MiningPool\`.

## Build from source

On Windows, open [`sourcefile/MiningStarterProgram.sln`](sourcefile/MiningStarterProgram.sln) in Visual Studio with .NET desktop tooling and access to the .NET Framework 4.5 reference assemblies. Select **Release**, then choose **Build > Build Solution**. The executable is written to `sourcefile\MiningStarterProgram\bin\Release\`.

## License

MiningStarterProgram is distributed under the [GNU General Public License v3.0](COPYING.txt).
