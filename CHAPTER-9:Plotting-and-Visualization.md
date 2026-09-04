# CHAPTER 9:Plotting and Visualization

---

## 9.1 A Brief matplotlib API Primer

- After running %matplotlib notebook in Jupyter (or simply %matplotlib in IPy
thon), we can try creating a simple plot.While libraries like seaborn and pandas’s built-in plotting functions will deal with
many of the mundane details of making plots, should you wish to customize them
beyond the function options provided, you will need to learn a bit about the matplot
lib API.

- [[Figures and Subplots]]

- Plots in matplotlib reside within a Figure object. You can create a new figure with
plt.figure:

- [[Colors, Markers, and Line Styles]]

- matplotlib's line plot function accepts arrays of x and y coordinates and optional
color styling options. 