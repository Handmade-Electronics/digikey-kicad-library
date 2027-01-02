# DigiKey KiCad library, corrected by Handmade Electronics

## What the version name means

```
v11-rc1-HE.3.1
 │   │  │  │ └─ Goes up for a few small corrections
 │   │  │  └─── Goes up for new parts, new checks or many corrections
 │   │  └────── HE: Handmade Electronics. Our own version number follows
 │   └───────── KiCad's test version: release candidate 1. Gone when KiCad 11 is finished
 └───────────── The KiCad version you need
```

- **Before HE:** the KiCad version the files are for.
- **After HE:** our library version. Releases with the same HE number have the same parts and corrections.

## Which version do I need?

| Your KiCad | Use this release | Status | |
|---|---|---|---|
| **KiCad 10** | **v10-HE.3.1** | Use this one for real projects | [Download](https://github.com/Handmade-Electronics/digikey-kicad-library/releases/tag/v10-HE.3.1) · [What changed](https://github.com/Handmade-Electronics/digikey-kicad-library/blob/v10-HE.3.1/CHANGELOG.md) |
| **KiCad 11** (release candidate 1 or newer) | **v11-rc1-HE.3.1** | Test version | [Download](https://github.com/Handmade-Electronics/digikey-kicad-library/releases/tag/v11-rc1-HE.3.1) · [What changed](https://github.com/Handmade-Electronics/digikey-kicad-library/blob/v11-rc1-HE.3.1/CHANGELOG.md) |
| KiCad 9 or older | None of ours | | See [older versions of KiCad](#older-versions-of-kicad) |

- **KiCad 10 cannot open the KiCad 11 version.** Its files use KiCad 11's new format.
- **The KiCad 11 version is for testing.** KiCad 11 is not finished, and its file format may still change.
- Read the change log before you update, whichever number went up.

## About this library

A KiCad library of 1,073 parts. Each symbol is linked to one footprint and has the manufacturer's part number.

**Our goal is accurate footprints.** When you use a part from this library, its footprint should match the manufacturer's specification. We are not trying to list everything DigiKey sells.

> This is an independent, corrected copy of [DigiKey's original library](https://github.com/Digi-Key/digikey-kicad-library), which DigiKey describes as unmaintained. **It is not an official DigiKey release.**

**[What the words mean](DEFINITIONS.md)**

## What is different in the KiCad 11 version

The two versions have the same parts, pads, holes and fixes. The KiCad 11 version uses KiCad 11's file format and adds these KiCad 11 features:

- **Part height.** Every footprint stores how far the part rises above the board. For 476 of the 507 footprints it comes from a datasheet, and is the largest height the datasheet allows. The other 31 use the height of our 3D model. [part-heights.csv](https://github.com/Handmade-Electronics/digikey-kicad-library/blob/v11-rc1-HE.3.1/part-heights.csv) shows the source of each one.
- **Simple 3D bodies.** Every footprint also has a plain block for export to mechanical design software in IDF format. It is switched off in the 3D viewer, so you see the detailed model.
- **Footprint links.** Every symbol lists the exact footprint made for it.
- **Pin maps.** A symbol can now use a footprint whose pads are numbered differently. Only PZT2222A needs this today.
- **Non-component pads.** Copper that no part is soldered to is marked as such. Only DRV8833PWPR has this.

## What we corrected

We compared the footprints with the manufacturers' datasheets and drawings, and fixed the ones that were wrong. The [change log](CHANGELOG.md) lists every part we changed, why, and which document we used. Where the pads changed, a picture shows the old pads in red and the new pads in green.

We also added missing vias, and areas to keep free of copper.

Many connectors and radio modules also show where the edge of your board goes. Radio modules with a built-in antenna show where to keep copper away, if the manufacturer gives that information.

## Newer parts for older ones

Many parts in the original library are no longer made. For 28 of them, KiCad now shows a newer part:

- **Search for the old part number** and you see both the old and the new part.
- **The old part's description** names the newer one and says how well it fits: same footprint and pins, different footprint, different pins, or a different design.

Compare the ratings in both datasheets before you swap a part. The [change log](CHANGELOG.md) says whether the manufacturer named the replacement or we chose it.

## Who does the work

Claude, an AI assistant, does most of the measuring, comparing and editing. The owner of Handmade Electronics directs the work, personally inspects every change, and approves it before it is published. Nothing is uploaded without that approval.

## Before you order a board

- **Check the footprint against the part's datasheet.** Our corrections come from documents. We have not test-fitted the parts.
- **Check that the part is still sold.** Status labels such as Active may be out of date.
- **Look at the parts we could not check:** for E8199-001-01 and 29 other footprints we had no usable manufacturer's drawing. They are listed in the [change log](CHANGELOG.md), under "Not checked" in v10-HE.2.0. We have checked PZT2222A from that list since then.
- **Set the smallest hole to 0.2 mm.** Many footprints have vias with 0.2 mm holes under the chip. In KiCad, go to *File → Board Setup → Design Rules → Constraints*.
- **Ask your board manufacturer about the vias.** Check that they can drill 0.2 mm holes. Ask for **tented** vias, which means covered with solder mask. You do not need filled vias, but ask about them if a part will run hot.

## Install

Install the package or install by hand. Do not do both, or every part shows up twice.

**Already using this library?** Keep installing it by hand. Your designs use the library names without `PCM_`.

### Install the package (easiest)

Add our web address to KiCad once. KiCad then finds the right version and offers updates itself.

1. In KiCad's main window, open the **Plugin and Content Manager** and click **Manage**.
2. Click the **+** button, paste this address and save:

   ```
   https://raw.githubusercontent.com/Handmade-Electronics/digikey-kicad-library/kicad-packages/repository.json
   ```

3. Choose **Handmade Electronics** in the list at the top, then open the **Libraries** tab.
4. Click **Install**, then **Apply Pending Changes**.
5. Close KiCad and open it again. All the symbols and footprints are now in your library lists.

KiCad puts `PCM_` in front of the library names. Keep it, because the symbols use that name to find their footprints.

**To update:** when a new version is out, KiCad shows a number on the **Plugin and Content Manager** button. Open it, click **Update**, then **Apply Pending Changes**.

**To remove:** find the library on the **Installed** tab and uninstall it.

**Version numbers in KiCad:** KiCad's package list only shows plain numbers.

| KiCad shows | Our release |
|---|---|
| 10.3.1 | v10-HE.3.1, for KiCad 10 |
| 11.3.1 | v11-rc1-HE.3.1, for KiCad 11 release candidate 1 |

The first number is the KiCad version. The other two are our HE number.

#### Install the package from a file

Use this if the computer with KiCad has no internet connection.

1. Open the release for your KiCad from [the table above](#which-version-do-i-need). Under **Assets**, download the file that ends in `-package.zip`. Do not unzip it.
2. In the **Plugin and Content Manager**, click **Install from File** and choose the file. Then restart KiCad.

**Did you install from a file in KiCad 10 and want updates?** Uninstall it, restart KiCad, then install it from the web address. Your designs keep working, because the library names stay the same.

### Install by hand

The steps are the same for both versions.

1. Download **Source code (zip)** for your KiCad from [the table above](#which-version-do-i-need). Unzip it somewhere permanent, because KiCad reads the files from there. If you use both versions, give each its own folder.
2. In KiCad, choose **Preferences → Manage Symbol Libraries**. On the **Global Libraries** tab, click the folder button. Open the `digikey-symbols` folder and select all the `.kicad_sym` files.
3. Choose **Preferences → Manage Footprint Libraries**. On the **Global Libraries** tab, click the folder button and select the `digikey-footprints.pretty` folder.
4. Check that the footprint library's nickname is exactly `digikey-footprints`. The symbols use this name to find their footprints.
5. **KiCad 11 only:** if it copied your settings from KiCad 10, remove the old DigiKey libraries from both lists first. They point to the KiCad 10 files.

Every footprint has a 3D model stored inside it, so the 3D viewer needs no extra setup. Just under half of the models are KiCad's own. Most of the others were drawn for this library from the manufacturers' drawings, and they are simplified.

### Update from an older copy

**Moving a project to KiCad 11? Make a copy of it first.** Once KiCad 11 saves it, KiCad 10 may not be able to open it.

Finished designs keep their own copies of the old symbols and footprints. Read the top of the [change log](CHANGELOG.md) before you update one. **Update the symbol and footprint together**, because some parts have new pin numbers or a new footprint.

### Older versions of KiCad

Damien LaRocque keeps versions for KiCad [6](https://github.com/IamPhytan/digikey-kicad-library/tree/v6), [7](https://github.com/IamPhytan/digikey-kicad-library/tree/v7), [8](https://github.com/IamPhytan/digikey-kicad-library/tree/v8) and [9](https://github.com/IamPhytan/digikey-kicad-library/tree/v9). They do not include the corrections made here.

## What is in the library

| Folder or file | Contents | KiCad 10 | KiCad 11 |
|---|---|---|---|
| `digikey-symbols` | Symbols, grouped by DigiKey's part families | Yes | Yes |
| `digikey-footprints.pretty` | Footprints | Yes | Yes |
| `pad-changes` | Pictures of the pads we changed | Yes | Yes |
| `part-heights.csv` | The height of each part, and where we got it | No | Yes |
| `src` | Second copies of the symbols. You do not need them | Yes | Removed |
| `.lib` and `.dcm` files | The symbols in the format of KiCad 5 and older | Yes | Removed |

Each symbol also has:

- the DigiKey part number
- the manufacturer and its part number
- the category, family and a short description
- links to the datasheet and DigiKey's product page
- the part status
- the newer or older part it is paired with, if there is one

DigiKey took this information from [digikey.com](https://www.digikey.com) when it made the library. We have since corrected some of it. It may be out of date.

### Name endings

| Ending | Meaning |
|---|---|
| `_Obsolete` | No longer made, or this exact part number has ended |
| `_NRND` | Not recommended for new designs |
| `_LTB` | Last time buy: the manufacturer has set a final order date |
| `_NonStock` | DigiKey did not keep it in stock when the library was made |

## Report a mistake

If a footprint or symbol looks wrong, [open an issue](https://github.com/Handmade-Electronics/digikey-kicad-library/issues/new). You need a free GitHub account. Please include:

- the part number
- the KiCad version and the library version you use
- what is wrong
- a link to the manufacturer's datasheet, and the page that shows it

## Credits

- **DigiKey** made the original library and supplied its part information.
- **Damien LaRocque** converted the library to KiCad 10.
- **Handmade Electronics** maintains this copy.
- **The KiCad library team** made just under half of the 3D models. They are stored in this library under the same [CC-BY-SA 4.0 license with an exception](https://www.kicad.org/libraries/license/). We shortened the legs on eleven of them, and changed the middle leg and metal tab on one.

## License

The library is licensed under [CC-BY-SA 4.0, with an exception](LICENSE.md). You can use it in any design, including commercial and closed ones, without sharing your design or giving credit. If you share the library itself, changed or not, you must keep the same license and the credits.
