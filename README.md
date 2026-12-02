# City map data

Free downloads of the OpenStreetMap-derived map databases used to make our City Maps prints and digital art
files. They are offered to everyone, including anyone who buys, receives or sees one of those maps, under
section 4.6 of the Open Database License.

**Data © OpenStreetMap contributors**, available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
See [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).

You may copy, share and adapt these databases under the ODbL. Keep the notice and licence link with any copy.
Map artwork is not part of this repository and is not licensed here.

## Downloads

Release [`osm-data-2026-11-28`](https://github.com/Sealeaf-Studios/map-data/releases/tag/osm-data-2026-11-28). Look for the snapshot ID given with your map, or choose the place.

| Place | Edition | Snapshot ID | Download | Size |
|---|---|---|---|---:|
| London, England | City Maps Signature, London | `osm-london-20261128-a547f8aa` | [osm-london-20261128-a547f8aa.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-london-20261128-a547f8aa.zip) | 2.9 MB |
| Paris, France | City Maps Signature, Paris | `osm-paris-20261128-15813c0c` | [osm-paris-20261128-15813c0c.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-paris-20261128-15813c0c.zip) | 1.9 MB |
| New York, United States | City Maps Signature, New York | `osm-new-york-20261128-b59d2948` | [osm-new-york-20261128-b59d2948.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-new-york-20261128-b59d2948.zip) | 3.2 MB |
| Edinburgh, Scotland | City Maps Signature, Edinburgh | `osm-edinburgh-20261128-70bd0256` | [osm-edinburgh-20261128-70bd0256.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-edinburgh-20261128-70bd0256.zip) | 5.3 MB |
| Manchester, England | City Maps Signature, Manchester | `osm-manchester-20261128-d5fcbd8a` | [osm-manchester-20261128-d5fcbd8a.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-manchester-20261128-d5fcbd8a.zip) | 2.1 MB |
| Liverpool, England | City Maps Signature, Liverpool | `osm-liverpool-20261128-5078376b` | [osm-liverpool-20261128-5078376b.zip](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/osm-liverpool-20261128-5078376b.zip) | 1.5 MB |

- **Checksums:** [SHA256SUMS.txt](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/SHA256SUMS.txt), also in this repository.
- **Machine-readable catalogue:** [catalogue/index.json](catalogue/index.json). Each bundle's manifest is also in
  [snapshots/](snapshots/).

### Download all six

Download every file listed under **Assets** on the [release page](https://github.com/Sealeaf-Studios/map-data/releases/tag/osm-data-2026-11-28): six ZIP files and
SHA256SUMS.txt, 16.9 MB in total. With the [GitHub CLI](https://cli.github.com/):

```
gh release download osm-data-2026-11-28 -R Sealeaf-Studios/map-data --pattern "*.zip" --pattern SHA256SUMS.txt
```

The "Source code (zip)" and "Source code (tar.gz)" files that GitHub adds to every release contain only this
repository's text files (this README, the licence, the catalogue and the manifests). They do not contain the
databases.

## What is in a bundle

Each ZIP file extracts to a folder named after its snapshot ID:

```
<snapshot_id>/
  <snapshot_id>.json.gz   the database (gzip-compressed UTF-8 JSON)
  MANIFEST.json           source, data date, extent, content, documented keys, modifications and checksum
  README.txt              schema and how to read the database
  LICENSE.txt             ODbL notice and licence link
```

## Verify a download

Save [SHA256SUMS.txt](https://github.com/Sealeaf-Studios/map-data/releases/download/osm-data-2026-11-28/SHA256SUMS.txt) in the same folder as the ZIP file or files, and open a terminal
in that folder. SHA256SUMS.txt lists all six ZIP files and the database inside each one. The commands below
check only the listed files you actually have, so they work for one bundle, several or all six.

**Linux**

```
sha256sum -c --ignore-missing SHA256SUMS.txt
```

**macOS**

```
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
```

**Windows (PowerShell)**

```
Get-Content .\SHA256SUMS.txt | ForEach-Object {
  $expected, $file = $_ -split '  ', 2
  if (Test-Path -LiteralPath $file) {
    $actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash.ToLower()
    if ($actual -eq $expected) { "${file}: OK" } else { "${file}: FAILED" }
  }
}
```

Every line should end in `OK`. For a single London download you should see:

```
osm-london-20261128-a547f8aa.zip: OK
```

Then extract the ZIP file and run the same command again. It now also checks the database inside:

```
unzip osm-london-20261128-a547f8aa.zip
```

On Windows: `Expand-Archive .\osm-london-20261128-a547f8aa.zip -DestinationPath .`

```
osm-london-20261128-a547f8aa.zip: OK
osm-london-20261128-a547f8aa/osm-london-20261128-a547f8aa.json.gz: OK
```

**All six:** with all six ZIP files in the folder you should see six `OK` lines, and twelve once all six are
extracted. With every file present, Linux and macOS users can leave out `--ignore-missing`.

**If a check fails:** `FAILED`, or a warning that a checksum did not match, means the file is incomplete or has
been altered; download it again. No output at all (or "no file was verified") means the file names in the
folder do not match those in SHA256SUMS.txt.

**Without SHA256SUMS.txt:** each bundle's MANIFEST.json gives the database's SHA-256 under
`database_file.sha256`, and the snapshot ID ends with its first eight characters. Compare it with the output of
`sha256sum <file>` (Linux), `shasum -a 256 <file>` (macOS) or `Get-FileHash <file> -Algorithm SHA256` (Windows).

| Snapshot ID | Bundle SHA-256 | Database SHA-256 |
|---|---|---|
| `osm-london-20261128-a547f8aa` | `01d04f8418277de4eb47fd2f8ea8b20da8ca8ff0ee8f4a594640a63b0e233e7a` | `a547f8aa0f5eacbf8f64236c83df1f8711f02ad0bffca5f9613d3a4aa7a95b22` |
| `osm-paris-20261128-15813c0c` | `3c370492227ccbb09f0c9cee1ec62884988ba84426fa170dd5bba4fe860ecad3` | `15813c0c0378aea1d1f76fe4ac8b144f247b9291f8efe668c1d6d63b948bc424` |
| `osm-new-york-20261128-b59d2948` | `583adc573f0941316241257126f00adfccd987c7f4da6a0a6fed65e296fe6a93` | `b59d2948c7222f2bef83600cde1d2f6decf587dd718bfda1ad1fe7b04e43a1cb` |
| `osm-edinburgh-20261128-70bd0256` | `0c9a7d4323ada963e21662c55c4bb19927cf6a4fdc8b3f29cdcd170203495c6a` | `70bd025612deb758fa52408ca4292feb0846052e1484a0f994425e70ab0e6f83` |
| `osm-manchester-20261128-d5fcbd8a` | `893143946413bdbbb7dd305da0d8e0b510266a07bbb1cbb5e5d121dd6f43802e` | `d5fcbd8a2caa8abedfd3c99960a1398d7b6418d158530cc101bcc7c5d46e05f9` |
| `osm-liverpool-20261128-5078376b` | `b34de36ae26da1aacc20b63e29e88c302f34d4d6172a1de8cff451ab864c78a8` | `5078376b064a6314f089f8b4814ca6b7b7d257720b2249859ed019e7f676b331` |

**GitHub release attestation (optional).** This is an immutable release: its tag and files cannot be changed
after publication. A recent GitHub CLI can check a downloaded file against GitHub's signed record of the
release:

```
gh release verify osm-data-2026-11-28 -R Sealeaf-Studios/map-data
gh release verify-asset osm-data-2026-11-28 ./osm-london-20261128-a547f8aa.zip -R Sealeaf-Studios/map-data
```

## Licence

See [LICENSE.md](LICENSE.md). Each bundle also contains its own LICENSE.txt.
