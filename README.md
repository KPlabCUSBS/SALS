# SaProt Alignment and Logo Studio (SALS)

A single-file, zero-build, browser-based studio for publication-grade Multiple Sequence Alignments (MSA), PDB/mmCIF secondary structure annotation, SaProt 3Di structural alignments, and conservation sequence logos—inspired by [ESPript](https://espript.ibcp.fr/) and [WebLogo 3](https://weblogo.threeplusone.com/).

## Features

### Alignment & SaProt 3Di Input
- **Multi-Format MSA Parsing:** Drag-and-drop, upload, or paste FASTA (`.fa`, `.fasta`, `.faa`, `.fna`) and ClustalW (`.aln`, `.clustal`) files with automatic Protein vs. Nucleotide alphabet detection.
- **Combined SaProt FASTA Auto-Split:** Automatically detects and splits single-file SaProt alignments (alternating uppercase amino acid + lowercase 3Di/`#` tokens).
- **Paired 3Di Structural Alignments:** Pair Foldseek or FoldMason `_ss.fa` / `.3di` alignments by normalized sequence ID or row order with automatic gap-correspondence validation.
- **Decoupled 3Di Controls:** Independently toggle **Alignment Display** (`AA`, `SaProt (AA₃ᴅᵢ)`, `3Di`), **Coloring** (`AA` vs. `3Di`), and **Logo Alphabet** (`AA` vs. `3Di`).
- **Built-in Demo Datasets:** Includes a classic **Ubiquitin (`1UBQ`)** alignment and a twilight-zone **Ubiquitin-like Superfamily SaProt 3Di Demo**.

### PDB / mmCIF Secondary Structure & In-Browser DSSP
- **Direct Structure Loading:** Fetch structures directly from RCSB PDB by 4-character ID, upload `.pdb` / `.cif` / `.mmcif` files, or paste raw structure text.
- **In-Browser Kabsch–Sander DSSP Engine:** Automatically falls back to computing hydrogen-bond secondary structure (`H`, `G`, `E`, `C`) directly from 3D backbone coordinates (`N`, `CA`, `C`, `O`) when header annotations are absent—or force DSSP on demand.
- **Sequence Mapping:** Sliding-window best-match alignment to any chosen reference sequence, with a manual offset slider and an editable `H/G/E/C` string.
- **ESPript-Style Vector Track:** Renders sinusoidal $\alpha$-helices (`α`), $3_{10}$-helices (`η`), $\beta$-strand arrows (`β`), and strict `TT` turn labels.

### Coloring Schemes
- **Amino Acid / Nucleotide:** ESPript Classic (red conserved / blue-boxed similar), ClustalW/ClustalX, BLOSUM62 (Jalview style), % Identity, WebLogo Chemistry, Kyte–Doolittle Hydrophobicity, Taylor/Zappo, and Nucleotide Classic.
- **3Di Structural States:** Foldseek `mat3di` substitution matrix, 3Di % Identity, 3Di Categorical (helix-core, strand, turn/bend clusters), and 3Di ESPript Style (teal box).

### WebLogo 3-Grade Sequence Logo Engine
- **Statistical Models:** Bayesian Dirichlet posterior mean relative entropy with optional 95% confidence interval error bars, Schneider–Stephens small-sample correction ($e_n$), or raw entropy/KL divergence.
- **Background Priors:** Natural amino acid composition (McCaldon & Argos), equiprobable priors, or customizable nucleotide GC% presets (*E. coli*, *H. sapiens*, *S. cerevisiae*, *D. melanogaster*, *C. elegans*).
- **Typography & Layout:** Deterministic PostScript glyph ink-box metrics, WebLogo 5:1 stack aspect ratio lock, serifed `I` rendering, and configurable gap scaling (width, height, or none).

### Interactive Workspace & Export
- **Overview Minimap:** Visualizes secondary structure and conservation bits across the full alignment; click and drag to brush-select regions.
- **Multi-Region Support:** Display the entire alignment or multiple 1-based ranges stitched with `//` break markers or stacked as separate blocks.
- **Live Column & Cell Inspector:** Hover over any column or residue to inspect position, PDB residue number, consensus, bits, 95% CI, secondary structure, and `mat3di` scores.
- **Publication Export:** Export standalone **SVG** (Combined, Logo Only, or Alignment Only), high-resolution **300 DPI PNG**, or copy raw SVG markup to the clipboard with white or transparent backgrounds.

## Getting Started

No build tools, npm packages, or backend servers are required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/saprot-alignment-logo-studio.git
   ```
2. Open `index.html` (or `SaProt Alignment and Logo Studio_v4.html`) in any modern web browser (Chrome, Firefox, Edge, Safari).

> **Note:** An active internet connection is used to load Tailwind CSS, Google Fonts (`Inter` and `JetBrains Mono`), and to fetch structures by ID from RCSB PDB. All alignment parsing, DSSP calculation, logo math, and SVG/PNG rendering run 100% locally in your browser.

## Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| Select alignment region | Click and drag across the **Overview Minimap** |
| Inspect column / residue | Hover over any alignment cell, ruler, or logo column |
| Switch view mode | Use toolbar tabs: **Combined View**, **Logo Only**, **Alignment + SS** |
| Toggle 3Di display / color / logo | Use the quick **Text / Color / Logo** pills in the workspace toolbar (when 3Di is loaded) |
| Zoom / Fit canvas | Use the `−`, `+`, and **Fit** buttons in the workspace toolbar |
| Upload MSA | Drag and drop a FASTA / ClustalW / SaProt file onto the **Data** tab drop zone |
| Fetch RCSB structure | Enter a 4-character PDB ID and press `Enter` or click **Fetch** |

## Inspiration

- **ESPript 3.0:** Secondary structure ribbon/arrow aesthetics, strict/similar conservation boxing, and `TT` turn annotations.
- **WebLogo 3:** Bayesian Dirichlet information content math, 95% error bars, 5:1 stack aspect ratio, and glyph ink-box scaling.

*SaProt Alignment and Logo Studio is an independent client-side tool and is not officially affiliated with ESPript, WebLogo, Foldseek, or SaProt.*

## References

1. **SaProt (Structure-aware Protein Language Model):** Su, J., Han, C., Zhou, Y., Shan, J., Zhou, X., & Yuan, F. (2024). *SaProt: Protein Language Modeling with Structure-aware Vocabulary.* ICLR 2024. https://doi.org/10.1101/2023.10.01.560349
2. **Foldseek & 3Di Structural Alphabet:** van Kempen, M., Kim, S. S., Tumescheit, C., Mirdita, M., Lee, J., Gilchrist, C. L. M., Söding, J., & Steinegger, M. (2024). *Fast and accurate protein structure search with Foldseek.* Nature Biotechnology, 42, 243–246. https://doi.org/10.1038/s41587-023-01773-0
3. **ESPript 3.0:** Robert, X., & Gouet, P. (2014). *Deciphering key features in protein structures with the new ENDscript server.* Nucleic Acids Research, 42(W1), W320–W324. https://doi.org/10.1093/nar/gku316
4. **WebLogo 3:** Crooks, G. E., Hon, G., Chandonia, J. M., & Brenner, S. E. (2004). *WebLogo: A Sequence Logo Generator.* Genome Research, 14(6), 1188–1190. https://doi.org/10.1101/gr.849004
5. **Sequence Logo Information Theory:** Schneider, T. D., & Stephens, R. M. (1990). *Sequence logos: a new way to display consensus sequences.* Nucleic Acids Research, 18(20), 6097–6100. https://doi.org/10.1093/nar/18.20.6097
6. **DSSP Secondary Structure Assignment:** Kabsch, W., & Sander, C. (1983). *Dictionary of protein secondary structure: Pattern recognition of hydrogen-bonded and geometrical features.* Biopolymers, 22(12), 2577–2637. https://doi.org/10.1002/bip.360221211
7. **BLOSUM62 Matrix:** Henikoff, S., & Henikoff, J. G. (1992). *Amino acid substitution matrices from protein blocks.* PNAS, 89(22), 10915–10919. https://doi.org/10.1073/pnas.89.22.10915
8. **Kyte–Doolittle Hydrophobicity:** Kyte, J., & Doolittle, R. F. (1982). *A simple method for displaying the hydropathic character of a protein.* Journal of Molecular Biology, 157(1), 105–132. https://doi.org/10.1016/0022-2836(82)90515-0
9. **Natural Amino Acid Background Composition:** McCaldon, P., & Argos, P. (1988). *Oligopeptide biases in protein sequences and their use in predicting protein coding regions in nucleotide sequences.* Proteins: Structure, Function, and Bioinformatics, 4(2), 99–122. https://doi.org/10.1002/prot.340040204

## License

This project is open source and available under the [MIT License](LICENSE).