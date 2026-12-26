---
title: "Write-Blocked Disk Imaging on FRED with Tableau, FTK Imager and Autopsy"
date: 2026-10-29 18:00:00 -0500
categories: [Digital Forensics, DFIR]
tags: [Disk Imaging, Tableau, Write Blocker, FTK Imager, Autopsy, FRED, E01, Hash Verification, Chain of Custody, Digital Forensics, Project]
description: Imaging a 320 GB evidence drive through the Tableau write-blocker on a FRED workstation, recording MD5 and SHA-1 hashes, independently verifying the E01 image with FTK Imager, and loading it into Autopsy.
image:
  path: /assets/img/blog/tableau-disk-imaging-fred/image1.jpg
  alt: "Toshiba 320 GB drive connected to the Tableau write-blocker bay on the front of the FRED workstation."
---

The first rule of disk forensics is that examining a drive must not change it. In this lab I imaged a **320 GB Toshiba drive** through a hardware write-blocker, proved the copy was exact with a second tool, and then opened the image for analysis. The evidence drive itself was only ever read.

This is a follow-up to my [MicroFRED imaging walkthrough]({% post_url 2025-09-22-disk-imaging-microfred-ftk-autopsy %}), where FTK Imager did the acquisition. Here the acquisition is done by **Tableau Imager** through the write-blocker, and FTK Imager is used to check its work.

## The hardware and tools

The **FRED** (Forensic Recovery of Evidence Device) from Digital Intelligence is a dedicated forensic workstation. Its front **UltraBay 4** panel has a built-in **Tableau hardware write-blocker**, so a drive connected there can be read but never written to. The blue hot-swap trays are normal read/write bays, used for the destination drive that stores the image.

| Tool | Job |
|---|---|
| Tableau Imager | Creates the forensic image and records the hash of the original drive |
| FTK Imager | Re-hashes the image independently to prove it is an exact copy |
| Autopsy | Examines files, deleted data and artifacts inside the image |

Together they cover the three stages of an investigation: **acquire, verify, analyze**.

---

## Part 1: Connect the evidence drive

{: .prompt-warning }
> The evidence drive must go through the write-blocker. Placing it in a blue tray would let Windows modify it just by mounting it.

Connect the evidence drive's SATA data and power cables to the **UltraBay 4** ports on the front of the FRED. The destination drive, a 2 TB WD disk, goes in a blue hot-swap tray.

![HDD1, a Toshiba 320 GB drive, cabled to the UltraBay 4 ports on the FRED.](/assets/img/blog/tableau-disk-imaging-fred/image1.jpg)

Log in to the FRED and check the UltraBay lights.

![UltraBay 4 panel showing the Write Block, Power, Device and Host lights in green.](/assets/img/blog/tableau-disk-imaging-fred/image2.jpg)

**Checkpoint:** Write Block, Power, Device and Host are all green. Host may take a few seconds after login. Activity stays off until imaging starts.

---

## Part 2: Acquire the image with Tableau Imager

Open **Tableau Imager** from the desktop. Identify each drive by model and serial number, not by size. The evidence drive is the Toshiba on `PhysicalDrive2`, and the Forensic Bridge column shows it in **Read-Only Mode**.

![Tableau Imager listing four drives, with the Toshiba evidence drive in Read-Only Mode.](/assets/img/blog/tableau-disk-imaging-fred/image3.png)

Right-click `PhysicalDrive2` and choose **Acquire Device**.

![Right-click menu on the evidence drive with Acquire Device highlighted.](/assets/img/blog/tableau-disk-imaging-fred/image4.png)

The defaults need changing. The destination points at `C:\Program Files (x86)\Tableau\...`, which is the system drive, and the format is Raw/DD.

![Acquire Device dialog with the default system drive destination and Raw/DD format.](/assets/img/blog/tableau-disk-imaging-fred/image5.png)

Click **Browse** and save to `E:\New folder\IMAGE` on the destination drive.

![Save Image File dialog pointing at the destination drive.](/assets/img/blog/tableau-disk-imaging-fred/image6.png)

Set the options below and click **Submit**.

| Setting | Value | Why |
|---|---|---|
| File Format | EnCase E01 | Compressed, and stores hashes and case info |
| File Size | 2 GB | Splits the image into segments |
| Examiner Name | Shirish Inamdar | Chain of custody |
| Case ID | NOVA-FRED Tableau | Chain of custody |
| Case Notes | HDD1 Toshiba 320GB Read Only | Identifies the evidence |
| Error Recovery | Complete Recovery | Reads past bad sectors |
| Hashing | MD5 + SHA-1 | Proves the image matches the drive |

![Completed Acquire Device settings with E01 format and case details.](/assets/img/blog/tableau-disk-imaging-fred/image7.png)

Watch the job in the **Acquisition Queue**. Do not unplug anything or let the FRED sleep.

![Acquisition Queue showing the job in progress with elapsed and remaining time.](/assets/img/blog/tableau-disk-imaging-fred/image8.png)

**Checkpoint:** Status shows **Finished**. This acquisition took **1 hour 17 minutes**.

![Acquisition Queue showing the job status as Finished.](/assets/img/blog/tableau-disk-imaging-fred/image9.png)

Double-click the job to see its details. The pipeline shows the data passing through MD5 and SHA-1 hashing into the E01 output, at an average of **69.4 MB/sec** across the full 320 GB.

![Job status view showing the hashing pipeline, average rate and elapsed time.](/assets/img/blog/tableau-disk-imaging-fred/image10.png)

---

## Part 3: Record the hashes

The **Log** tab is the official record of the acquisition. It holds the source drive hash that everything else is checked against. Open it, click **Save Log**, and keep the log with the image.

![Acquisition log showing the read-only bridge mode, zero errors and the disk hashes.](/assets/img/blog/tableau-disk-imaging-fred/image11.png)

| Field | Value |
|---|---|
| Bridge access mode | Read-Only (T356789) |
| Chunks written / errors | 141 / 0 |
| Blank check status | Not Blank |
| Disk MD5 | `b001405f9c86892e69ef7b60f94d12a7` |
| Disk SHA-1 | `73fcd929257da000ba21666f490d14d047db2d03` |

Then open `E:\New folder` and confirm the image segments are there.

![Destination folder listing the E01 segment files.](/assets/img/blog/tableau-disk-imaging-fred/image12.png)

**Checkpoint:** `IMAGE.E01`, `IMAGE.E02`, `IMAGE.E03` and onward, about 2 GB each. Keep all segments together with their original names, because tools open the whole set from `IMAGE.E01`.

---

## Part 4: Verify the image with FTK Imager

Tableau Imager hashed the original drive. To prove the image is exact, a second tool has to hash the image and compare.

1. Open **AccessData FTK Imager** and go to **File > Add Evidence Item**.
2. Choose **Image File**, click **Next**, and select `E:\New folder\IMAGE.E01`.
3. Click the image in the Evidence Tree, then go to **File > Verify Drive/Image**. This option is greyed out until an image is loaded.
4. Wait for verification to finish, about 20 minutes.

![FTK Imager verify results showing matching MD5 and SHA-1 hashes.](/assets/img/blog/tableau-disk-imaging-fred/image13.png)

| Hash | Tableau (drive) | FTK (image) | Result |
|---|---|---|---|
| MD5 | `b001405f...94d12a7` | `b001405f...94d12a7` | Match |
| SHA-1 | `73fcd929...7db2d03` | `73fcd929...7db2d03` | Match |

**Checkpoint:** MD5 and SHA-1 both show **Match** across **625,142,448 sectors**. The image is a verified, bit-for-bit copy of HDD1.

{: .prompt-info }
> FTK Imager lists this volume as **Unrecognized file system**, and the first bytes in the hex view are all `FF`. That does not affect the acquisition or the verification, because both work on sectors, not files.

---

## Part 5: Analyze in Autopsy

Open **Autopsy** and create a **New Case**. I used the case name `IETFRED` with the base directory `E:\New Folder (2)`. Keep case files off the system drive.

![Autopsy New Case Information dialog with the case name and base directory.](/assets/img/blog/tableau-disk-imaging-fred/image14.png)

Click **Add Data Source**, choose the data source type, and select `IMAGE.E01`.

![Autopsy file picker selecting IMAGE.E01 as the data source.](/assets/img/blog/tableau-disk-imaging-fred/image15.png)

Wait while Autopsy processes the image and runs the ingest modules.

![Autopsy adding the data source to the case database.](/assets/img/blog/tableau-disk-imaging-fred/image16.png)

Go to **File Views > File Types > By Extension** to review what was found.

![Autopsy By Extension view listing one video file.](/assets/img/blog/tableau-disk-imaging-fred/image17.png)

**Checkpoint:** The case loads with Data Sources, File Views, Deleted Files and Analysis Results. **By Extension** lists one video file, which is consistent with the **Not Blank** result in the Tableau log.

---

## Takeaways

- **Write-block first.** The evidence drive goes through the UltraBay, never a hot-swap tray.
- **Identify drives by serial number.** Size alone is not enough to tell them apart safely.
- **Change the defaults.** Set the destination drive and image format before submitting.
- **Verify with a second tool.** Matching hashes from Tableau Imager and FTK Imager show the image is exact.
