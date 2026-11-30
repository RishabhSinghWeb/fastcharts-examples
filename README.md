# fastcharts-examples

Charts made by AI agents, to be read in [fastcharts](https://github.com/RishabhSinghWeb/fastcharts), an
infinite-canvas diagram editor and viewer. The five reference charts were written with the
[fastcharts-AI](https://github.com/RishabhSinghWeb/fastcharts-AI) kit and come with the HTML page each was built
from; 27 more charts are here as `.fchart` and `.svg`.

## Opening a chart

Every chart is a `.fchart` text file with an `.svg` export next to it. The SVG opens on GitHub or in a browser. In
fastcharts you zoom out to see the structure and zoom in to read the cards:

```bash
git clone https://github.com/RishabhSinghWeb/fastcharts
git clone https://github.com/RishabhSinghWeb/fastcharts-examples
cd fastcharts && make
./fastchart ../fastcharts-examples/history/harappa.fchart
```

The same binary exports a chart without opening a window:

```bash
./fastchart ../fastcharts-examples/history/harappa.fchart -export harappa.png -export-scale 0.3
```

Sizes below are in world units; at `-export-scale 1` one world unit is one pixel.

## What is here

| Folder | Charts |
|---|---|
| `fastcharts/` | `change-to-pixels`: how fastcharts turns a change into pixels, from its source code |
| `history/` | `harappa`, `vijayanagara-graph`, `travellers`: CBSE Class 12 History, NCERT themes 1, 7 and 5 |
| `rtool/` | `rtool-system`: a phone operating-system project, from its documentation |
| `history-posters/` | 15 posters for the same History course: one per chapter, an overview, all dates, an exam playbook |
| `biology/`, `cs/`, `devops/`, `medicine/` | 12 charts on single topics |
| `preview/` | the PNG images in this README |

A kit chart has `<chart>.html` (the page the agent wrote), `<chart>.fchart` (built from it) and `<chart>.svg`. The other
charts have `.fchart` and `.svg`.

## Reference charts

Each of these was written as one HTML page and compiled with the kit. Every card carries a short code (`P7`, `F2`),
the arrows are labelled with a verb, and each chart explains its own axes, colours and arrow kinds at the top and gives
paths of codes to follow: walks through the system, or exam answers written as paths.

### How fastcharts turns a change into pixels

[![Overview of change-to-pixels: eight columns for the stages of one frame, rows for the kinds of dirty state](preview/change-to-pixels.png)](fastcharts/change-to-pixels.svg)

[![Detail at 100%: the drag and select cards and the touchBox invariant, with labelled arrows into touchBox](preview/change-to-pixels-detail.png)](fastcharts/change-to-pixels.svg)

What happens between a change to the document (a box dragged, a letter typed, a file opened) and the pixels in the
window, and why a frame stays fast with 1M boxes and 1M arrows. Left to right are the 8 stages of one frame, from the
input handler through `touchBox`, the upload and the cull to the buffer swap; top to bottom are the kinds of dirty
state a change sets (object bytes, positions, text), with a last row for the frame loop and the auto quality level.
Every card cites the file, lines and function it describes, as they are in the first commit of fastcharts; yellow
cards are fast paths, red cards are the invariants that keep them correct, and four walks trace a drag of 100k boxes,
one keystroke, opening a 2M-object file and a pan.

41 nodes, 41 connections, 329 boxes, 8370 x 5281 world units.
[`change-to-pixels.fchart`](fastcharts/change-to-pixels.fchart) ·
[`.svg`](fastcharts/change-to-pixels.svg) · [`.html`](fastcharts/change-to-pixels.html)

### Bricks, Beads and Bones: follow the things

[![Overview of harappa: five columns for the journey of the things, four debates, a dig timeline and the exam section](preview/harappa.png)](history/harappa.svg)

[![Detail at 100%: one source box read by four voices in turn, Marshall in 1931, Wheeler in 1947, Dales in 1964 and the DNA study of 2019](preview/harappa-detail.png)](history/harappa.svg)

NCERT Class 12 History, theme 1, the Harappan civilisation. Nobody can read its script, so the chart follows the
things: left to right is their journey from the land and far-off sources, through the workshops and the planned city
of Mohenjodaro, past seals and weights, to the lands across the sea. Below that, four questions the evidence cannot
settle (were some people richer, who was in charge, what did they believe, why did it end) each set the
archaeologists' readings side by side, then the digging from 1875 to 2019 on a time axis drawn to scale, and the board
questions of 2023 to 2026 answered as paths through the card codes.

74 nodes, 37 connections, 667 boxes, 7900 x 7803 world units.
[`harappa.fchart`](history/harappa.fchart) · [`.svg`](history/harappa.svg) · [`.html`](history/harappa.html)

### Vijayanagara: how we know, and what it means

[![Overview of vijayanagara-graph: four columns from source to political story, five rows for the parts of the city, a list of the figures for picture questions and the exam section](preview/vijayanagara-graph.png)](history/vijayanagara-graph.svg)

[![Detail at 100%: five facts about the walls and roads, with orange arrows to the three inferences drawn from them](preview/vijayanagara-graph-detail.png)](history/vijayanagara-graph.svg)

Theme 7, "An Imperial Capital: Vijayanagara". The chapter is one chain of reasoning, so the columns are its steps:
who tells us (a traveller, an inscription, a ruin), what is there, what historians infer from it, and the political
story of the empire from its founding in 1336 to the nayaka kingdoms after it. The rows are the parts of the city:
water, walls and roads, town and markets, the royal centre and the sacred centre. Above them are the dates to scale and
how the ruins became a source; below, a list of the 23 textbook figures that the board papers' name-the-picture
question draws on (number, page and caption), the board questions, and the NCERT exercises answered as paths.

75 nodes, 70 connections, 641 boxes, 5830 x 9891 world units.
[`vijayanagara-graph.fchart`](history/vijayanagara-graph.fchart) · [`.svg`](history/vijayanagara-graph.svg) ·
[`.html`](history/vijayanagara-graph.html)

### Through the eyes of travellers

[![Overview of travellers: three columns for Al-Biruni, Ibn Battuta and Bernier under a time strip, six rows of questions](preview/travellers.png)](history/travellers.svg)

[![Detail at 100%: a black COMPARE card between Al-Biruni's and Ibn Battuta's reasons for writing](preview/travellers-detail.png)](history/travellers.svg)

Theme 5: Al-Biruni, Ibn Battuta and François Bernier, three outsiders writing about India between the tenth and
the seventeenth century. Each traveller has a column under a time strip drawn to scale, and the rows ask the same six
questions of all three: who he was, why he wrote, how he made sense of what he saw, caste, slaves and women, land and
peasants, towns, trade and crafts. Reading down a column follows one traveller; reading across a row compares them,
and black COMPARE cards set two statements of the chapter side by side. Each column ends with that traveller's exam
questions answered as paths.

118 nodes, 92 connections, 754 boxes, 7480 x 16322 world units.
[`travellers.fchart`](history/travellers.fchart) · [`.svg`](history/travellers.svg) ·
[`.html`](history/travellers.html)

### rTool: the whole system on one phone

[![Overview of rtool-system: six columns in start order, four rows by purpose, the core as a framed column](preview/rtool-system.png)](rtool/rtool-system.svg)

[![Detail at 100%: the hub channel, the request queue and the switch engine, with orange "asks" arrows](preview/rtool-system-detail.png)](rtool/rtool-system.svg)

A system chart of rTool, a phone operating-system project, made from 62 pages of its documentation: its own Linux
kernel build on a Pixel 8 Pro, three programs (core, home, hubd), services in a Debian 13 chroot, a Debian 14 desktop
and Android apps through Waydroid. Left to right is start order, so a box is started by something to its left, from
what the bootloader loads to what the phone is plugged into; top to bottom is what a part is for (screen and apps;
control; network, web, sound and files; power and heat). The core serves every row and is drawn as one framed column
across them. Arrow colour is the kind of relation (starts, asks, reads, gives, network, guard), every card carries the
documentation's own state word (works, partly, broken, missing, parked) and the page it comes from, and six walks
follow a boot, a tap on a tile, a switch, a web request, a sound and a terminal command.

56 nodes, 42 connections, 1001 boxes, 8460 x 6511 world units.
[`rtool-system.fchart`](rtool/rtool-system.fchart) · [`.svg`](rtool/rtool-system.svg) ·
[`.html`](rtool/rtool-system.html)

## More charts

| | Chart | What it shows |
|---|---|---|
| <a href="biology/citric-acid-cycle.svg"><img src="preview/citric-acid-cycle.png" width="160" alt="citric-acid-cycle"></a> | [`biology/citric-acid-cycle`](biology/citric-acid-cycle.fchart) | The citric acid cycle as a loop of its eight intermediates, each step labelled with what it adds or releases, coloured by carbon count |
| <a href="biology/food-web.svg"><img src="preview/food-web.png" width="160" alt="food-web"></a> | [`biology/food-web`](biology/food-web.fchart) | A pond and meadow food web: who eats whom, and how dead matter returns nutrients through fungi and soil bacteria |
| <a href="biology/immune-system.svg"><img src="preview/immune-system.png" width="160" alt="immune-system"></a> | [`biology/immune-system`](biology/immune-system.fchart) | Innate and adaptive immune cells and molecules, each arrow a verb: makes, recruits, becomes, binds, releases |
| <a href="cs/b-trees.svg"><img src="preview/b-trees.png" width="160" alt="b-trees"></a> | [`cs/b-trees`](cs/b-trees.fchart) | B-trees: the problem they solve, the core ideas, search, insert and delete, costs, where they are used, pitfalls |
| <a href="cs/datastore-choice.svg"><img src="preview/datastore-choice.png" width="160" alt="datastore-choice"></a> | [`cs/datastore-choice`](cs/datastore-choice.fchart) | Relational, document, key-value and wide-column databases asked the same five questions |
| <a href="cs/git-internals.svg"><img src="preview/git-internals.png" width="160" alt="git-internals"></a> | [`cs/git-internals`](cs/git-internals.fchart) | Git internals: objects, refs, the three trees, what the common commands do to them, storage and transfer |
| <a href="cs/open-a-url.svg"><img src="preview/open-a-url.png" width="160" alt="open-a-url"></a> | [`cs/open-a-url`](cs/open-a-url.fchart) | From a URL to pixels in six stages: parsing, DNS, TCP, TLS, the HTTP exchange and rendering |
| <a href="cs/order-lifecycle.svg"><img src="preview/order-lifecycle.png" width="160" alt="order-lifecycle"></a> | [`cs/order-lifecycle`](cs/order-lifecycle.fchart) | An online order from cart to delivery, with the declined-payment, out-of-stock, cancel and refund paths |
| <a href="cs/rust-go-python-log-cli.svg"><img src="preview/rust-go-python-log-cli.png" width="160" alt="rust-go-python-log-cli"></a> | [`cs/rust-go-python-log-cli`](cs/rust-go-python-log-cli.fchart) | Rust, Go or Python for a log-processing CLI: the same seven criteria for each language, and a recommendation |
| <a href="cs/tcp-congestion-control.svg"><img src="preview/tcp-congestion-control.png" width="160" alt="tcp-congestion-control"></a> | [`cs/tcp-congestion-control`](cs/tcp-congestion-control.fchart) | TCP congestion control: the window and ACK clock, growing the window, loss and recovery, fairness, Reno, CUBIC, BBR and DCTCP, pitfalls, and how to watch it on a Linux machine |
| <a href="devops/k8s-deployment-rollout.svg"><img src="preview/k8s-deployment-rollout.png" width="160" alt="k8s-deployment-rollout"></a> | [`devops/k8s-deployment-rollout`](devops/k8s-deployment-rollout.fchart) | A Kubernetes Deployment rollout: the new ReplicaSet, what each probe result does, a stalled rollout and its deadline, undo or fix forward |
| <a href="medicine/diabetes-across-mbbs-subjects.svg"><img src="preview/diabetes-across-mbbs-subjects.png" width="160" alt="diabetes-across-mbbs-subjects"></a> | [`medicine/diabetes-across-mbbs-subjects`](medicine/diabetes-across-mbbs-subjects.fchart) | Diabetes mellitus across the MBBS subjects: glucose control, how it starts, drugs, acute emergencies, long-term complications, pregnancy, infections, screening |

The History posters cover CBSE Class 12 History (2026-27), NCERT *Themes in Indian History*, one chapter each. A
chapter poster has the key dates on a line, the chapter's story in 8 blocks, its source boxes, other boxes and picture
questions, model 3-mark and 8-mark answers, quick MCQs, terms and common traps.

| | Poster | |
|---|---|---|
| <a href="history-posters/00-overview.svg"><img src="preview/00-overview.png" width="160" alt="00-overview"></a> | [`00-overview`](history-posters/00-overview.fchart) | The whole course on one page: 12 chapters in three parts, and where the 80 marks are |
| <a href="history-posters/01-harappan-civilisation.svg"><img src="preview/01-harappan-civilisation.png" width="160" alt="01"></a> | [`01-harappan-civilisation`](history-posters/01-harappan-civilisation.fchart) | Bricks, Beads and Bones: the Harappan civilisation |
| <a href="history-posters/02-early-states-economies.svg"><img src="preview/02-early-states-economies.png" width="160" alt="02"></a> | [`02-early-states-economies`](history-posters/02-early-states-economies.fchart) | Kings, Farmers and Towns: early states and economies |
| <a href="history-posters/03-kinship-caste-class.svg"><img src="preview/03-kinship-caste-class.png" width="160" alt="03"></a> | [`03-kinship-caste-class`](history-posters/03-kinship-caste-class.fchart) | Kinship, Caste and Class: early societies |
| <a href="history-posters/04-thinkers-beliefs-buildings.svg"><img src="preview/04-thinkers-beliefs-buildings.png" width="160" alt="04"></a> | [`04-thinkers-beliefs-buildings`](history-posters/04-thinkers-beliefs-buildings.fchart) | Thinkers, Beliefs and Buildings: cultural developments |
| <a href="history-posters/05-travellers-perceptions.svg"><img src="preview/05-travellers-perceptions.png" width="160" alt="05"></a> | [`05-travellers-perceptions`](history-posters/05-travellers-perceptions.fchart) | Through the Eyes of Travellers: perceptions of society |
| <a href="history-posters/06-bhakti-sufi-traditions.svg"><img src="preview/06-bhakti-sufi-traditions.png" width="160" alt="06"></a> | [`06-bhakti-sufi-traditions`](history-posters/06-bhakti-sufi-traditions.fchart) | Bhakti-Sufi Traditions: religious beliefs and devotional texts |
| <a href="history-posters/07-vijayanagara.svg"><img src="preview/07-vijayanagara.png" width="160" alt="07"></a> | [`07-vijayanagara`](history-posters/07-vijayanagara.fchart) | An Imperial Capital: Vijayanagara |
| <a href="history-posters/08-peasants-zamindars-state.svg"><img src="preview/08-peasants-zamindars-state.png" width="160" alt="08"></a> | [`08-peasants-zamindars-state`](history-posters/08-peasants-zamindars-state.fchart) | Peasants, Zamindars and the State: agrarian society and the Mughal empire |
| <a href="history-posters/09-colonialism-countryside.svg"><img src="preview/09-colonialism-countryside.png" width="160" alt="09"></a> | [`09-colonialism-countryside`](history-posters/09-colonialism-countryside.fchart) | Colonialism and the Countryside: exploring official archives |
| <a href="history-posters/10-revolt-of-1857.svg"><img src="preview/10-revolt-of-1857.png" width="160" alt="10"></a> | [`10-revolt-of-1857`](history-posters/10-revolt-of-1857.fchart) | Rebels and the Raj: the revolt of 1857 and its representations |
| <a href="history-posters/11-gandhi-nationalist-movement.svg"><img src="preview/11-gandhi-nationalist-movement.png" width="160" alt="11"></a> | [`11-gandhi-nationalist-movement`](history-posters/11-gandhi-nationalist-movement.fchart) | Mahatma Gandhi and the Nationalist Movement: civil disobedience and beyond |
| <a href="history-posters/12-framing-the-constitution.svg"><img src="preview/12-framing-the-constitution.png" width="160" alt="12"></a> | [`12-framing-the-constitution`](history-posters/12-framing-the-constitution.fchart) | Framing the Constitution: the beginning of a new era |
| <a href="history-posters/13-all-dates.svg"><img src="preview/13-all-dates.png" width="160" alt="13"></a> | [`13-all-dates`](history-posters/13-all-dates.fchart) | Every date of the 12 chapters in time order, c. 2600 BCE to 1990, marked by part |
| <a href="history-posters/14-exam-playbook.svg"><img src="preview/14-exam-playbook.png" width="160" alt="14"></a> | [`14-exam-playbook`](history-posters/14-exam-playbook.fchart) | How each question type is won, the command words, and the source boxes, pictures and traps of every chapter |

## Rebuilding a kit chart

This repository has the same shape as the `maps/` folder of fastcharts-AI: one folder per subject, and each `.html`
page links the kit as `../../kit/`. Cloned under that name, the pages build again:

```bash
git clone https://github.com/RishabhSinghWeb/fastcharts
git clone https://github.com/RishabhSinghWeb/fastcharts-AI
(cd fastcharts && make)
cd fastcharts-AI
(cd kit && npm install)
git clone https://github.com/RishabhSinghWeb/fastcharts-examples maps
python3 kit/fc.py build maps/history/harappa.html
```

`fc.py build` lays the page out in headless Chrome, routes the arrows, writes `maps/history/harappa.fchart`, prints the
lint report and renders previews into `maps/history/.preview/harappa/` (`--no-shots` skips the previews). The
requirements are listed in the fastcharts-AI README. Built this way with Chrome 157, the five `.fchart` files in
this repository come out byte for byte the same.

## Credits

The History charts and posters summarise the NCERT textbook *Themes in Indian History* (Class 12, reprint 2026-27) for
study, and refer to its figures by their numbers. The board questions and their years on `harappa` and
`vijayanagara-graph` are from the CBSE question papers of 2023 to 2026 and the 2026-27 sample paper.
