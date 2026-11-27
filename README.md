# AllExtensions module catalog

The catalog lists module repository addresses in `modules.txt`, one per line. In World of Warcraft: Forever, open **Browse modules** in AllExtensions to see catalog modules you have not installed. The window shows the date of the catalog copy.

The module's TOC supplies its name, description (`Notes`), author, version, icon, and the addon it extends. For a module you have not installed, the window's link goes to its CurseForge page if the module TOC has `X-Curse-Project-ID`. Otherwise it goes to the GitHub repository page.

## Add a module

1. Check your module against the [module checklist](https://github.com/AllExtensions/AllExtensions_Template#readme).
2. Add `https://github.com/<owner>/<repository>` on a new line at the end of `modules.txt`.
3. Open a pull request in this repository.

The catalog check runs on the pull request and reports results for new addresses only. The maintainer merges the pull request by hand.

## What the check reads

The check downloads each listed repository from GitHub as a zip. It reads only TOC files and file names in memory. It never unpacks the zip to disk or runs code from the repository.

Each repository needs at least one module or integration in a top-level addon folder with a matching TOC file. The TOC needs valid ids, a supported `X-AllExtensions-API`, and `LoadOnDemand: 1`. A module needs `IconTexture`. An integration needs `X-AllExtensions-Addon`.

The check also covers shared job names, CurseForge project numbers, and size limits. See the [full checklist](https://github.com/AllExtensions/AllExtensions_Template#readme) and the [module author guide](https://github.com/AllExtensions/AllExtensions/blob/HEAD/docs/MODULES.md).

## What a note means

A note about a taken module id means another listed repository offers the same id. The maintainer decides which entry to use at merge time. A repeated address or an integration whose module is missing from the list also gets a note. A note alone does not fail the check.

## When players see a module

The game cannot read the catalog online. Before release, `python3 tools/catalog.py write` writes a dated copy for the core. After your line is merged, players see the module with the next release of AllExtensions.

## Run the check before a pull request

The check needs Python 3 with no extra packages. Clone the core and the catalog into the same parent folder.

    git clone --branch develop https://github.com/AllExtensions/AllExtensions
    git clone https://github.com/AllExtensions/AllExtensions_Catalog

Add your line to `AllExtensions_Catalog/modules.txt`. From the parent folder, run this command.

    python3 AllExtensions/tools/catalog.py check AllExtensions_Catalog/modules.txt

Add `--base <old modules.txt>` to report only addresses missing from the old list. Add `--local` to read a repository from a folder of the same name next to the core clone when one exists.

- `0` means the check passed.
- `1` means a line failed. Read the report for the reason.
- `2` means a network problem kept the check from reading a repository. Run it again.

## Remove a module

Open a pull request that removes the repository's line from `modules.txt`.
