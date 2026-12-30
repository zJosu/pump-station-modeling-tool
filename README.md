<div align="center">

# Herramienta Didáctica para Estaciones de Bombeo

Este repositorio contiene el software desarrollado para el Trabajo de Fin de Grado (TFG):
<br>
**"Desarrollo de una herramienta didáctica interactiva para la modelización y estudio de estaciones de bombeo"**

</div>

---

**🌐 Idioma / Language:** [Español](#español) · [English](#english)

<a id="español"></a>
## 🎯 Descripción

Aplicación de escritorio interactiva (Python, CustomTkinter y Matplotlib) para estudiar problemas hidráulicos de estaciones de bombeo. Permite ver en tiempo real cómo afectan los cambios de diseño (diámetros, bombas, válvulas, depósitos) al comportamiento de la instalación.

## 📂 Módulos

| Archivo | Descripción | Ilustración |
| :--- | :--- | :---: |
| **`menu_principal.py`** | Lanzador de la aplicación. | |
| **`Problema_1.py`** | Bombeo entre depósitos con válvula de regulación y depósito presurizado (Hazen-Williams, curva de bomba). | <img src="assets/p1.png" width="140"> |
| **`Problema_2.py`** | Fuente de chorro vertical. | <img src="assets/p2.png" width="140"> |
| **`Problema_3.py`** | Estudio de cavitación (NPSH). | <img src="assets/p3.png" width="140"> |
| **`assets/`** | Recursos gráficos (ilustraciones de cada módulo). | |

## 🚀 Instalación y ejecución

Necesitas **Python 3.9 o superior con Tkinter** (incluido en el instalador de python.org; con Homebrew instala además `python-tk`).

```bash
git clone https://github.com/zJosu/pump-station-modeling-tool.git
cd pump-station-modeling-tool
python -m venv .venv
source .venv/bin/activate   # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
python menu_principal.py
```

---

<a id="english"></a>
## 🎯 Description

Interactive desktop application (Python, CustomTkinter and Matplotlib) to study hydraulic problems of pumping stations. It shows in real time how design changes (pipe diameters, pumps, valves, tanks) affect the behaviour of the installation.

Developed as a Bachelor's Thesis (TFG) at the University of the Basque Country (UPV/EHU). The user interface is in Spanish.

## 📂 Modules

| File | Description |
| :--- | :--- |
| **`menu_principal.py`** | Application launcher. |
| **`Problema_1.py`** | Pumping between tanks with a control valve and a pressurised tank (Hazen-Williams head losses, pump curve). |
| **`Problema_2.py`** | Vertical jet fountain. |
| **`Problema_3.py`** | Cavitation study (NPSH). |

## 🚀 Installation and usage

Requires **Python 3.9+ with Tkinter** (bundled with the python.org installer; with Homebrew also install `python-tk`).

```bash
git clone https://github.com/zJosu/pump-station-modeling-tool.git
cd pump-station-modeling-tool
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python menu_principal.py
```

---
<div align="center">
  


**Autor:** Josu Zabala Muxika  
**Tutora:** Idoya Pellejero Salaverria  
**Curso:** 2025/2026  
**Universidad del País Vasco (UPV/EHU)**

</div>
