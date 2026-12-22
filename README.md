# MICRO Authors Atlas

**Open the atlas: https://atlas-science.github.io/MICRO_atlas/**

A map of the people of **MICRO, the IEEE/ACM International Symposium on Microarchitecture**: one of the main yearly
meetings on how a processor works inside. The processor guesses which instruction comes next, keeps data
close at hand in small fast memories, and does many things at once: these tricks together are its *microarchitecture*.

- Every circle is a person who took part in MICRO.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's MICRO papers and co-authors.
Type a name or a word of a title in the search box.

## One series, two names

MICRO began in 1968 as the **Annual Workshop on Microprogramming**: a microprogram is a tiny inner program that steers
the parts of a processor. The meeting is held every year, and the numbers go on without a break: MICRO-1 in 1968,
MICRO-59 in 2026. From 1987 to 1990 the name was "Annual Workshop and Symposium on Microprogramming and
Microarchitecture", and since 1991 it is the symposium on microarchitecture. So the atlas shows both names.

## What is inside

Every MICRO from 1972 to 2026 but 1983. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers** of the proceedings.
- **Industry papers**: the Industry Session of 2026, the first year with an industry track.
- **Posters** of the ACM Student Research Competition (2018-2022).
- **Programmes** of 1996, 1997, 2000-2004 and 2006-2026: sessions and their chairs, keynotes, invited talks, tutorials
  and panels.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/micro/), the computer science bibliography (dump of 2026-12-21, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/): the years with digital identifiers (DOIs) were compared with it on 2026-12-22;
  no paper was missing in dblp.
- [microarch.org](https://www.microarch.org/), the site of the symposium: the programmes, and the papers of 2026,
  which dblp did not have yet (`data/sources/extra-micro.tsv`).

## What is missing

- The papers of 1968-1971 and 1983 (MICRO-1 to MICRO-4 and MICRO-16): dblp has no list of them.
- The programmes (sessions, chairs, talks) of 1972-1995, 1998, 1999 and 2005.
- The people who gave some of the tutorials: 2009, 2011-2015, 2017 and 2021-2026.
- A few names of chairs and speakers fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/MICRO_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page |
| `data/programs/micro<year>.txt` | the papers and the programme of one meeting, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of the meetings: number, dates, place |
| `data/sources/extra-micro.tsv` | the papers of 2026 |
| `data/sources/kinds.tsv` | which records are industry papers, keynotes or panels |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_dblp.py` | writes the programme files |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_items.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
