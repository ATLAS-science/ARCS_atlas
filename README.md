# ARCS Authors Atlas

**Open the atlas: https://atlas-science.github.io/ARCS_atlas/**

A map of the people of **ARCS, the International Conference on Architecture of Computing Systems**: a European meeting
of the people who design computers. *Architecture* here is the plan of a computer: which parts it has (processors,
memories, networks between them) and how they work together. ARCS is also a home of *organic computing*: computers
that organize and repair themselves, as living beings do.

- Every circle is a person who took part in ARCS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ARCS papers and co-authors.
Type a name or a word of a title in the search box.

## One series, two names

The meeting began in Erlangen in 1970 and was held in German for thirty years, mostly under the name
**Architektur von Rechensystemen**, which means "architecture of computing systems". Since 2002 it is held in English.
The organizers stayed the same: two German societies, the Gesellschaft für Informatik (GI) and the
Informationstechnische Gesellschaft (ITG). The numbers go on without a break too: ARCS 2012 was the 25th, ARCS 2026
the 39th. So it is one conference, and the atlas shows both names.

The meeting of 1993 was called Euro-ARCH '93. It stands here as the 13th, because it is the only meeting found between
the 12th (1992) and the 14th (1997), and its book has the title "Architektur von Rechensystemen".

## What is inside

The meetings of 1970, 1974, 1980 and 1984-2026. The exact numbers of the current build are in
[`data/stats.json`](data/stats.json).

- **Papers** of the proceedings, and **posters** of the PhD Forum.
- **Programmes**: session names, and where they are known the chairs, keynotes, invited talks and tutorials, for 2012,
  2015-2019 and 2021-2026.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/arcs/), the computer science bibliography (dump of 2026-12-21, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/): the years with digital identifiers (DOIs) were compared with it on 2026-12-22.
  dblp lacked two papers of 1980 and the whole book of 1993 (53 papers); they are in `data/sources/extra-arcs.tsv`.
- [The programme of ARCS 2026](https://easychair.org/smart-program/ARCS2026/): its papers are not in dblp yet.
- The sites of the conference and the contents pages of its books: the programmes.

## What is missing

- The papers of 1972, 1976, 1978 and 1982: no list of them is found yet.
- The programmes (sessions, chairs, talks) of 1970-2011, 2013, 2014 and 2020; the chairs of 2015-2019.
- The years with no DOIs (1986, 1990, 1992, 1997, 1999) could not be compared with Crossref.
- Some authors of 1993 and 2026 fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/ARCS_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page |
| `data/programs/arcs<year>.txt` | the papers and the programme of one meeting, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of the meetings: number, dates, place |
| `data/sources/extra-arcs.tsv` | the papers that dblp lacks: 1980, 1993 and 2026 |
| `data/sources/kinds.tsv` | which records are keynotes, invited talks, posters, or papers of a workshop |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_dblp.py` | writes the programme files |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_items.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
