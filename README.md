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

<p align="center"><img src="docs/demo_npsh.gif" alt="Demo: al subir la temperatura del agua el NPSH disponible baja y aparece el peligro de cavitación" width="900"></p>

*Demo del módulo de cavitación (NPSH): con la bomba ya instalada, se sube la temperatura del agua de 12 a 46 °C. La presión de vapor aumenta, el NPSH disponible (verde discontinuo) baja por debajo del requerido (azul) y la aplicación avisa de cavitación; al reducir el caudal vuelve a haber margen.*


https://github.com/user-attachments/assets/ccfd8375-78ff-43ac-96f0-f7698aef48bc


## 📸 Capturas

| | |
| :---: | :---: |
| <img src="docs/menu.png" width="440"><br>**Menú principal** | <img src="docs/problema1.png" width="440"><br>**Problema 1** · bombeo entre depósitos: curva de la instalación, curva de la bomba y punto de funcionamiento |
| <img src="docs/problema2.png" width="440"><br>**Problema 2** · fuente de chorro: selección de rodete, punto de funcionamiento y regulación con válvula | <img src="docs/problema3_cavitacion.png" width="440"><br>**Problema 3** · alarma de cavitación cuando NPSH disponible < NPSH requerido |

## 📂 Módulos

| Archivo | Descripción |
| :--- | :--- |
| **`menu_principal.py`** | Lanzador de la aplicación. |
| **`Problema_1.py`** | Bombeo entre depósitos con válvula de regulación y depósito presurizado (pérdidas de Hazen-Williams, curva de la bomba, punto de funcionamiento). |
| **`Problema_2.py`** | Fuente de chorro vertical: selección de la bomba de una familia, punto de funcionamiento, regulación con válvula y coste energético. |
| **`Problema_3.py`** | Estudio de cavitación (NPSH) en dos fases: cálculo de la cota de la bomba Z_D y verificación operacional. |
| **`assets/`** | Imágenes usadas por la interfaz del menú. |

## 🚀 Instalación y ejecución

Necesitas **Python 3.10 o superior con Tkinter** (incluido en el instalador de python.org; con Homebrew instala además `python-tk`).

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

<p align="center"><img src="docs/demo_npsh.gif" alt="Demo: as water temperature rises, available NPSH drops and the cavitation alarm appears" width="900"></p>

*Demo of the cavitation (NPSH) module: with the pump already installed, the water temperature is raised from 12 to 46 °C. Vapour pressure increases, the available NPSH (dashed green) falls below the required one (blue) and the app raises a cavitation alarm; reducing the flow rate restores the margin.*

## 📸 Screenshots

| | |
| :---: | :---: |
| <img src="docs/menu.png" width="440"><br>**Main menu** | <img src="docs/problema1.png" width="440"><br>**Problem 1** · pumping between tanks: system curve, pump curve and operating point |
| <img src="docs/problema2.png" width="440"><br>**Problem 2** · jet fountain: impeller selection, operating point and valve regulation | <img src="docs/problema3_cavitacion.png" width="440"><br>**Problem 3** · cavitation alarm when available NPSH < required NPSH |

## 📂 Modules

| File | Description |
| :--- | :--- |
| **`menu_principal.py`** | Application launcher. |
| **`Problema_1.py`** | Pumping between tanks with a control valve and a pressurised tank (Hazen-Williams head losses, pump curve, operating point). |
| **`Problema_2.py`** | Vertical jet fountain: pump selection from a family, operating point, valve regulation and energy cost. |
| **`Problema_3.py`** | Cavitation study (NPSH) in two phases: pump elevation Z_D design and operational check. |
| **`assets/`** | Images used by the menu interface. |

## 🚀 Installation and usage

Requires **Python 3.10+ with Tkinter** (bundled with the python.org installer; with Homebrew also install `python-tk`).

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
