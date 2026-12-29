# Shilex Footage Viewer

Copy CCTV recordings from a compatible microSD card to a Windows PC. If Windows asks you to format the card, **cancel the prompt**. Footage Viewer can read supported EXT partitions directly through a USB card reader.

**[Download for Windows 10 and 11 (64-bit)](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/latest/download/Shilex-Footage-Viewer-Windows-x64.zip)** · [Release notes and SHA-256 checksum](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/latest)

The portable app works offline and includes its own runtime. You do not need to install Python. The Windows build is unsigned. Download only from this release and check the ZIP against the published SHA-256 value.

## Copy your first recording

1. Extract the whole ZIP to a local folder. Keep the `_internal` folder beside `Shilex_Footage_Viewer.exe` and open the EXE.
2. Insert the card using a card reader. Cancel any format or repair prompt.
3. Choose the source that matches what you see.

   | What you have | What to select |
   | --- | --- |
   | Windows cannot open the camera card | Select **Restart as administrator**, then **Refresh**. Verify the model and capacity before choosing **Scan card**. |
   | A card or folder that opens in File Explorer | Select **Browse mounted card / folder**. |
   | A raw image of a supported EXT filesystem | Select **Open disk image** and choose the image. |

4. Select one recording and choose **Export selected**. Save it on a separate internal drive. Use **Export all listed** to copy all files matching the current search.
5. Select the exported recording and choose **Play exported**. If your default player cannot decode it, use **Choose VSPlayer / VLC executable** to select a trusted installed player.

## What you get

Footage Viewer copies the original recording bytes without converting them. Each export folder includes `export_manifest.csv` with source paths, file sizes, filesystem modification times, copy status and SHA-256 checksums. Keep this manifest private if it identifies a camera, site or person.

Some cameras divide recordings into fixed-size files such as `hiv00000.mp4`. One file can contain multiple events. Check the footage itself for recording times. The date shown in the file list is the filesystem modification time.

## Limits and safe handling

- The physical card reader opens the device for reading only. Windows can still write to a mounted volume independently. Use a hardware write blocker when preservation is critical.
- The app supports common EXT2, EXT3 and EXT4 layouts. It also scans folders on filesystems Windows can already read. Some card layouts, encrypted recordings, deleted files and damaged filesystems are unsupported.
- An empty list does not prove a card is empty. Clear the search box, verify the source and check any scan warnings. Avoid formatting, repairing or recording over the card.
- **Create read-only card image** requires enough space for the entire card. Work from an image when possible. If the card keeps disconnecting or reporting read errors, stop and seek specialist help.
- Use only media you are authorised to access. For playback, use a trusted player on the exported copy.

## About

[Shilex Technologies](https://shilextechnologies.com/) develops this independent utility. It is not affiliated with or endorsed by Hikvision. This repository hosts Windows downloads and documentation. The application source is not included.
