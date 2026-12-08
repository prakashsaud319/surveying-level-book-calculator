# Surveying Level Book Calculator

A web tool that reduces a levelling field book by **both** standard methods — **rise & fall** and **height of instrument (HI)** — with the surveyor's arithmetic checks computed automatically. Built by **Prakash Saud**, B.Arch. student (3rd semester), Far Western University, School of Engineering, Mahendranagar, Nepal, from his on-the-job training surveying work.

**Live tool:** open `index.html` in any browser — no server or build step needed.

## What it does

- Book a full levelling run: stations with chainage, **backsight (BS)**, **intermediate sight (IS)** and **foresight (FS)** readings, change points and multiple instrument setups
- Computes **reduced levels (RL)** by the rise & fall method, the height-of-instrument method, or a combined "Both" view
- Runs the standard three-way arithmetic check live, with a pass/fail verdict:

```
ΣBS − ΣFS  =  ΣRise − ΣFall  =  Last RL − First RL
```

- Booking warnings while you type: missing backsight on a setup, IS and FS booked on the same point, an unclosed run
- Optional closing benchmark: enter the known closing RL and the tool reports the **misclosure** with a tolerance note
- Run totals (ΣBS, ΣFS, ΣRise, ΣFall) and a **longitudinal profile** drawn from your chainages and reduced levels
- Download the finished level book as **CSV**, or copy the check summary
- Fully usable on a phone — each station stacks into a labelled block

## Worked example (preloaded)

The tool opens on a canal levelling example of the kind run during irrigation OJT work: chainage 0+000 to 0+200 from a benchmark of RL 100.000, with two change points and three instrument setups. It reduces to a final RL of **100.400**, and all three check quantities agree at **+0.400 m** — the book balances.

## Why this project

Levelling was core field work in both of my infrastructure placements — canal surveying at Mahakali Irrigation Project Stage-III, Mahendranagar (Jun–Sep 2025) and the Mahakali River Training Project, Khalanga, Darchula (Apr–Jul 2023). This tool automates the reduction and checking I learned to do by hand in the field book.

## Project structure

- `index.html` — the complete tool (HTML, CSS and JavaScript in one file)

## Related project

- [Manning's Open-Channel Flow Calculator](https://github.com/prakashsaud319/manning-flow-calculator) — open-channel flow with hand-verified test cases

## Author

Prakash Saud — architecture undergraduate with a technical civil engineering background; surveying, estimation/BOQ and site supervision experience from two infrastructure OJT placements.

- Portfolio: https://prakash-saud-portfolio.vercel.app/
- LinkedIn: https://linkedin.com/in/prakash-saud-93a282420
