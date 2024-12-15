# python: plotly, dash, vizro, in a nutshell
* **plotly**.py for interactive charts, "identical" to plotly.js (build on D3.js, WebGL)
* **dash** a low code web application framework (abstraction around HTML, CSS, and JavaScript (react))
* **vizro** a high-level framework built on top of Dash

## running apps without installing and deployment
### run example apps on HEROKU
* https://dash-example-index.herokuapp.com/builtin-colorscales

### run apps in browser using WebAssembly
NB: First time loading takes several seconds.  
* https://wasmdash.vercel.app  
* https://py.cafe/vizro-official/vizro-iris-analysis

### extra for developers: JavaScript example (react-plotly.js)
 * https://codepen.io/rsreusser/pen/qPgwwJ?editors=1010
 * https://plotly.com/javascript/plotly-fundamentals/

## **dash** material
* [Dash in 20 Minutes](https://dash.plotly.com/tutorial)

### Course: [Building Data Apps in Python - Plotly Dash](https://www.youtube.com/playlist?list=PLYD54mj9I2JevdabetHsJ3RLCeMyBNKY
* Covering: Layout, callbacks, interctive plots, and more. 

### some dash components
* [dash.html](https://dash.plotly.com/dash-html-components)
* [dash.dcc](https://dash.plotly.com/dash-core-components) (**interactive components** using JavaScript, HTML, and CSS through React.js)
* [Dash bootstrap](https://github.com/facultyai/dash-bootstrap-components)(layout styling)
* [Dash Mantine](https://www.dash-mantine-components.com/)(grid layout structure)
* [Dash AG Grid](https://dash.plotly.com/dash-ag-grid/)(data grid)  

## **plotly**
* [plotly.express](https://plotly.com/python-api-reference/plotly.express.html) *high-level interface* for data visualizationes. 
* [plotly.graph_objects](https://plotly.com/python-api-reference/plotly.graph_objects.html): *low-level interface* to figures, traces and layout 
* [plotly visual themes/templates](<https://plotly.com/python/templates/>) 

## dataframes: pandas, polars, etc.
* <https://plotly.com/blog/polars-to-build-fast-dash-apps-for-large-datasets/>

## **vizro** a **high-level** framework built on top of Dash
* Configuration approach with in-built best practices, and the potential for customization and scalability through Dash.
* https://vizro.readthedocs.io/en/stable/pages/explanation/faq/#why-should-i-use-vizro
* example app: https://py.cafe/vizro-official/vizro-iris-analysis
