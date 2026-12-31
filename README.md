# Yiding Wang · Electrical engineering & AI

I build **Python and MATLAB labs** for teaching power engineering. My work focuses on power quality, renewable energy and load modelling. I hold an MEng in Power from the University of Sydney.

我把电气工程问题做成可以运行的课堂实验。从一段电流波形出发，读懂谐波、计算畸变率，再回到电路验证。

[Engineering portfolio](https://aimerrhythme.github.io/Yiding.github.io/) · [English quick start](https://github.com/Aimerrhythme/ee-lab-toolkit/blob/main/README.en.md) · [中文工具目录](https://github.com/Aimerrhythme/ee-lab-toolkit#tool-index) · [LinkedIn](https://www.linkedin.com/in/yiding-wang-/) · [X](https://x.com/aimerrhyrhm)

## Start with a waveform

**Which harmonic matters most?** In this synthetic 50 Hz sample, removing the fifth harmonic mathematically takes current THD from **24.72% to 14.46%** over orders 2–7. Try it in your browser, then download the notebook with your settings. [中文免登录实验](https://aimerrhythme.github.io/Yiding.github.io/labs/?lang=zh#harmonics)

[![Two cycles of current and the relative harmonic amplitudes. The fifth harmonic is largest.](https://raw.githubusercontent.com/Aimerrhythme/ee-lab-toolkit/467e163b30ca32f9babcaaa27d6f5ebbc90865d3/docs/results/harmonics.png)](https://github.com/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/01-harmonics.ipynb)

| Experiment · 实验 | Run online | Results & code |
| --- | --- | --- |
| Current harmonics · 电流谐波 | [Try now](https://aimerrhythme.github.io/Yiding.github.io/labs/#harmonics) · [Colab](https://colab.research.google.com/github/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/01-harmonics.ipynb) | [Notebook](https://github.com/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/01-harmonics.ipynb) · [Python / MATLAB](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/fft-thd) |
| Solar energy under clouds · 光伏日发电量 | [Try now](https://aimerrhythme.github.io/Yiding.github.io/labs/#solar) · [Colab](https://colab.research.google.com/github/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/02-solar.ipynb) | [Notebook](https://github.com/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/02-solar.ipynb) · [Python / MATLAB](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/pv-daily-features) |
| Daily demand · 负荷曲线拟合 | [Try now](https://aimerrhythme.github.io/Yiding.github.io/labs/#load) · [Colab](https://colab.research.google.com/github/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/03-load-fit.ipynb) | [Notebook](https://github.com/Aimerrhythme/ee-lab-toolkit/blob/main/notebooks/03-load-fit.ipynb) · [Python / MATLAB](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/load-curve-dnn-fit) |

## Selected work · 项目导航

| Project | A good place to start |
| --- | --- |
| [EE Lab Toolkit](https://github.com/Aimerrhythme/ee-lab-toolkit) | Run the same experiment in Python and MATLAB. [See the test runs](https://github.com/Aimerrhythme/ee-lab-toolkit/actions/workflows/ci.yml). |
| [Simulation case cards](https://github.com/Aimerrhythme/ee-sim-case-cards) | Compare PI and resonant control in a [grid-tie inverter](https://github.com/Aimerrhythme/ee-sim-case-cards/tree/main/cases/grid-tie-inverter-pr). |
| [EE × AI teaching briefs](https://github.com/Aimerrhythme/ee-ai-teaching-briefs) | Explore [core loss modelling](https://github.com/Aimerrhythme/ee-ai-teaching-briefs/tree/main/works/2026-12-31-magnet-core-loss-ml) and the limits of a physical baseline. |
| [Open data samples](https://github.com/Aimerrhythme/ee-open-data-samples) | Inspect the CSVs, units, generators and assumptions behind the labs. |
| [Teaching figures](https://github.com/Aimerrhythme/ee-teaching-figures) | Find editable SVGs of rectifiers, converters and control loops. |
| [Power & IoT portfolio](https://aimerrhythme.github.io/Yiding.github.io/) | Explore engineering projects, education and experience. |

[Formula sheets](https://github.com/Aimerrhythme/ee-cheatsheets) · [Reading notes](https://github.com/Aimerrhythme/ee-ai-reading-notes) · [Suggest a lab](https://github.com/Aimerrhythme/ee-lab-toolkit/issues/new?template=tool_request.md)

<details>
<summary>Tools and teaching scope · 工具与教学范围</summary>

Python · MATLAB · Simulink · C · Vivado · PSS/E · GitHub Actions

These materials support vocational and undergraduate engineering classes. The sample data are synthetic. Students should design their own experiments, check assumptions and write their own reports.

</details>

<details>
<summary>Community chess · 互动棋盘</summary>

### ♟️ Community chess · 互动棋盘

Click a move link → Submit new issue. One move per person; anyone can play the next turn. Engine: [marcizhu/readme-chess](https://github.com/marcizhu/readme-chess) (MIT). Owner restart: issue title `Chess: Start new game`.

It's <!-- BEGIN TURN -->black<!-- END TURN --> to move.

<!-- BEGIN CHESS BOARD -->
|   | H | G | F | E | D | C | B | A |   |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **1** | <img src="img/white/rook.svg" width=50px> | <img src="img/white/knight.svg" width=50px> | <img src="img/white/bishop.svg" width=50px> | <img src="img/white/king.svg" width=50px> | <img src="img/white/queen.svg" width=50px> | <img src="img/white/bishop.svg" width=50px> | <img src="img/white/knight.svg" width=50px> | <img src="img/white/rook.svg" width=50px> | **1** |
| **2** | <img src="img/white/pawn.svg" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/white/pawn.svg" width=50px> | **2** |
| **3** | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | **3** |
| **4** | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/white/pawn.svg" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | **4** |
| **5** | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | **5** |
| **6** | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | <img src="img/blank.png" width=50px> | **6** |
| **7** | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | <img src="img/black/pawn.svg" width=50px> | **7** |
| **8** | <img src="img/black/rook.svg" width=50px> | <img src="img/black/knight.svg" width=50px> | <img src="img/black/bishop.svg" width=50px> | <img src="img/black/king.svg" width=50px> | <img src="img/black/queen.svg" width=50px> | <img src="img/black/bishop.svg" width=50px> | <img src="img/black/knight.svg" width=50px> | <img src="img/black/rook.svg" width=50px> | **8** |
|   | **H** | **G** | **F** | **E** | **D** | **C** | **B** | **A** |   |
<!-- END CHESS BOARD -->

**Legal moves**

<!-- BEGIN MOVES LIST -->
|  FROM  | TO (Just click a link!) |
| :----: | :---------------------- |
| **A7** | [A5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+A7+to+A5), [A6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+A7+to+A6) |
| **B7** | [B5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+B7+to+B5), [B6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+B7+to+B6) |
| **B8** | [A6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+B8+to+A6), [C6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+B8+to+C6) |
| **C7** | [C5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+C7+to+C5), [C6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+C7+to+C6) |
| **D7** | [D5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+D7+to+D5), [D6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+D7+to+D6) |
| **E7** | [E5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+E7+to+E5), [E6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+E7+to+E6) |
| **F7** | [F5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+F7+to+F5), [F6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+F7+to+F6) |
| **G7** | [G5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+G7+to+G5), [G6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+G7+to+G6) |
| **G8** | [F6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+G8+to+F6), [H6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+G8+to+H6) |
| **H7** | [H5](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+H7+to+H5), [H6](https://github.com/Aimerrhythme/Aimerrhythme/issues/new?body=Please+do+not+change+the+title.+Just+click+%22Submit+new+issue%22.+You+don%27t+need+to+do+anything+else+%3AD&title=Chess%3A+Move+H7+to+H6) |
<!-- END MOVES LIST -->

<details>
<summary>Last moves</summary>

<!-- BEGIN LAST MOVES -->

| Move | Author |
| :--: | :----- |
| `E2` to `E4` | [ @cursor[bot]](https://github.com/cursor[bot]) |
| `Start game` | [ @Aimerrhythme](https://github.com/Aimerrhythme) |

<!-- END LAST MOVES -->

</details>

<details>
<summary>Top movers</summary>

<!-- BEGIN TOP MOVES -->

| Total moves |  User  |
| :---------: | :----- |
| 1 | [@cursor[bot]](https://github.com/cursor[bot]) |

<!-- END TOP MOVES -->

</details>

</details>

<details>
<summary>Activity & extras · 活动与互动</summary>

### GitHub activity

<table>
<tr>
<td valign="top">

<img height="150" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Aimerrhythme&show_icons=true&theme=tokyonight&hide_border=true&hide_title=true" />

</td>
<td valign="top">

<img height="150" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aimerrhythme&layout=compact&theme=tokyonight&hide_border=true&hide_title=true&langs_count=6" />

</td>
</tr>
</table>

<img alt="GitHub streak" src="https://streak-stats.demolab.com?user=Aimerrhythme&theme=tokyonight&hide_border=true" />

<img alt="GitHub trophies" src="https://github-profile-trophy.vercel.app/?username=Aimerrhythme&theme=tokyonight&no-frame=true&no-bg=true&margin-w=4&column=6&row=1" />

![visitors](https://komarev.com/ghpvc/?username=Aimerrhythme&style=flat-square&color=58A6FF&label=visitors)

### Fun

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dist/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="dist/github-contribution-grid-snake.svg" />
  <img alt="Contribution snake" src="dist/github-contribution-grid-snake.svg" width="720" />
</picture>

<details>
<summary>Space shooter</summary>

<img width="420" alt="Space shooter" src="./Aimerrhythme-space-shooter.gif" />

</details>

</details>
