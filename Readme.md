# 📊 PLS-SEM Studio

> **SmartPLS-style visual drag-and-drop Partial Least Squares Structural Equation Modeling (PLS-SEM) — runs 100% locally in your browser with zero dependencies.**

[![Live App](https://img.shields.io/badge/%E2%96%B6_Launch_Live_App-GitHub_Pages-2563EB?style=for-the-badge)](https://UMADEVIGNC.github.io/PLS-SEM-Studio/PLS%20SEM%20GNC%20with%20Result.html)

[![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Zero%20Dependencies-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Client--Side-059669)](#)
[![Theme](https://img.shields.io/badge/UI-Light%20%26%20Dark%20Mode-2563EB)](#)

---

> **Direct Run Link (No Download Needed):** [Open PLS-SEM Studio in your browser](https://UMADEVIGNC.github.io/PLS-SEM-Studio/PLS%20SEM%20GNC%20with%20Result.html)

**Short Description:**
> SmartPLS-style browser-based PLS-SEM studio with drag-and-drop path modeling, bootstrapping, blindfolding $Q^2$, HTMT/Fornell–Larcker validity, and automated research-grade interpretation. Runs 100% locally in a single HTML file.

**Tags:**
`pls-sem` `structural-equation-modeling` `smartpls` `statistics` `econometrics` `research-tools` `bootstrapping` `blindfolding` `htmt` `psychometrics` `data-analysis` `single-file-app` `html5` `javascript`

---

## 🖼️ Screenshots

### Visual Path Modeling
![Visual Path Modeling](modelling.jpeg)

### PLS-SEM Analysis Results
![PLS-SEM Analysis Results](result.jpeg)

---

## ✨ Feature Highlights

* **Zero-Install, 100% Local & Private:** Single standalone `.html` file (`PLS SEM GNC with Result.html`). Your research dataset never leaves your computer or gets uploaded to any external server.
* **SmartPLS-Style Visual Model Builder:**
  * Drag indicators directly from the left palette onto the canvas to create new latent constructs, or drop them onto existing circles to attach them.
  * Switch seamlessly between **Select / Move** and **Connect** modes (or `Shift` + drag) to draw structural arrows.
  * Click any construct to rename it, toggle **Reflective (Mode A)** / **Formative (Mode B)** specification, rotate indicator placement (`left`, `top`, `right`, `bottom`), or delete it.
  * One-click **Auto-layout** (left-to-right topological arrangement) and live **Constructs & Paths Overview** cards synced with the canvas.
  * High-contrast **Light & Dark Mode** with automatic multi-line SVG label wrapping so long construct names fit cleanly inside nodes.
* **Built-In Demo Dataset & Model:** Includes an ECSI-style demo dataset ($n = 250$, 11 indicators across *Expectations*, *Quality*, *Satisfaction*, and *Loyalty*) for instant testing and classroom demonstrations.
* **Complete PLS-SEM Estimation Engine:**
  * Iterative PLS path modeling algorithm (Lohmöller, 1989) supporting **Centroid**, **Factor**, and **Path** inner weighting schemes.
  * Configurable **Bootstrap resampling** (100–5,000 resamples) computing standard errors, $z$-values, and two-tailed normal-approximation $p$-values.
  * **Stone–Geisser $Q^2$ Blindfolding** cross-validated redundancy (configurable omission distance $D = 5\text{--}12$) with SSE and SSO reporting.
  * **$f^2$ Effect Sizes** per structural path and **2-step Specific Indirect Effects (Mediation)**.
* **Comprehensive Validity & Reliability Suite:**
  * Outer weights, outer loadings (with $\ge .708$ flags), bootstrap SE, $z$, and $p$-values.
  * **Cronbach’s $\alpha$**, **Composite Reliability ($\rho_c$)**, **AVE**, and **$\sqrt{\text{AVE}}$**.
  * **Fornell–Larcker Criterion** matrix and **HTMT** ratio matrix (strict $< .85$ / liberal $< .90$ checks).
  * $R^2$, Adjusted $R^2$, and Latent Variable Correlations matrix.
* **Research-Grade Automated Interpretation:**
  * Diagnostic `PASS` / `REVIEW` / `FLAG` cards across measurement reliability, discriminant validity, structural paths, mediation, and explanatory/predictive power.
  * **Copy-paste ready manuscript Results prose** populated with your exact run parameters (`n`, bootstrap count, weighting scheme, and $D$).
* **One-Click Exports & Print Report:** Export **Structural Model CSV**, **Measurement Model CSV**, **Results JSON**, **Full Report (`.txt`)**, or use **Print report** for clean PDF generation.

---

## 🚀 Quick Start

1. **Run Online (No Download):** Click the [**Launch Live App**](https://UMADEVIGNC.github.io/PLS-SEM-Studio/PLS%20SEM%20GNC%20with%20Result.html) badge above.
   *(Or run offline by downloading **`PLS SEM GNC with Result.html`** and double-clicking it in any modern browser.)*
2. **Tab 1 · Data:** Upload a numeric CSV file, paste CSV text, or click **Load demo dataset (ECSI-style, n=250)**.
3. **Tab 2 · Model (Drag & Drop):** Drag indicators onto the canvas to build constructs and connect them with arrows—or click **Demo model** to load the pre-built path diagram.
4. **Tab 3 · Run & Results:** Choose your inner weighting scheme, bootstrap resamples, and blindfolding distance $D$, then click **▶ Run analysis**.
5. Inspect the interactive **Path Model Results** diagram, validity tables, and **Research interpretation** tab, then export your tables or report.

---

## 🔬 Methodological Notes

* **Algorithm:** Iterative PLS path modeling per Lohmöller (1989).
* **Inference:** Normal-approximation two-tailed $p$-values derived from bootstrap standard errors ($z = \text{estimate} / \text{SE}$). For final journal submissions, pairing these with non-parametric percentile or BCa confidence intervals is recommended.
* **Quality Benchmarks:** Reflective reliability ($\alpha, \rho_c \ge .70$), convergent validity ($\text{AVE} \ge .50$, loadings $\ge .708$), discriminant validity ($\text{HTMT} < .85$ strict / $< .90$ liberal; Fornell–Larcker $\sqrt{\text{AVE}}$ > inter-construct correlations), and predictive relevance ($Q^2 > 0$ small, $> 0.25$ medium, $> 0.50$ large), following Hair et al. (2019, 2022) and Henseler et al. (2015).

---

## 👩‍🏫 Author & Citation

**Author:**  
**Dr. K. Umadevi**  
Guru Nanak College, Chennai, Tamil Nadu, India

### Copy-Paste Citation Formats

**APA 7th Edition:**
> Umadevi, K. (2026). *PLS-SEM Studio: SmartPLS-style drag-and-drop Partial Least Squares Structural Equation Modeling web application* [Computer software]. Guru Nanak College, Chennai, Tamil Nadu, India.

**MLA 9th Edition:**
> Umadevi, K. *PLS-SEM Studio: SmartPLS-style Drag-and-Drop Partial Least Squares Structural Equation Modeling Web Application*. Guru Nanak College, Chennai, Tamil Nadu, India, 2026.

**IEEE:**
> K. Umadevi, "PLS-SEM Studio: SmartPLS-style drag-and-drop Partial Least Squares Structural Equation Modeling web application," Guru Nanak College, Chennai, Tamil Nadu, India, 2026.

**BibTeX:**
```bibtex
@software{umadevi2026plssem,
  author       = {Umadevi, K.},
  title        = {PLS-SEM Studio: SmartPLS-style Drag-and-Drop Partial Least Squares Structural Equation Modeling Web Application},
  year         = {2026},
  institution  = {Guru Nanak College, Chennai, Tamil Nadu, India},
  note         = {Single-file client-side HTML5/JavaScript application}
}
```
