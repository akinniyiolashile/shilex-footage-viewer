# Shilex Footage Viewer

Browse CCTV recordings and save original clips on Android or Windows. Footage Viewer works offline. **Cancel any prompt to format or repair your camera card.** Formatting can erase the recordings.

**[Download for Android 10 and later (APK)](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/download/android-v1.0.0/Shilex-Footage-Viewer-Android.apk)** · [Early release notes and SHA-256 checksum](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/tag/android-v1.0.0)

**[Download for Windows 10 and 11 (64-bit)](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/latest/download/Shilex-Footage-Viewer-Windows-x64.zip)** · [Release notes and SHA-256 checksum](https://github.com/akinniyiolashile/shilex-footage-viewer/releases/latest)

## Android quick start

1. Open the signed APK in Files to install it. Try **Recordings** with a known clip or **Open folder** for a mounted card.
2. Choose **Card image** for a raw EXT image. For an unmounted camera card, try **USB card reader** with a compatible OTG adapter and reader.
3. Search by filename, folder or modification date. Tap a clip to preview it. Compatible Hikvision HEVC previews are silent and may play in parts.
4. Select the clips you need and tap **Export originals**. The original files and a SHA-256 manifest are saved under **Downloads → Shilex**. Original audio is preserved.

This early Android release has passed computer-based reader and preview tests. Playback on a physical phone and USB reader compatibility still need field testing. Start with a backup and allow free space for a temporary copy of the clip.

## Windows quick start

The portable Windows app includes its own runtime. You do not need to install Python. The Windows build is unsigned. Download only from this release and check the ZIP against the published SHA-256 value.

### Copy your first recording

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

### Windows exports

Footage Viewer copies the original recording bytes without converting them. Each export folder includes `export_manifest.csv` with source paths, file sizes, filesystem modification times, copy status and SHA-256 checksums. Keep this manifest private if it identifies a camera, site or person.

Some cameras divide recordings into fixed-size files such as `hiv00000.mp4`. One file can contain multiple events. Check the footage itself for recording times. The date shown in the file list is the filesystem modification time.

## Limits and safe handling

- The physical card reader opens the device for reading only. Windows can still write to a mounted volume independently. Use a hardware write blocker when preservation is critical.
- The app supports common EXT2, EXT3 and EXT4 layouts. It also scans folders on filesystems Windows can already read. Some card layouts, encrypted recordings, deleted files and damaged filesystems are unsupported.
- An empty list does not prove a card is empty. Clear the search box, verify the source and check any scan warnings. Avoid formatting, repairing or recording over the card.
- **Create read-only card image** requires enough space for the entire card. Work from an image when possible. If the card keeps disconnecting or reporting read errors, stop and seek specialist help.
- Use only media you are authorised to access. For playback, use a trusted player on the exported copy.

## About

[Shilex Technologies](https://shilextechnologies.com/) develops this independent utility. It is not affiliated with or endorsed by Hikvision. This repository hosts Android and Windows downloads and documentation. The application source is not included.
