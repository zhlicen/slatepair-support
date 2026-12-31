# SlatePair · Headshot QR Slates

Use one iPhone or iPad, a separate camera, and your existing JPEG workflow. SlatePair helps a photographer check which pictures belong together before copying the approved sets. Runs in English on iOS or iPadOS 17 and later.

[Support](https://github.com/zhlicen/slatepair-support/issues/new) · [Privacy policy](PRIVACY.md)

## Try it without a camera

Open the sample shoot. Tap **Scan practice roll** to run the actual scanner on 11 illustrated JPEGs. You should see two complete pairs. Three files are held because the middle take lacks an end slate. Tap Alex Chen, check each picture, and approve only if both match. You can test making a local copy. Practice exports are real files and can be removed in Files.

## Prepare a shoot

1. Use a fresh camera folder and consecutive filenames. Stick to one camera, one prefix and one digit width, such as DSC_0320.JPG. Turn off automatic renaming on import. Keep an independent backup of the originals.
2. Test a short sequence at the location. Avoid glare and screen banding. Focus on the whole code with the white border visible. Aim to fill at least a third of the frame with the square. Photograph both ends, transfer the files, then test that both codes read before starting work.
3. Tap **New shoot**. Enter a title and paste one label per line, up to 300 people. Use an alias or studio ID where possible. The numbers distinguish people who have the same name. Keep your device locked when unattended.
4. Confirm the person against your roster, then tap that row. Photograph **START** with the separate camera. Tap **Start photographed**, shoot 1–60 portraits of that person and then photograph **END**. Only now tap **Finish after end photo**. Each retake needs its own pair. The code carries the take ID and side, not a name or contact details.
5. If interrupted, use Pause, then resume the active slate. If a code was missed while shooting, use a new take for a fresh pair. Avoid deleting or renumbering files between the two markers.

## Inspect and copy

In Files, place up to 500 JPEGs in one local folder. Use JPEGs of at most 60 MB each. Keep each pair in the same batch. Do not combine cameras, cards or numbering cycles. RAW, HEIC, hidden files and subfolders are ignored.

Open the corresponding shoot, select **Check camera files**, and select the folder itself. Allow access to that folder if asked. Keep the app open. Your completed take history lives on this device, so keep the app and shoot until every folder has been checked.

A pair is a proposed file range. No face or identity matching is performed. Inspect each thumbnail and compare with your records. If a preview shows a slate, another person or anything unclear, leave that pair out and inspect the full-size originals. A wrong roster tap, an unrecognized code or photographing more than one person between codes can produce an incorrect proposal. A file number gap, unexpected marker, duplicate code or broken JPEG can prevent automatic matching. An unrelated QR code in a portrait can also interrupt a pair.

Only approved portraits are copied. In **Files → On My iPhone** or **On My iPad → SlatePair**, open the new folder named on the receipt. P001-T002 means roster entry 001 and take 002. Index.csv lists the filenames, bounds and numbers. Names are optional and off by default. Copies retain original metadata, including any recorded location. Nothing is sent to anyone automatically.

## Troubleshooting

- If a folder cannot be read, download the originals locally, check available space and retain their numbered names. Confirm that the camera has not rolled over from 9999 to 0001.
- If a take is missing, compare the filenames, look for both markers and check that the same shoot is selected. Review unmatched files manually. Keep the source until delivery is verified.
- If copying is interrupted, confirm that the folder is connected and unchanged, check device storage, and scan again. Every successful export creates a new folder. Delete duplicate exports separately in Files.
- [Report a problem](https://github.com/zhlicen/slatepair-support/issues/new) using your app version, iOS version and fictional steps. GitHub requires an account. Issues are public. Do not post photos, codes, names, rosters, contact details or exported indexes.
