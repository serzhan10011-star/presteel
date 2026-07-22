# 🏗️ PreSteel — AI Steel-Structure Designer

**Live platform → [presteel.onrender.com](https://presteel.onrender.com)**

A web platform that automatically designs steel structures (hangars, warehouses, light-gauge steel frames): from building parameters it builds a structural scheme, computes loads, generates a 3D model, and produces specs & drawings per engineering codes (SP RK / GOST).

## What it does
- 📐 Building parameters → **structural frame scheme**
- ⚖️ **Load calculation** (snow, wind, dead load) per codes
- 🧱 **Section selection**, solver, checks
- 🖥️ Interactive **3D model** (Three.js)
- 📄 Auto **BOM / KM / KMD** output, SAF export
- 🤝 **Tekla Structures** integration (Open API, C#/.NET)

## Stack
`Python` · `FastAPI` · `Three.js` · `ssconstructor` engine (loads, frame, solver, sections, reports)
Codes knowledge base (Markdown + YAML, RAG-style) · `C#/.NET` Tekla service · `pytest`

## Scale
59 Python modules, an engineering solver, a normative knowledge base, and export to industry formats. One of the most serious projects in my portfolio.

> Source is private. This is an overview; the live platform is linked above.

📫 serzhan10011@gmail.com
