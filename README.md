# 3D-DSS demo data — the Innertkirchen–Mettlen example

The example project for the [3D Decision Support System](https://github.com/jschito/3D-DSS):
a 901 km² study area in the Bernese Oberland, the open datasets that make up its
decision model, and the coarse elevation model it is rasterized onto.

**This repository holds data, not code.** It exists so the 3D-DSS core does not have to.

## Why the demo lives outside the core

Three reasons, in the order they matter:

1. **Geography.** A Swiss example bundled *into* the core makes the core look
   Switzerland-specific. Nothing in the software is. The method is a multi-criteria cost
   surface and a least-cost path; the fact that the worked example uses Swiss federal
   inventories is a property of the example, not of the system.
2. **Lifecycle.** The demo can be re-cut, corrected and re-versioned without touching a line
   of the software, and the software can be released without re-releasing the data.
3. **Size.** Today the payload is 24 MB (v1.2.0). It is intended to grow — a full-resolution
   swissALTI3D tile and TLM extracts are the obvious next additions — and none of that
   belongs in the history of a source repository.

## What is in here

```
payload/
  data_0_tables/       FC.csv, ATTR.csv, MG.csv, PROVENANCE.csv, DEFAULT_PRESETS.json — the
                       control tables and default presets the seeder reads
  data_1_study_area/   study area, start/end points, substations, localities, and a
                       20 m swissALTI3D crop covering the area
  data_2_data/         the source datasets the decision model is built from (16 since v1.2.0)
```

That layout is not arbitrary: it is exactly what `seed_example_project.py` expects to find,
and it is exactly what a user would produce themselves through the import wizard. **The moment
the example needs a special code path, it stops being a teaching model and becomes a second
implementation.** Keep the shape.

Provenance and licensing for every dataset: [ATTRIBUTIONS.md](ATTRIBUTIONS.md). These are
third-party open government datasets under their own terms — the terms are *not* the 3D-DSS
licence, and they travel with the data, which is a large part of why this repository exists.

## Licensing — the code and the data are not under the same terms

| What | Terms |
|---|---|
| `build-payload.sh`, the documentation, and the decision model in `payload/data_0_tables/` | [BSD-3-Clause](LICENSE), matching the 3D-DSS itself |
| Everything else under `payload/` | the publishers' own terms — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md) |

The distinction is not pedantry: **the geodata is not ours to licence.** It is Swiss open
government data redistributed here, and the rights belong to swisstopo, BAFU/FOEN, BAK/FOC,
BABS/FOCP, ASTRA/FEDRO, the Federal Statistical Office and — for the building zones added in
v1.1.0 — ARE and the cantonal spatial-planning offices. All of it permits commercial use and none of it is copyleft, but several datasets
require the source to be cited — an obligation the publishing office imposes and that nobody in
this repository can waive on your behalf.

## The 3D DSS logos: how to use them

The 3D DSS has two logos. Use the one that fits what you are referring to.

| | The 3D DSS **application** | The 3D DSS **research project** |
| --- | --- | --- |
| Logo | Three map layers | A sun with three arrows |
| Stands for | The software: the program, its packages, its code repositories, its manual, its website [3d-dss.com](https://3d-dss.com), an installation, a screenshot of it | The research project at ETH Zurich from which the software comes: the method, the studies, the publications, the talks, the website [3ddss.ethz.ch](https://3ddss.ethz.ch) |
| Files | In the 3D DSS code repository, folder `frontend/public/pics/branding/` | In the 3D DSS code repository, folder `frontend/public/pics/branding/project/` |

**Rules**

1. **Use the logos unchanged.** You may scale them and convert them to another file format. Do not
   recolour, redraw, crop or stretch them, and do not combine them with another logo.
2. **Give credit:** "3D DSS logo © Joram Schito, CC BY-ND 4.0". The logos are licensed under
   [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/), not under the licence of the code.
3. **Where both appear together**, the application carries its own logo and names the project with
   the project's logo, for example: "The 3D DSS application is based on the 3D DSS research project at
   ETH Zurich."
4. **A package of the 3D DSS carries no copy of the logos** and does not use them as its own icon.
   The application shows its logo; a package names the 3D DSS in words.
5. **No endorsement.** Do not use the name or the logos in a way that suggests the project endorses
   or is responsible for your product, service or installation. A changed version of the software
   uses its own name and logo, through the branding directory of the installation.
6. **The logos of ETH Zurich and its institutes** (IKG, PLUS) are not covered by this licence. Only
   ETH Zurich uses them.

The full licence and brand notice is `NOTICE.md` in the logo folder of the code repository.

This repository holds the data of the example project and carries no copy of the logos.

## Using it

### From the 3D-DSS installer

```bash
./docker-3ddss.sh setup --with-example
```

which downloads the release tarball, verifies its checksum, unpacks it into `data/example/`
and seeds the database from it.

### By hand

Unpack the payload anywhere and point the seeder at it:

```bash
docker compose exec -T -e EXAMPLE_DATA_DIR=/data/example backend \
  sh -c 'cd /app/src && python seed_example_project.py'
```

`EXAMPLE_DATA_DIR` is the seam — it defaults to `/data/example` inside the backend container.
Anything satisfying the layout above works, including a study area of your own.

## Releasing a new version

```bash
./build-payload.sh 1.0.0
```

writes `dist/3d-dss-demo-1.0.0.tar.gz` and `dist/3d-dss-demo-1.0.0.tar.gz.sha256`, and
refreshes `manifest.json`. Attach both to a GitHub release; the installer verifies the
checksum before unpacking, so a corrupted or substituted download fails loudly instead of
seeding a half-broken project.

Version the data on its own terms. A corrected geometry is a new demo version and not a new
software version, which is the entire point of the split.
