## Data Visualization
Data visualizations help look at the data in a form that's easier to understand. After all, it's much easier to process thousands of data points visually as opposed to written in a spreadsheet. A visualization can aid in understanding the underlying structure of a dataset, explore the relationships among variables, identify patterns, the list goes on...

### Data Visualization with Python
Not only are visualizations used during [EDA](https://github.com/hackforla/data-science/wiki/Intro-to-Data-Analysis-With-Python#exploratory-data-analysis-eda) to explore and understand the data, but also continuously throughout the data analysis process. At the end, they're also a nice way to convey results and concepts.

Please note that Python has many visualization libraries that aren’t explained here. Some of which are:
* [Bokeh](https://docs.bokeh.org/en/latest/#): Interactive, web-ready plots that can be output as JSON objects, HTML documents, or interactive web applications.
* [Plotly](https://plotly.com/): Open-source graphing library for web-based data visualizations (built on top of the Plotly JavaScript library).
* [ggplot](https://yhat.github.io/ggpy/): Based on [R's ggplot2](https://ggplot2.tidyverse.org/).
* [Geoplotlib](https://github.com/andrea-cuttone/geoplotlib): Useful for visualizing geographical data and making maps.

#### Prerequisites
For the [Pandas](https://github.com/hackforla/data-science/wiki/Data-Visualization#Pandas), [Seaborn](https://github.com/hackforla/data-science/wiki/Data-Visualization#Seaborn), and [Matplotlib](https://github.com/hackforla/data-science/wiki/Data-Visualization#Matplotlib) sections of this tutorial, a basic understanding of working in [Python](https://www.python.org/) is needed.

### Data Visualization with GUI tools
It is possible to do data analysis without python, and sometimes you will want to use python scripts for gathering data but another option for visualizing it.
* Looker (formerly Google Data Studio).  This [Full GDS tutorial compilation](https://www.youtube.com/watch?v=dsAVSsdYC10) is a good crash course 


***

## Pandas
[Pandas](https://pandas.pydata.org/) is the workhorse of Python data analysis. Its dataframe data structure makes available a huge variety of tools. In addition, Pandas is supported by a great variety of packages in Python for specialized data analysis and machine learning, including data visualizations. Pandas itself is also capable of creating basic plots. One advantage of using Pandas for visualizations is chaining data analysis functions and plotting functions.

* [Official Pandas Visualization](https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html): Up to date tutorial demonstration of visualizations using Pandas.
* [Guide on Data Visualization with Pandas](https://towardsdatascience.com/data-visualization-with-pandas-1571bbc541c8): Walkthrough of a Pandas data visualization using a Kaggle dataset, with code and plot images as well as explanations of the graphs.
* [Daniel Chen Pandas Tutorial](https://www.youtube.com/watch?v=5rNu16O3YNE): Good in-depth video walkthrough showing a full data analysis with explanations.

## Matplotlib
[Matplotlib] (https://matplotlib.org/) is a common visualization library used in Python for static, animated, and interactive visualizations. The library is built upon the structures of [Pandas](https://pandas.pydata.org/) and [NumPy](https://numpy.org/), and it’s highly customizable. The `pyplot` module of Matplotlib resembles MATLAB plotting commands, so MATLAB users can find this library easier to use.

* [Official Matplotlib Tutorial](https://matplotlib.org/stable/tutorials/index.html): Contains best practices and tutorials covering basic to more advanced Matplotlib visualizations.
* [J.R. Johansson’s Matplotlib Guide](https://nbviewer.org/github/jrjohansson/scientific-python-lectures/blob/master/Lecture-4-Matplotlib.ipynb): IPython notebook detailing some of the capabilities of Matplotlib’s 2D and 3D visualizations, along with code.
 * [Corey Schafer Matplotlib Tutorials](https://www.youtube.com/watch?v=UO98lJQ3QGI&list=PL-osiE80TeTvipOqomVEeZ1HRrcEvtZB_&index=1): Beginner friendly video tutorials on some Matplotlib plotting.
* [Derek Banas Matplotlib Video Tutorial]: Video showing how to work with Matplotlib, from simple plotting to more advanced ones like 3D plotting, timeseries, etc.

![Example of Matplotlib's Subplots with Two Contour Plots](https://matplotlib.org/stable/_images/sphx_glr_irregulardatagrid_001.png)

[Source: Matplotlib](https://matplotlib.org/stable/_images/sphx_glr_irregulardatagrid_001.png)

## Seaborn
[Seaborn](https://seaborn.pydata.org/) is another powerful Python visualization library that's built on top of [Matplotlib](https://matplotlib.org/). It extends the library to create more attractive graphics, mostly used for statistical plotting. Seaborn uses fewer syntax and provides many default themes for its visualizations.

* [Official User Guide and Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html): Well maintained tutorial focused on exploring the capabilities of Seaborn.
* [Elite Data Science Tutorial on Seaborn](https://elitedatascience.com/python-seaborn-tutorial#step-2): Tutorial guide with sample code and dataset, including images of the visualizations, with a general overview on what graph visualizations are useful for which purposes.
* [Derek Banas Seaborn Video Tutorial](https://www.youtube.com/watch?v=6GUZXDef2U0): Recent video tutorial showing Seaborn’s different capabilities.

![Example of Seaborn's violin plot](https://seaborn.pydata.org/_images/grouped_violinplots.png)

[Source: Seaborn](https://seaborn.pydata.org/examples/grouped_violinplots.html)

## Tableau
[Tableau](https://www.tableau.com/) is a separate data visualization software tool/platform that makes it easy for anyone to organize data and create interactive visualizations. Programming is not required since Tableau offers drag-and-drop functionalities to build their charts and dashboards. However, users can still use Python and R to enhance the visualizations and build models. 

Tableau offers different products, from data prep and management to creating and sharing data visualizations. It's mainly used for businesses in business intelligence and analytics, but there are free versions that individuals can experiment with. *Students can get a free 1-year license using their .edu email following this [link](https://www.tableau.com/academic/students), or download the public version [here](https://public.tableau.com/en-us/s/)*. Tableau also offers different tutorials and resources.

* [Official Tableau](https://www.tableau.com/resources): Official resources provided by Tableau, including free training videos on how to use Tableau, articles on general data visualization best practices, and examples of dashboards created using Tableau.

![Static View of a Tableau Interactive Dashboard created by Ryan Sleeper](https://user-images.githubusercontent.com/59320489/152449746-179cd368-74ed-45a7-9a61-0a52385b58d8.png)

[Source: Tableau](https://public.tableau.com/views/VGContest_SuperSampleSuperstore_RyanSleeper/SuperDescriptive?:embed=y&:embed_code_version=3&:loadOrderID=1&:display_count=y&:origin=viz_share_link)

---
### Issues used in the creation of this page
(Some of these issues may be closed or open/in progress.)
- [#144](https://github.com/hackforla/data-science/issues/144)

### Contributors
- Stephanie Cho
- Willa Mannering