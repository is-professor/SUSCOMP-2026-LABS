# Sustainable Digital Interaction Design (SDID)

In this lab we will dig deeper into **Sustainable Digital Interaction Design (SDID)**. Please read these two articles before the lab (both are on [Učilnica](https://ucilnica.fri.uni-lj.si/mod/resource/view.php?id=60987)):

- **Main reading:** C. Preist, D. Schien, E. Blevis, *Understanding and Mitigating the Effects of Device and Cloud Service Design Decisions on the Environmental Footprint of Digital Infrastructure*, CHI 2016. [doi:10.1145/2858036.2858378](https://doi.org/10.1145/2858036.2858378)
- **Background:** L. M. Hilty, B. Aebischer, *ICT for Sustainability: An Emerging Research Field*, in *ICT Innovations for Sustainability*, Springer 2015. Section 4.1, the three-levels model of ICT effects, is used in the Reflections.

Preist et al. build on Blevis' *Sustainable Interaction Design* (SID) and extend it from devices to the infrastructure behind them: networks, data centres and storage. They describe the design habits that drive the growth of this infrastructure, the **cornucopian paradigm** (principles C1–C10), and propose a set of questions for designers, the **Rubric of Infrastructural Effects**: questions E1–E5, extended with R1–R7. In this lab we apply these questions to a **fictional service** under development.

---

## Fictional Service Under Study: **LifeCache**
*“Never lose a moment. Your life, safely remembered”*

### Service Concept

**LifeCache** is a fictional, AI-assisted personal life archive. It automatically captures, indexes, and stores a person’s daily digital data over their lifetime.

This may include:
- Photos and videos (from phone, wearables, smart glasses)
- Voice snippets (meetings, conversations, ambient notes)
- Location and activity history
- Messages, emails, and documents

The service allows users to search their personal history (e.g. *“When did I last meet Alex?”*), receive automated summaries of their life, and curate a legacy archive that can be passed on after death.

LifeCache is marketed as a way to reduce cognitive burden, preserve identity, and support memory across a lifetime.

---

## Your Task

You are a **fictional designer** asked to critically evaluate LifeCache using the SDID perspective from the lectures and the readings.

There are no right or wrong answers. Your goal is to reason carefully, justify your claims, and reflect on trade-offs. Every answer should point to a **specific feature of LifeCache** (e.g. smart-glasses video, the AI summaries, the legacy archive), not just to "the service" in general. Two to four sentences per question are usually enough.

---

## Warm-up – The Cornucopian Paradigm

Preist et al. list ten implicit design principles, C1–C10 (Personal, Variety, Instant, Shareable, High quality, Pervasive, Continuous access, Eternal, Ephemeral, Rich/cross-modal). Which of them does LifeCache rely on? For each one you pick, name the LifeCache feature that relies on it, in one line.

---

## Part A – Core SDID Analysis

For each of the questions below (referring to LifeCache), briefly explain why you think the answer is **yes**, **no**, or **“it depends”**.

- **(E1)** Does the design encourage infrastructural expansion or obsolescence?
- **(E2)** Does the design encourage increased infrastructural use?
- **(E3)** Does the design mitigate or reduce infrastructural use in some way?
- **(E4)** Does the design encourage digital waste, or avoidance of it?
- **(E5)** Does the design promote the sharing of infrastructure?

---

## Part B – Computing Within Limits, Collapse Informatics, and Responsible Design

Answer the following questions about LifeCache concisely but thoughtfully:

- **(R1)** If this service were to be used by all the world’s population, what would the overall environmental impact of the infrastructure be? Can we imagine a future scenario where this would lie within limits imposed by planetary boundaries?

  Support your answer with a **back-of-the-envelope estimate** of the storage alone. State every assumption.
  1. Estimate how much data LifeCache captures per person per day (GB/day). Some typical sizes: a phone photo is a few MB, one hour of 1080p video is a few GB, one hour of compressed audio is tens of MB. Decide how many hours of video and audio a day a user records.
  2. LifeCache keeps everything, so the archive grows every year. Work out the size of one person's archive after **1 year** and after **10 years** (GB).
  3. Convert to emissions with the storage factor you met in week 2: between **0.04 and 2 kg CO2e per GB-year**. Use both ends of the range.
  4. Scale to the world population (about 8 billion) and give the result in Mt CO2e per year, for year 1 and year 10.
  5. Compare with: (a) your own footprint from week 2, per person; and (b) the figure Preist et al. quote for the whole digital infrastructure in 2007, about **253 Mt CO2e per year**.

  The answer only needs to be right to an order of magnitude. Present the steps in a small table.

- **(R2)** Is the service able to deal robustly with reduced availability of infrastructure levels?

- **(R3)** Does the business model assume continued growth in infrastructure? If so, what is the risk associated with this?

- **(R4)** What is the societal value of the proposed service, and in what scenarios of restricted infrastructure would this justify the resultant usage?

- **(R5)** Can a restricted version of the service be imagined, and what would its value and infrastructural burden be? In what collapse scenarios would this be deployable?

- **(R6)** Does the service encourage a healthy relationship with digital technology, and avoid promoting inappropriate dependency on the digital infrastructure?

- **(R7)** Is the service in tune with your values, as a designer? Can you say with heart that the benefits it brings humanity are worth the environmental costs of the supporting infrastructure?

---

## Part C – Redesign: LifeCache Lite

Propose **three concrete design changes** that would make LifeCache fit better within limits while keeping as much of its value as you can. Examples of the kind of change meant: keeping raw data only for a limited time, storing summaries instead of raw video, capturing less often, keeping data on the device instead of the cloud, asking the user before something is stored. Use your own ideas.

For each change:
- say which of E1–E5 it improves, and how;
- redo step 1 of your R1 estimate with the change applied, and give the new GB per person per day;
- name what the user loses.

---

## Task Instructions

**Time available:** 1.5 hours. A suggested split: warm-up 10 min, Part A 20 min, Part B 35 min, Part C 15 min, Reflections 10 min.

Make sure you have an up-to-date copy of your coursework repository available (`git clone` or `git pull` as needed to ensure you are up to date with the server).

In the `week10-sdid` folder (the same folder as this file), create a new markdown document called ```username-week10-labnotes.md```, where `username` is your GitHub login ID.

### Required Structure

1. Create a subsection titled **Warm-up** with the list of cornucopian principles LifeCache relies on.
2. Create a subsection titled **Part A** with answers to each of the **E1–E5** questions.
3. Create a subsection titled **Part B** with answers to each of the **R1–R7** questions, including the R1 estimate table.
4. Create a subsection titled **Part C** with your three design changes.
5. Add a subsection titled **Reflections** with a short paragraph discussing:
   - How different constraints (e.g. available energy, materials, span of human attention) must be taken into account when designing a digital service.
   - How differences in potential audience size (e.g. a health app for a specific disease vs. an app for the general population) impact the necessity of designing within limits.
   - Using the three-levels model from Hilty & Aebischer: give one example of a **direct** effect of LifeCache, one **enabling** effect (induction, obsolescence, substitution or optimisation), and one **systemic** effect such as a rebound.

Don’t forget to `git add` your new file, `commit`, and `push` to the server at least at the end of the task.
