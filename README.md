# CUMCM 2025 A - Smoke Screen Optimization with DE and GA

![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-008080?style=flat-square)
![CUMCM](https://img.shields.io/badge/CUMCM-2025%20A%E9%A2%98-1f6feb?style=flat-square)
![Optimization](https://img.shields.io/badge/Topic-Optimization-2ea44f?style=flat-square)
![DE](https://img.shields.io/badge/Algorithm-DE-orange?style=flat-square)
![GA](https://img.shields.io/badge/Algorithm-GA-d97706?style=flat-square)
![PSO](https://img.shields.io/badge/Algorithm-PSO-7c3aed?style=flat-square)
![Status](https://img.shields.io/badge/Status-Archived-success?style=flat-square)

这是我参加 2025 年全国大学生数学建模竞赛 A 题时完成的 LaTeX 论文项目整理版。项目围绕“无人机投放烟幕弹对来袭导弹进行遮蔽干扰”的建模问题，构建了运动学与几何遮蔽判定模型，并结合差分进化算法（DE）、遗传算法（GA）和粒子群算法（PSO）进行优化分析。

最终论文题目为：[基于DE算法和GA算法的最优烟幕弹遮蔽时间分析](./基于DE算法和GA算法的最优烟幕弹遮蔽时间分析.pdf)

## 项目亮点

- 基于题目物理约束建立三维运动学模型与遮蔽判定模型
- 对问题二进行了 DE、GA、PSO 三种启发式算法横向对比
- 对多烟幕弹、多无人机、多导弹场景进行了分层优化建模
- 保留了比赛论文源码、参考文献和核心可视化结果，适合归档与展示

## 结果概览

- 问题一：固定参数下有效遮蔽时长约为 `1.38s`
- 问题二：单弹优化下，DE / GA / PSO 最优遮蔽时长分别约为 `4.75s / 4.76s / 4.70s`
- 问题三：三枚烟幕弹协同优化后，最优遮蔽时长约为 `8.24s`
- 问题四：三机协同场景下，DE 与 GA+DE 混合优化结果分别约为 `14.8s / 15.5s`
- 问题五：多机多弹多导弹场景下，最优遮蔽时长约为 `20.5s`

## 仓库结构

- `main.tex`：论文主源码
- `figures/`：论文中使用的图片与结果可视化
- `book.bib`：参考文献条目
- `cumcmthesis.cls`：数模论文模板类文件
- `基于DE算法和GA算法的最优烟幕弹遮蔽时间分析.pdf`：最终提交版论文

## 可视化展示

### 项目流程

<p align="center">
  <img src="./figures/问题分析.png" alt="问题分析图" width="80%">
</p>

### 建模示意

<p align="center">
  <img src="./figures/A题问题1.png" alt="问题一模型示意图" width="80%">
</p>

### 问题二：单弹场景下的算法表现

<p align="center">
  <img src="./figures/问题二DE收敛图.png" alt="问题二 DE 收敛图" width="30%">
  <img src="./figures/问题二GA收敛图.png" alt="问题二 GA 收敛图" width="30%">
  <img src="./figures/问题二PSO收敛图.png" alt="问题二 PSO 收敛图" width="30%">
</p>

<p align="center">
  <img src="./figures/问题二差分进化.png" alt="问题二差分进化多线图" width="46%">
  <img src="./figures/问题二对比图.png" alt="问题二对比图" width="46%">
</p>

<p align="center">
  <img src="./figures/问题二龙卷风图.png" alt="问题二龙卷风图" width="30%">
  <img src="./figures/GA飓风图.png" alt="GA 飓风图" width="30%">
  <img src="./figures/PSO飓风图.png" alt="PSO 飓风图" width="30%">
</p>

### 问题三至问题五：复杂场景下的优化结果

<p align="center">
  <img src="./figures/问题三收敛图.png" alt="问题三收敛图" width="30%">
  <img src="./figures/问题四结果分析图.png" alt="问题四结果分析图" width="30%">
  <img src="./figures/问题五结果分析图.png" alt="问题五结果分析图" width="30%">
</p>

## 本地编译

推荐使用 `XeLaTeX + BibTeX`：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

## 说明

- 这个仓库当前以论文展示与源码归档为主
- 论文附录中包含部分代码展示，但原始 Python 脚本与 Excel 结果文件未保留在当前备份中
- 项目已移除大部分模板示例文件与编译缓存，更适合直接公开到 GitHub
