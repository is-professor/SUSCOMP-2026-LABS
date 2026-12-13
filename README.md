# Sustainable Computing 2026 – Labs

Lab materials for the **Sustainable Computing** (SUSCOMP) course at the Faculty of Computer and
Information Science (FRI), University of Ljubljana.

The labs follow the environmental footprint of computing from the devices on your desk to the
cloud behind them. You start by estimating the energy and embodied emissions of your own devices,
then measure the energy of software on your laptop and in the cloud, and finish by asking how
digital services should be designed to stay within planetary limits. Alongside the labs, you work
on a mini project.

Slides, readings and announcements are on [Učilnica](https://ucilnica.fri.uni-lj.si/course/view.php?id=5841).

## Labs by week

| Week | Folder | Topic | What you do | Deliverable |
|---|---|---|---|---|
| 1 | [week1-mini-project-proposal](week1-mini-project-proposal/README.md) | Mini project proposal | Plan your semester mini project; templates for the proposal and the three project update sessions | Project proposal |
| 2 | [week2-personal-co2-footprint](week2-personal-co2-footprint/README.md) | Personal CO2 footprint | List 3–5 of your own devices, look up their power, and calculate their yearly energy use and emissions | `username-week2-labnotes.md` |
| 3 | [week3-embodied-emissions](week3-embodied-emissions/README.md) | Embodied emissions | Find the manufacturing footprint of the same devices and compare it with their use-phase emissions over 1–10 years | `username-week3-labnotes.md` |
| 5 | [week5-measuring-software](week5-measuring-software/README.md) | Measuring software energy | Measure the energy of a workload on your laptop (macOS, Windows or Linux) and compare implementations and CPU vs. GPU | `username-week5-labnotes.md` + `runs.csv` |
| 9 | [week9-cloud-emissions](week9-cloud-emissions/README.md) | Cloud emissions | Run `Lab_09.ipynb` on Google Colab: GPU start-up, CPU vs. GPU, the VM's region and its carbon intensity, data transfer, training a model | `username-week9-labnotes.md` |
| 10 | [week10-sdid](week10-sdid/README.md) | Sustainable Digital Interaction Design | Critically evaluate a fictional service, LifeCache, with the design rubric of Preist et al., estimate its footprint at world scale, and redesign it | `username-week10-labnotes.md` |
| 11 | [week11-project-finalization](week11-project-finalization/) | Project finalisation | Templates for the final project report and presentation | Project report and presentation |
| 12 | [week12-exam-preparation](week12-exam-preparation/) | Exam preparation | Revision material | – |

Weeks that are not listed have no materials in this repository; see Učilnica.

## How the labs connect

- **Weeks 2 → 3:** the devices you list in week 2 are the ones you look up in week 3, so you can
  compare **use-phase** and **embodied** emissions for the same device.
- **Weeks 5 → 9:** the same idea, energy = power × time per unit of work, measured first on your
  own machine and then on a cloud VM, where only part of the hardware can be measured.
- **Week 10** brings it together: the storage, network and grid-intensity numbers from earlier
  weeks are used to judge the design of a whole service.

## Repository structure

```
SUSCOMP-2026-LABS/
├── README.md                        this overview
├── github-repo-setup/               how to set up your GitHub repository
├── week1-mini-project-proposal/     project proposal and update templates (PDF)
├── week2-personal-co2-footprint/    README
├── week3-embodied-emissions/        README
├── week5-measuring-software/        README, workload.py, measure.py, analyse.py, requirements.txt
├── week9-cloud-emissions/           README, Lab_09.ipynb
├── week10-sdid/                     README
├── week11-project-finalization/     report template (PDF), presentation template (PPTX)
└── week12-exam-preparation/         exam preparation slides (PDF)
```

## Software you will need

- **Git** and a Markdown editor (VS Code works well for both).
- **Week 5:** Python 3 with the packages in `week5-measuring-software/requirements.txt`, plus a
  power meter for your platform (see that lab's README).
- **Week 9:** a Google account for [Google Colab](https://colab.research.google.com/).
