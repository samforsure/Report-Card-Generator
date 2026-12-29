<div align="center">

<!-- Animated Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:16386c,100:2563eb&height=210&section=header&text=Report%20Card%20Generator&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Print-Ready%20A4%20Academic%20Performance%20Profile%20Studio&descAlignY=58&descSize=17&animation=fadeIn" width="100%" alt="Report Card Generator Banner" />

<br />

<!-- Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Made%20By-Samadhan%20Pathak-16386c?style=for-the-badge&logo=github&logoColor=white" alt="Made By Samadhan Pathak" />
  <img src="https://img.shields.io/badge/NeonX%20Development-Founder-2563eb?style=for-the-badge&logo=sparkles&logoColor=white" alt="NeonX Development Founder" />
  <img src="https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/GUI-PyWebView-0f172a?style=flat-square&logo=windowsterminal&logoColor=white" alt="PyWebView" />
  <img src="https://img.shields.io/badge/Rendering-Pillow%20(PIL)-1e4b8f?style=flat-square" alt="Pillow" />
  <img src="https://img.shields.io/badge/Export-PNG%20%7C%20JPG%20%7C%20PDF-dc2626?style=flat-square" alt="Export Formats" />
</p>

<p align="center">
  <b>A sleek desktop &amp; CLI tool for generating print-ready, A4-proportioned school report cards with live preview, automatic CBSE grading, custom branding, and multi-format export.</b>
</p>

</div>

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🖥️ Modern Desktop Studio</h3>
      <ul>
        <li>Built on <b>PyWebView</b> with a responsive HTML/CSS/JS interface.</li>
        <li>Real-time <b>live preview</b> of the generated report card as you edit.</li>
        <li>Native file dialogs for picking logos, student photos, and JSON templates.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🖨️ Print-Ready A4 Output</h3>
      <ul>
        <li>High-resolution rendering powered by <b>Pillow (PIL)</b>.</li>
        <li>Export directly to <b>PNG</b>, <b>JPEG</b>, or <b>A4 PDF</b>.</li>
        <li>Smart file naming using student Roll Number or Name.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Automated Scholastic Grading</h3>
      <ul>
        <li>Supports <b>Term 1 &amp; Term 2</b> Internal + Theory marks.</li>
        <li>Automatic <b>8-point CBSE grading</b> (<code>A1</code> through <code>E</code>).</li>
        <li>Includes Co-Scholastic areas, Enrichment activities, Attendance, and Remarks.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏫 Custom School Branding</h3>
      <ul>
        <li>Custom school logo, name, subtitle, and motto.</li>
        <li>Optional <b>ISO 9001</b> certification badge &amp; configurable watermark.</li>
        <li>Save and load student profiles via portable <b>JSON</b> templates.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Core Engine** | Python 3.10+ & Pillow (`PIL`) | A4 layout rendering, typography, tables, badges & watermarks |
| **Desktop UI** | PyWebView (`HTML5` / `CSS3` / `JS`) | Interactive form editor, live base64 preview & native dialogs |
| **Data Format** | JSON | Portable student & school configuration templates |
| **Export** | PNG, JPEG, PDF | Print-ready digital and physical distribution |

---

## 🚀 Usage Overview

> **Note:** This repository hosts the documentation and license.

### Desktop GUI
```bash
python gui.py
```

### Command-Line Interface (CLI)
```bash
# Generate a report card using default sample data
python main.py -o report_card.png

# Generate from a custom JSON data file
python main.py --input sample_data.json --output student_card.pdf

# Export a blank/sample JSON template
python main.py --dump-sample-json template.json
```

---

<details>
<summary><b>📐 Grading Scale Reference (8-Point CBSE Scholastic Scale)</b></summary>

<br />

| Marks Range | Grade |
| :---: | :---: |
| `91 – 100` | **A1** |
| `81 – 90` | **A2** |
| `71 – 80` | **B1** |
| `61 – 70` | **B2** |
| `51 – 60` | **C1** |
| `41 – 50` | **C2** |
| `33 – 40` | **D** |
| `0 – 32` | **E** |

</details>

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">

### 👑 Credits

**Made By Samadhan Pathak**  
*Founder — **NeonX Development***

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:16386c,100:0f172a&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
