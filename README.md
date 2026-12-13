<div align="center">

# 📉 DCA & Reserves Desktop

**A Windows desktop application for Decline Curve Analysis (DCA), automated quality control and probabilistic reserves estimation (P90 / P50 / P10) of oil & gas wells.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)
![NumPy/SciPy](https://img.shields.io/badge/NumPy_·_SciPy-013243?logo=numpy&logoColor=white)
![Source](https://img.shields.io/badge/source_code-private-lightgrey)

</div>

> 🔒 **The source code is private** (built for an oil & gas operator). This page showcases what the application does and how it is built. A live demo can be arranged on request.

## The problem

Reservoir engineers fit decline curves well by well — often manually, in several tools — then copy results into spreadsheets to build reserves tables. It is slow, hard to audit, and the quality of each fit is subjective.

## The solution

A single desktop workbench that imports production history, fits **Arps decline models** automatically, flags poor fits with **statistical QC**, lets the engineer override anything manually, and rolls the results up into **reserves by category** and **field/block reports**.

## Key features

- **Automatic DCA engine** — exponential, hyperbolic and harmonic Arps models, forecast to an **economic limit**
- **Automatic ⇄ manual mode** per well (`Ctrl+M`) with a manual parameter panel and live preview
- **Quality control** — goodness-of-fit metrics (R², RMSE), production-anomaly detection, and ranking of wells by fit quality (manual overrides are preserved)
- **Probabilistic reserves** — P90 / P50 / P10 for producing wells, plus **undeveloped wells** via type curves
- **Artificial lift & cut-off configuration** — pump types and economic-limit settings
- **Data connectors** — MySQL production databases and **MS Access / OFM** files (`.mdb`, `.accdb`) into a local SQLite workspace
- **Interactive charts** (Matplotlib) with zoom, axis locking, overlays, undo/redo of display settings and **print-quality export** (96 / 150 / 300 DPI)
- **Block / field reports** generated from approved results
- **Modern UI** — ribbon toolbar, resizable panels, tree navigation (block → field → well), HiDPI-aware, adjustable UI zoom

## Architecture

```mermaid
flowchart TD
    UI[PyQt5 UI<br/>ribbon · nav tree · charts · panels]
    UI --> DCA[DCA engine<br/>Arps models · forecast]
    UI --> QC[QC engine<br/>fit metrics · outliers]
    UI --> REP[Report engine<br/>P90/P50/P10 · block reports]
    DCA <--> DB[(SQLite workspace)]
    QC <--> DB
    REP <--> DB
    DB <--> MY[MySQL reader]
    DB <--> AC[MS Access / OFM reader]
```

Three clear layers — **UI**, **engineering engines**, **data** — so the numerical code is testable without any GUI.

## Tech stack

Python · PyQt5 · pandas · NumPy / SciPy · Matplotlib · SQLite · MySQL connector · pyodbc (MS Access) · openpyxl · PyInstaller (Windows packaging)

## My role

Designed and built the application end to end: engineering calculations, data layer, UI/UX, report generation and testing.

## Contact

Details or a demo? [Open an issue](../../issues) or reach me on [LinkedIn](https://www.linkedin.com/in/mosab3482/).

— [Mosab Mohammed Alawad](https://github.com/mosab3482)
