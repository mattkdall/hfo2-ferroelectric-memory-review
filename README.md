# HfO₂-Based Ferroelectric Thin Films for Low-Power Memory Applications

**A technical review paper on ferroelectric hafnium oxide, from thin-film process control to Micron's 32 Gb NVDRAM.**

Matt Kuykendall · ECE 439 Thin Film Technology · The University of Alabama · Fall 2026

📄 **[Read the paper (PDF)](HfO2_Ferroelectric_Thin_Films_Kuykendall.pdf)**

---

## Abstract

Artificial intelligence is intensifying the memory bottleneck, as dynamic random-access memory (DRAM) is fast but volatile and NAND flash is nonvolatile but slow, creating a need for new memory. Ferroelectric hafnium oxide (HfO₂), first reported in 2011, addresses key integration problems of perovskites such as lead zirconate titanate because it is compatible with chip manufacturing, ferroelectric below 10 nm, and lead-free. This paper reviews the origin of its metastable orthorhombic phase, the effects of doping, oxygen vacancies, capping, and annealing, and film preparation, emphasizing atomic layer deposition. It compares ferroelectric random-access memory (FeRAM), ferroelectric field-effect transistors, and ferroelectric tunnel junctions, which share a switchable ferroelectric layer but differ in readout method. A detailed examination of Micron's 32 Gb non-volatile DRAM (NVDRAM) shows that its 5.7 nm hafnium–zirconium oxide capacitor maintained an effective 2Pr above 55 µC/cm² through 10¹² cycles, with retention exceeding 10 years at 55 °C. HfO₂ is a viable memory material, but endurance, wake-up, retention, and switching voltage still limit mainstream use. Overcoming these challenges could advance AI memory, neuromorphic computing, and architectures beyond the conventional von Neumann design.

## What the paper covers

| Section | Topic |
|---|---|
| I | Abstract |
| II | Introduction: the AI memory bottleneck, why perovskite ferroelectrics failed to scale, and the 2011 discovery of ferroelectric HfO₂ |
| III | Current status: origin of the metastable orthorhombic phase, the factors that control it, reliability challenges, and recent advances |
| IV | Film preparation: PVD vs. chemical methods, a comparison of sputtering, PLD, CSD, and ALD, and a detailed review of atomic layer deposition |
| V | Applications: FeRAM, FeFETs, and FTJs, plus neuromorphic, energy-storage, and sensing uses |
| VI | Detailed application: device structure, operation, and performance of Micron's 32 Gb NVDRAM compared with DRAM |
| VII | Conclusion and future trends |

## Key takeaways

- **Process control is everything.** The ferroelectric phase is metastable, so it only forms when doping, oxygen content, the TiN cap, and the anneal are tuned together.
- **ALD maps directly to phase control.** Ozone dose time sets oxygen vacancies, the precursor cycle ratio sets doping, and amorphous deposition followed by a capped anneal provides kinetic control.
- **Oxygen vacancies cut both ways.** They stabilize the ferroelectric phase, but their redistribution during cycling drives wake-up and fatigue.
- **The material works; reliability is the gate.** Micron's NVDRAM shows FeRAM at 32 Gb with >10-year retention, but endurance and latency still trail DRAM.

## Skills demonstrated

Thin-film deposition (ALD, sputtering, PLD, CSD) · vacuum and film-growth fundamentals · ferroelectric materials and phase stability · semiconductor memory devices (FeRAM, FeFET, FTJ, DRAM) · reliability metrics (endurance, retention, wake-up, imprint) · literature review and technical writing in IEEE style

## References

The paper cites 15 peer-reviewed sources, including:

- U. Schroeder, M. H. Park, T. Mikolajick, and C. S. Hwang, "The fundamentals and applications of ferroelectric HfO₂," *Nat. Rev. Mater.*, 2022. [doi:10.1038/s41578-022-00431-2](https://doi.org/10.1038/s41578-022-00431-2)
- N. Ramaswamy et al., "NVDRAM: A 32Gb dual layer 3D stacked non-volatile ferroelectric memory with near-DRAM performance for demanding AI workloads," *IEDM*, 2023. [doi:10.1109/IEDM45741.2023.10413848](https://doi.org/10.1109/IEDM45741.2023.10413848)
- H. A. Hsain et al., "Many routes to ferroelectric HfO₂: A review of current deposition methods," *J. Vac. Sci. Technol. A*, 2022. [doi:10.1116/6.0001317](https://doi.org/10.1116/6.0001317)
- J. P. B. Silva et al., "Roadmap on ferroelectric hafnia- and zirconia-based materials and devices," *APL Mater.*, 2023. [doi:10.1063/5.0148068](https://doi.org/10.1063/5.0148068)
- T. S. Böscke et al., "Ferroelectricity in hafnium oxide thin films," *Appl. Phys. Lett.*, 2011. [doi:10.1063/1.3634052](https://doi.org/10.1063/1.3634052)

The full reference list is in the paper.

## Notes

- This is a literature review written for a course. It does not report original experimental work.
- Figures and data from the cited works belong to their original authors and publishers. They appear in the paper with citations for educational purposes only.
- AI tools (Claude, by Anthropic) assisted with literature search, summarizing and understanding papers, and editing. All content was written by the author and checked against the original sources.

## Acknowledgements

Thanks to Dr. Kotru for teaching ECE 439, and to Dr. Uwe Schroeder (NaMLab) for sharing copies of his publications.

---

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/matt-kuykendall-/)
