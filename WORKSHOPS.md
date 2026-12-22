# The workshops

These workshops were held together with ARCS and have organizers of their own, so each has an atlas of its own.
Their papers and talks are not counted as ARCS works. The years are those found so far.
One of them, the GI workshop of 1975, met alone; dblp keeps it in the series of ARCS, but it is not one of the numbered meetings.

| Workshop | Full name | With ARCS | Where it is |
|---|---|---|---|
| [ARCS'99 Parallel Systems Workshop](https://atlas-science.github.io/ARCS_atlas/par99/) | Workshop on Parallel and Cluster Systems at ARCS'99 | 1999 | folder `par99/` here |
| [ARCS'99 Processor Workshop](https://atlas-science.github.io/ARCS_atlas/arch99/) | Workshop on Processor Architectures at ARCS'99 | 1999 | folder `arch99/` here |
| [ASPRIT](https://atlas-science.github.io/ARCS_atlas/asprit/) | Workshop on Architectures for Self-Organizing Private IT-Spheres | 2012 | folder `asprit/` here |
| [CompSpace](https://atlas-science.github.io/ARCS_atlas/compspace/) | Workshop on Computer Architectures in Space | 2017, 2018, 2020 | folder `compspace/` here |
| [CSECS](https://atlas-science.github.io/ARCS_atlas/csecs/) | International Workshop on Complex Sciences in the Engineering of Computing Systems | 2012 | folder `csecs/` here |
| [DRS](https://atlas-science.github.io/ARCS_atlas/drs/) | Workshop on Dynamically Reconfigurable Systems | 2004, 2005, 2006 | folder `drs/` here |
| [FORMUS3IC](https://atlas-science.github.io/ARCS_atlas/formus3ic/) | FORMUS³IC Workshop | 2016, 2017, 2018, 2019, 2020 | folder `formus3ic/` here |
| [GI Workshop Computer Architecture](https://atlas-science.github.io/ARCS_atlas/gica/) | Computer Architecture: Workshop of the Gesellschaft für Informatik | none | folder `gica/` here |
| [Many-Cores Workshop](https://atlas-science.github.io/ARCS_atlas/manycores/) | Workshop on Many-Cores | 2009 | folder `manycores/` here |
| [MOMAC](https://atlas-science.github.io/ARCS_atlas/momac/) | Workshop on Multi-Objective Many-Core Design | 2014, 2015, 2016 | folder `momac/` here |
| [Organic Computing Workshop](https://atlas-science.github.io/ARCS_atlas/ocws/) | Workshop on Organic Computing | 2005, 2007 | folder `ocws/` here |
| [Regular Fabrics Workshop](https://atlas-science.github.io/ARCS_atlas/regfab/) | Workshop on Regular Circuits and Layouts | 2011 | folder `regfab/` here |
| [SOS in Physics and CS](https://atlas-science.github.io/ARCS_atlas/soscs/) | Workshop on Self-organizing Systems in Physics and Computer Science | 2004 | folder `soscs/` here |
| [VERFE](https://atlas-science.github.io/ARCS_atlas/verfe/) | Workshop on Dependability and Fault Tolerance | 1999, 2004, 2006, 2011, 2012, 2013, 2014, 2015, 2016, 2018, 2019, 2021, 2023, 2024 | folder `verfe/` here |
| [WUPS](https://atlas-science.github.io/ARCS_atlas/wups/) | Workshop on Ultra-Low Power Sensor Networks | 2010, 2011, 2013 | folder `wups/` here |
| [CoSDEO](https://atlas-science.github.io/CoSDEO_atlas/) | Workshop on Context-Systems Design, Evaluation and Optimisation | 2010, 2011 | [CoSDEO_atlas](https://github.com/ATLAS-science/CoSDEO_atlas): also with UbiComp 2013, PerCom 2016 |
| [CPHPCA](https://atlas-science.github.io/CPHPCA_atlas/) | Workshop on Complex Problems over High Performance Computing Architectures | 2015 | [CPHPCA_atlas](https://github.com/ATLAS-science/CPHPCA_atlas): also with CSE 2016 |
| [Energy-aware Systems](https://atlas-science.github.io/EnergyAware_atlas/) | Workshop on Energy-aware Systems and Methods | 2010 | [EnergyAware_atlas](https://github.com/ATLAS-science/EnergyAware_atlas): also met without ARCS |
| [LIFELIKE (SAOS)](https://atlas-science.github.io/LIFELIKE_atlas/) | Workshop on Lifelike Computing Systems | 2013, 2014, 2015, 2016, 2017, 2018, 2019 | [LIFELIKE_atlas](https://github.com/ATLAS-science/LIFELIKE_atlas): also with ALIFE 2020, ALIFE 2021, ALIFE 2022 |
| [PARMA-DITAM (PARMA)](https://atlas-science.github.io/PARMA_atlas/) | Workshop on Parallel Programming and Run-Time Management Techniques for Many-core Architectures | 2010, 2011, 2012 | [PARMA_atlas](https://github.com/ATLAS-science/PARMA_atlas): also with HiPEAC 2014, HiPEAC 2015, HiPEAC 2016, HiPEAC 2017, HiPEAC 2018, HiPEAC 2020, HiPEAC 2021, HiPEAC 2022, HiPEAC 2023, HiPEAC 2024, HiPEAC 2025, HiPEAC 2026 |
| [PARS](https://atlas-science.github.io/PARS_atlas/) | Workshop on Parallel Algorithms, Computer Structures and System Software | 2010 | [PARS_atlas](https://github.com/ATLAS-science/PARS_atlas): also met without ARCS |
| [PASA](https://atlas-science.github.io/PASA_atlas/) | Workshop on Parallel Systems and Algorithms | 2004, 2006, 2008, 2012, 2014, 2016, 2018 | [PASA_atlas](https://github.com/ATLAS-science/PASA_atlas): also met without ARCS |

The data of a workshop are two tables, `<workshop>/data/sources/editions.tsv` and `items.tsv`. To rebuild one:
`ATLAS_SUB=verfe python3 tools/import_items.py`, then `sh tools/build_workshops.sh`.
Tutorials are talks of ARCS itself.
