# Ultimate Cleaning PowerShell Script

A comprehensive, automated Windows maintenance script designed to clear deep system caches, remove temporary files, and optimize drive performance.

## Features
* **System Cleanup:** Empties the Recycle Bin and clears User/Windows temporary files.
* **Update & DNS Maintenance:** Flushes the DNS cache and clears the Windows Update/Delivery Optimization caches.
* **Deep Cache Removal:** Targets localized cache data for Chrome, Brave, VS Code, Zoom, OBS Studio, Python (Pip), Discord, Spotify, and NPM.
* **Diagnostic Cleanup:** Erases redundant Windows Event Logs, Crash Dumps (Minidumps), and Windows Error Reporting (WER) archives.
* **Storage Optimization:** Deletes old Volume Shadow Copies and System Restore points to free up significant disk space.
* **Drive Optimization:** Automatically runs TRIM on SSDs and defragmentation on HDDs.

## Prerequisites
* Windows 10 or Windows 11.
* Administrator privileges (the script will automatically prompt for this upon execution).

## Usage
1. Download the `ultimate.ps1` file.
2. Right-click `ultimate.ps1` and select **Run with PowerShell**.
3. Accept the User Account Control (UAC) prompt.
4. Follow the on-screen prompts regarding drive optimization.

## Warning
* **System Restore:** This script permanently deletes all Volume Shadow Copies and historical System Restore points. Ensure your system is stable before running.
* **Execution Policies:** If your system blocks the script, run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` in an elevated PowerShell window first.

## License
Distributed under the MIT License.
