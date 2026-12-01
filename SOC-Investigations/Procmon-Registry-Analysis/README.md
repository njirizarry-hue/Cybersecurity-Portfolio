# Registry & Behavior Analysis with Procmon

## Goal

Track:

- Registry changes
- File activity
- Process behavior

## Objective:

The goal of this lab is to demonstrate how Process Monitor (Procmon) can be used to observe real-time registry activity on a Windows system. This includes tracking registry changes, file activity, and process behavior. These are applicable to aid troubleshooting, system administration and malware analysis.

## Environment

- **Host:** Windows 10 Virtual Machine
- **Tool:** Sysinternals Process Monitor (Procmon)
- **Scenario:** User-initiated application interaction (Notepad)

## Methodology

When in a Microsoft Windows environment there may be times that we need a tool that can do real-time monitoring for troubleshooting, malware analysis or just system administration and monitoring. Utilizing Procmon, aka, Process Monitor can aid with these tasks. I am showing how this tool can be used and observe what is happening on the Registry of a Windows workstation, a VM that I set up with Windows 10 for this example.

Process Monitor (Procmon) was used to investigate system activity following suspicious or irregular behavior within the Windows environment. Then intentionally, try to reproduce any irregularities and then diagnose an ongoing or known issue. After launching Procmon, real-time system activity becomes immediately visible.

After installing and launching on Windows 10 VM, I started a clean capture.

In the following example, I am just going to launch the Notepad application and make some changes and save it. Inside of the Notepad I typed a sentence then I changed the font of the text to Roman. Then saved the file and closed Notepad. At this point I stop the capture for this scenario. This will give me some points of interest to investigate inside this example.

Filtering the results to find the processes name by looking specifically for `Notepad.exe` and including in my field for drilling down to easily search further. Within the filter, I turned off other irrelevant activities to only allow me to focus on the Registry.

<img width="624" height="454" alt="image" src="https://github.com/user-attachments/assets/729cfd1d-1d52-40f4-83c1-6bc4bc9cd4f2" />

The intent here is to show what the applications' settings get stored in the Registry. Process Monitor captures low-level system activity including registry, filesystem, process, and thread events using kernel-level monitoring drivers. In this scenario, I am looking for Registry changes which this tool is tracking. The Operations such as `RegSetValue`, `RegCreateKey` or `RegDeleteValue` are some operations I am looking for to start my investigation example.

- `RegSetValue` = Changing of a value
- `RegCreateKey` = Creating a new key
- `RegDeleteValue` = Deleting a value.

For every change, Procmon logs a few things.

- **Process Name & PID** = Names which application made the change.
- **Registry Path** = The registry location (`HKCU\Software\Microsoft\Notepad`)
- **Detail** = The column shows old or new data that was written (Ex. a DWORD changed from 0 to1
- The **Result** column shows whether the operation succeeded or it failed. This allows analysts to verify whether a registry operation completed successfully or failed.

Then look at the Detail column to ascertain the action of the process that was performed.

In the screenshot below:

I highlighted the change I made to the font when using Notepad.

<img width="624" height="597" alt="image" src="https://github.com/user-attachments/assets/d9171f25-cfe1-4fac-9d1e-8b670907616e" />

The changing of value occurs by noticing the `RegSetValue`. Then my Registry path is `HKCU\Software\Microsoft\Notepad`. The detail column shows what was changed. Result noted as successful. Ctrl+F, using the find feature at this point could be helpful as well if you have some ideas or other information to use to search through more efficiently.

Registry activity was monitored using Process Monitor while modifying Notepad settings. Filtering for `notepad.exe` revealed registry writes to `HKCU\Software\Microsoft\Notepad`. Specifically, font-related values such as `lfFaceName` were updated, demonstrating how user preferences are stored and modified in the Windows registry.

## Analysis

In this scenario, it was meant to demonstrate how a user's actions changed an application's behavior and propagated into a registry change. Showing how malware can persist, then how this tool shows settings tracked, and this is how an analyst can detect changes.

This asks the next question:

**How would I know if what I am looking at truly matters?**

I just made a change to a Notepad document. It brings up some questions to help define a potential investigation. Just a few questions to consider…

- What caused it?
- Did a user open Notepad?
- Or did a process randomly modify it?

### NORMAL

In my example, yes, someone did open it and we could ask that question.

### SUSPICIOUS

Seeing something like: `powershell.exe` then `RegSetValue` in a path for the Notepad key. The question would be, why is PowerShell modifying Notepad settings?

### A different scenario; high-risk one:

Looking at the target, if the path were something like `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` or `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`. This runs at startup. This is where malicious could be stored to persist in one's machine.

**Here's a Malware change example:**

- `RegSetValue`
- Path and key: `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
- Value: `updater.exe`

These could be changes that make the difference between my Notepad example and how malware could be persistent and something much more malicious.

**My case:** `lfFaceName = Roman`

This is some cosmetic change.

**The malware case:** `virus.exe` added to the Run key.

This executes at every login to the machine.

| | Benign Example | Suspicious Example |
| --- | --- | --- |
| Process | `Notepad.exe` | `Powershell.exe` |
| Registry Path | `HKCU\Software\Microsoft\Notepad` | `HKLM...\CurrentVersion\Run` |
| Value | `lfFaceName = Roman` | `updater.exe` |
| Impact | Font preference saved | Executes at every login |

## Key Takeaway

Registry entries alone are not automatically malicious. Effective analysis requires evaluation:

- Context
- Process Behavior
- Registry Location
- User Activity
- Persistence impact

The same registry operation may be benign in one scenario and suspicious in another depending on how and where it occurs.

## Summarizing the practice lab:

While analyzing registry activity, it was observed that `notepad.exe` modified values within `HKCU\Software\Microsoft\Notepad` to store user preferences such as font selection. This activity was determined to be benign based on process context, registry location, and the nature of the modification. In contrast, similar registry modifications in startup-related keys or initiated by unexpected processes could indicate malicious persistence mechanisms.
