<a id="readme-top"></a>

# Photosen – Photosensitivity & Simulation Sickness Video Analyzer

> **Academic Project | Texas A&M University (Aug 2023 – Dec 2023)**

---

[![LinkedIn][linkedin-shield]][linkedin-url]
[![Texas A&M University][tamu-shield]][tamu-url]

<div align="center">
  <img src="git_images/Logo.png" alt="Photosen Logo" width="250" height="250">

  <h2>Photosen</h2>
  <p><i>A Python-powered tool that analyzes videos for photosensitive epileptic triggers and simulation sickness risks</i></p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#project-overview">Project Overview</a></li>
    <li><a href="#problem-statement">Problem Statement</a></li>
    <li><a href="#proposed-solution">Proposed Solution</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisities</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#running-the-app">Running the App</a></li>
      </ul>
    </li>
    <li>
      <a href="#how-it-works">How It Works</a>
      <ul>
        <li><a href="#flash-detection">Flash Detection</a></li>
        <li><a href="#camera-shake-detection">Camera Shake Detection</a></li>
        <li><a href="#gui--threshold-control">GUI & Threshold Control</a></li>
      </ul>
    </li>
    <li><a href="#project-demo">Project Demo</a></li>
    <li><a href="#team--contributions">Team & Contributions</a></li>
    <li><a href="#acknowledgements">Acknowledgements</a></li>
  </ol>
</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Overview

Photosen is a Python-based desktop application designed to make online video content safer and more inclusive for users who are sensitive to flashing lights and rapid camera movement. The tool analyzes videos for two categories of potential triggers:

- **Photosensitive epileptic triggers** – sudden, rapid changes in brightness that may induce seizures
- **Simulation sickness risks** – excessive camera shake or motion that can cause discomfort or nausea

Up analysis, Photosen provides the user with a clear **warning** or **all-clear** message, empowering individuals to make informed decisions before watching a video.

Photosen was developed by a **four-member team** as part of a university Human-Computer Interaction (HCI) course project, applying HCI principles to enhance digital inclusivity.

> _This project emphasizes accessibility and inclusive design, contributing to a healthier and more accessible online experience._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Problem Statement

Many videos on the internet contain content that can be harmful to individuals with photosensitive conditions or susceptibility to simulation sickness – including those with epilepsy, vestibular disorders, or motion sensitivity. There is currently no standard, accessible tool that allows users to proactively screen video content before viewing it.

Our goal was to built a lightweight, approachable tool that:

- Detects potentially harmful visual patterns in video content
- Gives users agency over what they watch
- Promotes **digital inclusivity** for neurologically diverse audiences

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Proposed Solution

Photosen address this gap by providing a desktop GUI application where users can:

1. Set their desired **sensitivity threshold** (aligned with medically established standards or ~25 - 35 Hz for photosensitivity)
2. Select and submit a **video file** for analysis
3. Receive an instant **warning** or **all-clear** notification based on the analysis results

The tool handles two distinct detection pipelines – flash detection and camera shake detection – and flags a video if either condition is triggered.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Built With

- [![Python][python-shield]][python-url]
- [![NumPy][numpy-shield]][numpy-url]
- [![OpenCV][opencv-shield]][opencv-url]
- [![Tkinter][tkinter-shield]][tkinter-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

Make sure you have **Python 3** installed. You can verify with:

```bash
python --version
```

Then install the required libraries:

```bash
pip install opencv-python numpy
```

> **Note:** `tkinter` is included with most standard Python installations. If it's missing, refer to your OS's Python distribution docs to install it.

---

### Installation

1. Clone the repository:

```bash
git clone https://github.com/kawanArdalan7/Photosen.git
```

2. Navigate into the project directory:

```bash
cd Photosen
```

---

### Running the App

```bash
py driver.py
```

Once launched:

1. Use the **slider** to set your desired sensitivity threshold (recommended: 25 - 35 for photosensitivity screening)
2. Click **Set Value** to confirm the threshold
3. Select a **video file** to analyze via the file dialog
4. Photosen will display either a **warning** or an **all-clear** message based on the results (it may take some time)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## How It Works

### Flash Detection

The flash detection algorithm (`flash_detect.py`) processes videos frame-by-frame using **OpenCV**:

1. Each frame is converted to **greyscale**
2. The **average brightness** of each frame is computed
3. The **absolute difference** in brightness between consecutive frames is calculated
4. If that difference exceeds the user-defined threshold, the video is flagged as containing flashing content

The medically established threshold for flashing content likely to trigger symptoms in photosensitive individuals is approximately **25 - 35 Hz**, which serves as the recommended range for the sensitivity slider.

---

### Camera Shake Detection

The camera shake detection algorithm (`cam_shake.py`) users **optical flow** to measure inter-frame motion:

1. Consecutive frames are converted to **greyscale**
2. **Farneback optical flow** is computed between each frame pair using OpenCV
3. The **magnitude** of motion vectors across the frame is averaged
4. If the average magnitude exceeds the shake threshold, the video is flagged for excessive camera movement

---

### GUI & Threshold Control

The graphical interface (`GUI.py`) is built with **Tkinter** and provides:

- A **slider** for the user to set their sensitivity threshold before analysis
- A **file dialog** for selecting the video to be analyzed
- A **warning message box** if flashing or camera shake is detected
- An **all-clear message box** if the video passes both checks

The driver script (`driver.py`) ties the GUI, flash detection, and camera shake detection together into a unified workflow.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Demo

<div align="center">
  <a href="https://www.youtube.com/watch?v=3in7w4iwCZw">
    <img src="https://img.youtube.com/vi/3in7w4iwCZw/0.jpg" alt="Photosen Demo Video">
  </a>
</div>

> The demo showcases the full workflow – setting a sensitivity threshold, submitting a flashing video, receiving a warning, and then testing camera shake detection on a separate video.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Team & Contributions

Special thanks to my fellow team members:

- **[Uchenna Akahara][uchenna-akahara-linkedin-url]**
- **[Hexin Hu][hexin-hu-linkedin-url]**
- **[Ethan Huynh][ethan-huynh-linkedin-url]**

Extra thanks to our project advisor/professor:

- **[Dr. J. Michael Moore][michael-moore-linkedin-url]**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Acknowledgements

Special thanks to these additional resources:

- [Call of Duty: Warzone Moments (flashing video)][flashing-video-url]
- [Mongraal (shaking video)][shaking-video-url]
- [Shutterstock (purple, non-triggering video)][shutterstock-url]
- [Best-README-Template by othneildrew][readme-template-url]
- [Img Shields][shields-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- VARS -->

<!-- SHIELDS & LINKS -->
[linkedin-shield]: https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=fff
[linkedin-url]: https://www.linkedin.com/in/kardalan/
[tamu-shield]: https://img.shields.io/badge/TEXAS_A%26M_UNIVERSITY-500000?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAcCAMAAABF0y+mAAAAkFBMVEVQAAFQAABPAABFAABOAABdGRq/qanCra1hKShNAABoLCv////S0tLMzs7o6up1RUVlJif5+fn07+/e39/k3t5VAABcDw7s5eXk399KAADbzc3h1tZVDg57Tk5IAABwPT1+U1O2oKClh4ddISCSbm2vlZViICDJtraLZGQ9AADPv77YysqaeHdpNTXOu7uFW1uEcO8+AAABT0lEQVR4AYXShcKzIBiGYeBlwZ4lC350Yse/PP+z+8T4Ou6FymUr+zP+TaMJ+ibZm5xMvzab96oWWK4+tcZG9bgFdkPrcbp+h4Buh4Cln2hg/wEP6ng8GSz/LY5HG+DjliFJdW7xMFeSAgADChZF0UZx0aMjipMokUTC43maTjM7YF6k6YasK9PppEVVATjQgOcaCKxrACz8ljYEpiPmGw0k//2Q6G+C3hklhmOKFi8JgIwY45Qiq1G4Abk2IQxqZI4xyTWMRkByxEMDXG8eOd2gjdkhciMaFyJpkZi4H5AIlaHOeYcLbfIipBKlZXIHlOQCIFDjpdQqrgBsmXxcLjenysul7HCSXS6ZtZPH41Ix4ZxTXFiyk7u/8ZtKkeXcD8v+BWr/1aZ/ZNg9rV/2sTG1QdsO6/XTjmMf0fO3GB/6TPQVuXRDkrOvKoZ6+7MXqawjzwlTuwAAAAAASUVORK5CYII=&logoColor=%23500000&color=%23500000
[tamu-url]: https://www.tamu.edu/index.html
[python-shield]: https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff&style=for-the-badge
[python-url]: https://www.python.org/
[numpy-shield]: https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=fff&style=for-the-badge
[numpy-url]: https://numpy.org/
[opencv-shield]: https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=fff&style=for-the-badge
[opencv-url]: https://opencv.org/
[tkinter-shield]: https://img.shields.io/badge/tkinter-test?style=for-the-badge&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAMAAAAoLQ9TAAAAkFBMVEX%2F%2F%2F%2Fr8viQuNddlcFDgrRBf7FckLqbutN3p86mxd1xocc%2Ffa49eao6dqaJq8hqm8I4c6NWh6%2BuyuBQgKjy9%2FtGhrgxapn%2F76D%2F6HP%2F7ZT%2F%2FfOZvtv%2F5Gf%2F8LB%2BpcT%2F6YD%2F4F7%2F43lolLmVscn%2F4mL%2F3VSyx83%2F3FFpl7z%2F2Eb%2F3mT%2F64b%2F1D3%2F6Zr%2F4HD%2F5YUzdCwjAAAAo0lEQVR4ATyMAxLAQBAEN7ZtW%2F%2F%2FXfYu6OIQCAzL8YIowY%2BsqIKmG%2BZvcKyF2nZ%2Bw1UkybBtjwpfDgJe0FGHXhQnKWREazpqNPK8AOvXYVnldQNUey3SFX09DBCgHosEifthmCbgNH2O4jjOMZ6WZQVJN8otzvOa6v0ARp2lCuOqac7zbFIgVFhHfcFHg2%2FLedS%2FkZD1edxDqGDQVdDRUdUFMwHaYxIywvjZBgAAAABJRU5ErkJggg%3D%3D&logoColor=fafafa&color=%2390ee90
[tkinter-url]: https://docs.python.org/3/library/tkinter.html

<!-- VIDEO LINKS -->
[project-demo-thumbnail]: https://img.youtube.com/vi/3in7w4iwCZw/0.jpg
[project-demo-link]: https://www.youtube.com/watch?v=3in7w4iwCZw

<!-- MISC LINKS -->
[hexin-hu-linkedin-url]: https://www.linkedin.com/in/hexin-hu/
[ethan-huynh-linkedin-url]: https://www.linkedin.com/in/ethan-q-huynh/
[uchenna-akahara-linkedin-url]: https://www.linkedin.com/in/uchenna-akahara-3b8b06199/
[michael-moore-linkedin-url]: https://www.linkedin.com/in/michael-moore-3a111a22/
[flashing-video-url]: https://www.youtube.com/watch?v=jtRFeRFLniY
[shaking-video-url]: https://www.youtube.com/watch?v=GKd2KpGkFJ4
[shutterstock-url]: https://www.shutterstock.com/unlimited/?pl=PPC_GOO_US_BD-750091627634&cr=bc&kw=shutterstock&ds_eid=6521098840&utm_source=GOOGLE&utm_campaign=CO%3DUS_LG%3DEN_BU%3DIMG_AD%3DBRAND_TS%3Dlggeneric_RG%3DAMER_AB%3DACQ_CH%3DSEM_OG%3DCONV_PB%3DGoogle&ds_cid=311173745&ds_ag=FF%3DBrand-Shutterstock-Exact_AU%3DProspecting&ds_agid=21892275545&utm_term=&utm_medium=cpc&gclsrc=aw.ds&gad_source=1&gad_campaignid=311173745&gbraid=0AAAAAD9FeHBBJ9EWMYdNvVMqPXzXqmNZ7&gclid=CjwKCAjw2rrQBhBuEiwAarLWHWlInW7krScCqdLeZ0KOnVqeoZe12PbrxDkP2vleETDXJ5oWzOUL1hoCRSQQAvD_BwE&dd_referrer=https%3A%2F%2Fwww.google.com%2F
[readme-template-url]: https://github.com/othneildrew/Best-README-Template
[shields-url]: https://shields.io
