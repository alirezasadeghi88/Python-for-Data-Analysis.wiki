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

- [[Ticks, Labels, and Legends]]

- Most kinds of plot decorations can be accessed through methods on matplotlib axes
objects. This includes methods like xlim, xticks, and xticklabels. These control the
plot range, tick locations, and tick labels, respectively. They can be used in two ways:
•

• Called with no arguments returns the current parameter value (e.g., ax.xlim()
returns the current x-axis plotting range)
•

• Called with parameters sets the parameter value (e.g., ax.xlim([0, 10]) sets the
x-axis range to 0 to 10)

- [[Annotations and Drawing on a Subplot]]

- In addition to the standard plot types, you may wish to draw your own plot annota
tions, which could consist of text, arrows, or other shapes. You can add annotations
and text using the text, arrow, and annotate functions. text draws text at given
coordinates (x, y) on the plot with optional custom styling

- [[Saving Plots to File]]
- You can save the active figure to file using the figure object’s savefig instance
method.

- [[matplotlib Configuration]]

- matplotlib comes configured with color schemes and defaults that are geared primar
ily toward preparing figures for publication. Fortunately, nearly all of the default
behavior can be customized via global parameters governing figure size, subplot
spacing, colors, font sizes, grid styles, and so on. One way to modify the configuration
programmatically from Python is to use the rc method

---

## 9.2 Plotting with pandas and seaborn

- [[Line Plots]]

- Series and DataFrame have a plot attribute for making some basic plot types. By
default, plot() makes line plots 

- [[Bar Plots]]

The plot.bar() and plot.barh() make vertical and horizontal bar plots, respec
tively. In this case, the Series or DataFrame index will be used as the x (bar) or y
(barh) ticks

- [[Scatter or Point Plots]]

- Point plots or scatter plots can be a useful way of examining the relationship between
two one-dimensional data series.

- [[Facet Grids and Categorical Data]]

- What about datasets where we have additional grouping dimensions? One way to
visualize data with many categorical variables is to use a facet grid, which is a two
dimensional layout of plots where the data is split across the plots on each axis based
on the distinct values of a certain variable. seaborn has a useful built-in function cat
plot that simplifies making many kinds of faceted plots split by categorical variables