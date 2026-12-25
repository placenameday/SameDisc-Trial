# SameDisc · Append to a disc on your Mac

**Start a disc on Windows, add files on your Mac, then keep going on Windows.**

SameDisc is a terminal app for macOS. Drag files into the window, review the changes and burn the next session. Old and new files appear together without burning the original files again.

Sometimes we need to share work files between a Mac and a Windows PC using a disc. A colleague burns a report on Windows. You add your review notes to the same disc on your Mac, then hand it back. Your colleague can open both files on Windows.

**[Request a trial](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)** · [简体中文](README.md) · Swift R19 · Apple Silicon · macOS 13+

![SameDisc showing eight files on a CD-R and two new photos marked + Add.](assets/edit.png)

## Add the rest of your travel photos

You burned the first two days of a trip to a CD-R on Windows. The photos from days three and four are on your Mac. If the disc is still open for writing, you can add the rest of the trip to the same disc.

### Add two photos on your Mac

Open the disc in SameDisc and drag the two photos from Finder into the terminal. The green `+ Add` labels above mark the new files. Press `Tab` to see just the changes, then press Return to review the files and estimated space required.

![Review of two new photos with an estimated 33.3 MiB required and Finalize disc unchecked.](assets/review.png)

**Want to add more later? Leave “Finalize disc” unchecked.** That's the default. Select `Burn` and press Return to start writing. SameDisc reads the data back to verify the write.

### Two sessions, one directory

Reopen the disc on your Mac. The header now reads `2 sessions · 10 files`, with photos from all four days listed together.

![The disc reopened in SameDisc on the Mac showing two sessions, ten files and all four days in one directory.](assets/result.png)

**Back on Windows**, open the disc in File Explorer to see the same four days together. Add more photos with Nero or bring the disc back to your Mac.

## Organize existing files

- **Update a folder.** Drag it in again to detect changes by content. For matching names, replace the file, keep both or skip it.
- **Move several items.** Mark items with Space and press `M` to move them. Use `A` to import an existing folder or `B` to create a folder on the disc.
- **Recover an earlier version.** Compare two sessions, restore files from a specific session and verify their contents.

## Common questions

**How should I start a disc on Windows?**

For a CD-R in File Explorer, choose “With a CD/DVD player.” In Nero, start a multisession data disc. Leave the disc open for another session.

**What do I need?**

An Apple Silicon Mac running macOS 13 or later and a burner for your media. SameDisc supports CD-R, DVD-R and single-layer DVD+R. To add to an existing disc, check that its format is supported, it is still open for writing and it has room for another session.

**Does removing a file free up space?**

No. The file disappears from the latest directory, but earlier sessions still contain the data. Removing a file does not securely erase it.

## Request a trial

[Open the trial form](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml) with your GitHub account. Select your Mac type and what you want to try. Disc type is optional.

Your request creates a **public GitHub issue**. Everyone can see your username and answers. Please omit contact details, serial numbers, real filenames, screenshots, logs and disc contents. A maintainer will reply in the issue and arrange trials individually. Source code and installers are private.
