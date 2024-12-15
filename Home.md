# Python: plotly, dash, vizro, in a nutshell

* [**Plotly**.py](https://plotly.com/python/) for *interactive charts*, wrapper around plotly.js (build on D3.js, WebGL)
* [**Dash**](https://dash.plotly.com/) a *low code web application framework* (abstraction around HTML, CSS, and JavaScript (React))
* [**Vizro**](https://vizro.readthedocs.io/en/stable/) a *high-level framework* built on top of Dash

## running apps without installing and deployment

### run example apps on HEROKU

* <https://dash-example-index.herokuapp.com/builtin-colorscales>

### run apps in browser using WebAssembly

NB: First time loading takes several seconds.  

* <https://wasmdash.vercel.app>  
* <https://py.cafe/vizro-official/vizro-iris-analysis>

### extra for developers: JavaScript example (react-plotly.js)

* <https://codepen.io/rsreusser/pen/qPgwwJ?editors=1010>
* <https://plotly.com/javascript/plotly-fundamentals/>

## **Dash** material

* [Dash in 20 Minutes](https://dash.plotly.com/tutorial)

### online course (6 sessions)

* Covering: Layout, callbacks, interactive plots, and more.
* <https://maven.com/plotly/web-apps>
* lectures published on youtube [Building Data Apps in Python - Plotly Dash](https://www.youtube.com/playlist?list=PLYD54mj9I2JevdabetHsJ3RLCeMyBNKYV)
* fast track: session 2/3/4

### some dash components

* [dash.html](https://dash.plotly.com/dash-html-components)
* [dash.dcc](https://dash.plotly.com/dash-core-components) (*interactive components* using JavaScript, HTML, and CSS through React.js)
* [Dash bootstrap](https://github.com/facultyai/dash-bootstrap-components) (layout styling)
* [Dash Mantine](https://www.dash-mantine-components.com/) (grid layout structure)
* [Dash AG Grid](https://dash.plotly.com/dash-ag-grid/) (data grid)  

## **plotly**

* [plotly.express](https://plotly.com/python-api-reference/plotly.express.html) *high-level interface* for data visualizations.
* [plotly.graph_objects](https://plotly.com/python-api-reference/plotly.graph_objects.html): *low-level interface* to figures, traces and layout
* [plotly visual themes](<https://plotly.com/python/templates/>)

## dataframes: pandas, polars, etc

* <https://plotly.com/blog/polars-to-build-fast-dash-apps-for-large-datasets/>

## **vizro** a **high-level** framework built on top of Dash

* *Configuration approach with in-built best practices*, and the potential for customization and scalability through Dash.
* <https://vizro.readthedocs.io/en/stable/pages/explanation/faq/#why-should-i-use-vizro>
* example app: <https://py.cafe/vizro-official/vizro-iris-analysis>
