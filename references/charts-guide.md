# Charts Guide for Doc Publisher

## Standard Pattern: matplotlib → Image File → Document

Every chart follows the same three-step pattern:

```python
import matplotlib
matplotlib.use('Agg')  # Non-interactive backend — always use this
import matplotlib.pyplot as plt

# 1. Create the figure
fig, ax = plt.subplots(figsize=(6, 4))
ax.bar(['A', 'B', 'C'], [10, 20, 15])
ax.set_xlabel('Category')
ax.set_ylabel('Value')
ax.set_title('Example Chart')

# 2. Save to file
plt.tight_layout()
plt.savefig('figures/chart.pdf', dpi=300, bbox_inches='tight')  # PDF for LaTeX
plt.savefig('figures/chart.png', dpi=300, bbox_inches='tight')  # PNG for DOCX/HTML
plt.close()
```

## Publication-Quality Style

```python
plt.style.use('seaborn-v0_8-paper')
plt.rcParams.update({
    'font.size': 10,
    'axes.labelsize': 11,
    'axes.titlesize': 12,
    'xtick.labelsize': 9,
    'ytick.labelsize': 9,
    'legend.fontsize': 9,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
})
```

## Colorblind-Friendly Palette

```python
COLORS = ['#0072B2', '#D55E00', '#009E73', '#CC79A7', '#F0E442', '#56B4E9']
# Blue, Orange, Green, Pink, Yellow, Light Blue (Wong palette)
```

## Chart Types for Academic Papers

### Bar Chart (comparison)
```python
fig, ax = plt.subplots(figsize=(6, 4))
bars = ax.bar(labels, values, color=COLORS[:len(labels)], edgecolor='black', linewidth=0.5)
ax.bar_label(bars, fmt='%.1f%%', padding=3, fontsize=8)
```

### Line Chart (trends, trajectories)
```python
fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(x, y, marker='o', linewidth=2, markersize=6, color=COLORS[0])
ax.fill_between(x, y_lower, y_upper, alpha=0.2, color=COLORS[0])
```

### Heatmap (correlation matrices, JCF)
```python
import numpy as np
fig, ax = plt.subplots(figsize=(6, 5))
im = ax.imshow(matrix, cmap='RdYlGn_r', vmin=0, vmax=1)
plt.colorbar(im)
for i in range(n):
    for j in range(n):
        ax.text(j, i, f'{matrix[i,j]:.3f}', ha='center', va='center', fontsize=8)
```

### Scatter Plot (Pareto frontier, cost-quality)
```python
fig, ax = plt.subplots(figsize=(6, 4))
ax.scatter(costs, qualities, s=100, c=COLORS[:n], edgecolors='black', linewidth=0.5, zorder=5)
for i, name in enumerate(labels):
    ax.annotate(name, (costs[i], qualities[i]), textcoords="offset points",
                xytext=(5, 5), fontsize=8)
```

## Including Charts in Documents

### LaTeX
```latex
\begin{figure}[H]
\centering
\includegraphics[width=\columnwidth]{figures/chart.pdf}
\caption{Description of what the chart shows.}
\label{fig:chart}
\end{figure}
```

### DOCX (python-docx)
```python
from docx.shared import Inches
doc.add_picture('figures/chart.png', width=Inches(5.5))
doc.add_paragraph('Figure 1: Description.', style='Caption')
```

### HTML (WeasyPrint)
```html
<figure>
  <img src="figures/chart.png" style="width: 100%; max-width: 600px;">
  <figcaption>Figure 1: Description.</figcaption>
</figure>
```
