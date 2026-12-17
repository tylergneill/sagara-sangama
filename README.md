# Sāgarasaṅgama

**सागरसङ्गमः** — "Meeting of Oceans"

Sāgarasaṅgama is a virtual meeting of oceans for large online Sanskrit e-text
collections. Each component project gets its own **Atlas** interface, and
Sāgarasaṅgama sums over them.

Served at https://sagarasangama.info.

**Paper (preprint):** Tyler Neill, "Sāgarasaṅgama: Fathoming the Sanskrit
E-Text Oceans", ISCLS 9 (2027) — [PDF](paper/tylerneill_iscls2027.pdf).

`CLAUDE.md` has the refresh shape, the rate terms, and the growth chart's known
traps. The rest of this file covers what the site is and how to run it.

## Atlases

| Atlas | Collection |
| --- | --- |
| [`sanskrit-wikisource-atlas`](https://github.com/tylergneill/sanskrit-wikisource-atlas) | [Sanskrit Wikisource](https://sa.wikisource.org) |
| [`e-bharatisampat-atlas`](https://github.com/tylergneill/e-bharatisampat-atlas) | [E-bhāratīsampat](https://ebharatisampat.in) |
| [`sanskrit-documents-atlas`](https://github.com/tylergneill/sanskrit-documents-atlas) | [Sanskrit Documents](https://sanskritdocuments.org) |

## How the numbers get here

Sāgarasaṅgama reads each Atlas's published `docs/data/` and nothing else —
`tree.json` for the totals and the search index, `changelog.json` for the
growth series — never an Atlas's pipeline scripts, working files, or caches. A
figure an Atlas has computed but not published is not ours to reach in for;
that fix belongs upstream. See [CONTRACT.md](CONTRACT.md).

```sh
make data        # re-read the Atlases: counts.json + growth.json + search.json
make serve       # serve docs/ on :8000
```

## Search

`docs/search.html` searches titles across all three collections at once. Three
collections organised three incompatible ways share no hierarchy to browse, but
they do share titles, so search is the whole interface and the one grouping
offered — **group by atlas** — is the one that is real.

Every row keeps what its own Atlas gives it: per-script downloads for Sanskrit
Documents, separate text and PDF editions for E-bhāratīsampat, chapter counts
and scan links for Wikisource. Typing in IAST finds Devanāgarī and
unmarked-ASCII titles alike. Query, grouping, scheme and collection filters all
live in the URL, so a result list can be linked to.

## Maintaining the Atlases

Each Atlas owns its own pipeline. This repo does not reimplement any of it —
but it does keep the map, because the three refresh differently and the costs
differ by orders of magnitude.

```sh
make steps       # the essential steps for each Atlas, in order, with costs
make status      # diff the published files against their sources
```

Every step has a delegating target here (`ws-`, `ebs-`, `sd-`), so you can run
them one at a time from one place. They are deliberately **not** chained into a
single "refresh everything" recipe — the expensive steps run for hours, and
which one to run next is a judgment call, not a dependency.

## Monthly update

Once a month, the Atlases that can be refreshed cheaply are refreshed, and then
`make data` here re-reads them. Not every Atlas has a cheap path, so the update
covers some and not others.

**Sanskrit Wikisource: the whole dump, every month.** Wikimedia publishes a
fresh XML dump on the 1st, so a monthly update is the same as a full one:
`make ws-dump`, `ws-backfill` to add the new month's snapshot, then
`ws-process`, `ws-changelog`, `ws-audit`.

**Sanskrit Documents: a lite run between full fetches.** Instead of
refetching all ~9,950 documents (~5.4h), it refetches only what the site's
index and change log (`/whatisnew`) say is new or changed, plus a random
sample of ~100 documents nobody logged, to check the log's miss rate. That
comes to ~110 index requests and a few hundred documents. In the Atlas:

    make fetch-metadata                       # networked: today's index
    make fetch-whatisnew ARGS="--main-only"   # networked: today's change log
    make parse-whatisnew                      # offline
    make plan-refresh                         # offline -> data/refresh_plan.jsonl

Then rivulet fetches the plan. Before a page is overwritten, its old copy is
moved aside, and an agent reviews old against new for anything to raise with
the site admin. After that comes the usual rebuild (`parse-site`
through `audit-update-about`). The plan step exists; the rivulet step that
fetches it (`--refetch`) does not yet. A full fetch is still due every 6–12
months. Details are in the Atlas's `notes/scratch/todo.md`.

**E-bhāratīsampat: no lite run, for now.** The site publishes no versioning
(no modified date, no ETag, no revision number). So a refresh can
see books added and removed, but not a book corrected in place. The only way
to update its text is a blind full refetch (~6.5h, after `make
ebs-clearance`), and that is run deliberately, not monthly. The cheap tier-1
membership check (~15 requests) can run any time, but it cannot find edits.

**GRETIL** is closed and has nothing to refresh.

### Carrying data between machines

Each Atlas's `data/` is gitignored and holds the caches that are expensive to
rebuild, so after an update the local folders are copied to the PARABOX USB
drive and from there to the other computer. The drive mirrors the layout
under `atlas_data/`:

    rsync -a --exclude .DS_Store \
        ../atlases/<atlas>/data/  /Volumes/PARABOX/atlas_data/<atlas>/data/

then the same command in reverse on the other machine. The copy only adds and
updates files (no `--delete`), so files deleted locally, such as last month's
Wikisource dump, stay on the drive until they are removed by hand. Dry-run
with `-n --itemize-changes` first to see what will move.

## Themes

Three, cycled by the toggle at the top right and remembered in `localStorage`:
**light** → **dark** → **wave** — the last a cerulean palette under a band of
foliate scrollwork that drifts slowly back and forth behind the page.

```sh
make scroll      # write docs/assets/scroll.svg
```

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en).
Applies to this repo's own code and the aggregate metadata it derives; the
texts themselves belong to the three source collections and their contributors.
