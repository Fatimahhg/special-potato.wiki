<img width="940" alt="IMG_6161" src="https://github.com/Fatimahhg/special-potato/assets/160557198/1dfc1cec-b9da-43b2-8138-39cb77820889">
SpaceX Falcon 9 First Stage Landing Prediction
Assignment: Exploring and Preparing Data
Estimated time needed: 70 minutes

In this assignment, we will predict if the Falcon 9 first stage will land successfully. SpaceX advertises Falcon 9 rocket launches on its website with a cost of 62 million dollars; other providers cost upward of 165 million dollars each, much of the savings is due to the fact that SpaceX can reuse the first stage.

In this lab, you will perform Exploratory Data Analysis and Feature Engineering.

Falcon 9 first stage will land successfully
![IMG_6159](https://github.com/Fatimahhg/special-potato/assets/160557198/77e0c563-ab99-4220-b094-4f9142fb0014)

<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;">Several examples of an unsuccessful landing are shown here:</p></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;"><img data-canonical-src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/api/Images/crash.gif" alt="" src="https://camo.githubusercontent.com/d331332817a623ab6120fbf49384161854d1e634dcf784426d922747470b468b/68747470733a2f2f63662d636f75727365732d646174612e73332e75732e636c6f75642d6f626a6563742d73746f726167652e617070646f6d61696e2e636c6f75642f49424d446576656c6f706572536b696c6c734e6574776f726b2d445330373031454e2d536b696c6c734e6574776f726b2f6170692f496d616765732f63726173682e676966" style="max-width: 100%; height: auto;"></p></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;">Most unsuccessful landings are planned. Space X performs a controlled landing in the oceans.</p></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h2 id="Objectives" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); font-size: var(--jp-content-font-size4);">Objectives</h2><p style="text-align: left; margin: 0px 0px 1em;">Perform exploratory Data Analysis and Feature Engineering using<span class="Apple-converted-space"> </span><code style="border: 0px; background-color: var(--jp-layout-color2); color: var(--jp-content-font-color1); font-family: var(--jp-code-font-family); font-size: inherit; line-height: var(--jp-code-line-height); padding: 1px 5px; white-space: pre-wrap;">Pandas</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code style="border: 0px; background-color: var(--jp-layout-color2); color: var(--jp-content-font-color1); font-family: var(--jp-code-font-family); font-size: inherit; line-height: var(--jp-code-line-height); padding: 1px 5px; white-space: pre-wrap;">Matplotlib</code></p><ul style="list-style: outside; margin-bottom: 0.5em; padding-left: 2em;"><li>Exploratory Data Analysis</li><li>Preparing Data Feature Engineering</li></ul></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><hr style="color: var(--jp-border-color2); background-color: var(--jp-border-color1); margin-top: 1em; margin-bottom: 0.5em;"></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h3 id="Import-Libraries-and-Define-Auxiliary-Functions" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); margin-bottom: calc(0.5 * var(--jp-content-heading-margin-bottom)); font-size: var(--jp-content-font-size3);">Import Libraries and Define Auxiliary Functions</h3></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;">We will import the following libraries the lab</p></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;"># pandas is a software library written for the Python programming language for data manipulation and analysis.</span>
<span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">pandas</span> <span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">as</span> <span class="nn">pd</span>
<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;">#NumPy is a library for the Python programming language, adding support for large, multi-dimensional arrays and matrices, along with a large collection of high-level mathematical functions to operate on these arrays</span>
<span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">numpy</span> <span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">as</span> <span class="nn">np</span>
<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;"># Matplotlib is a plotting library for python and pyplot gives us a MatLab like plotting framework. We will use this in our plotter function to plot data.</span>
<span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">matplotlib.pyplot</span> <span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">as</span> <span class="nn">plt</span>
<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;">#Seaborn is a Python data visualization library based on matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics</span>
<span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">seaborn</span> <span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">as</span> <span class="nn">sns</span>
</pre></div></div></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h2 id="Exploratory-Data-Analysis" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); margin-bottom: calc(0.5 * var(--jp-content-heading-margin-bottom)); font-size: var(--jp-content-font-size4);">Exploratory Data Analysis</h2></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;">First, let's read the SpaceX dataset into a Pandas dataframe and print its summary</p></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="n">df</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">=</span><span class="n">pd</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">read_csv</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">(</span><span class="s2" style="color: var(--jp-mirror-editor-string-color);">"https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/dataset_part_2.csv"</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">)</span>

<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;"># If you were unable to complete the previous lab correctly you can uncomment and load this csv</span>

<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;"># df = pd.read_csv('https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/api/dataset_part_2.csv')</span>

<span class="n">df</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">head</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">(</span><span class="mi" style="color: var(--jp-mirror-editor-number-color);">5</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">)</span>
</pre></div></div></div></div></div><div class="jp-Cell-outputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 5px 0px 0px; overflow: visible;"><div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1; min-height: var(--jp-cell-collapser-min-height);"></div><div class="jp-OutputArea jp-Cell-outputArea" style="overflow-y: auto; flex: 1 1 auto;"><div class="jp-OutputArea-child jp-OutputArea-executeResult" style="display: table; table-layout: fixed; width: 671px; overflow: hidden;"><div data-mime-type="text/html" class="jp-RenderedHTMLCommon jp-RenderedHTML jp-OutputArea-output jp-OutputArea-executeResult" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-row; width: 651px; height: auto; overflow: auto; -webkit-user-select: text; margin-left: var(--jp-notebook-padding);"><div class="colab-df-container" id="df-b8040691-3074-420d-8b12-3f83d0f69611" style="margin-bottom: 0.5em;"><div>
  | FlightNumber | Date | BoosterVersion | PayloadMass | Orbit | LaunchSite | Outcome | Flights | GridFins | Reused | Legs | LandingPad | Block | ReusedCount | Serial | Longitude | Latitude | Class
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 2010-06-04 | Falcon 9 | 6104.959412 | LEO | CCAFS SLC 40 | None None | 1 | False | False | False | NaN | 1.0 | 0 | B0003 | -80.577366 | 28.561857 | 0
2 | 2012-05-22 | Falcon 9 | 525.000000 | LEO | CCAFS SLC 40 | None None | 1 | False | False | False | NaN | 1.0 | 0 | B0005 | -80.577366 | 28.561857 | 0
3 | 2013-03-01 | Falcon 9 | 677.000000 | ISS | CCAFS SLC 40 | None None | 1 | False | False | False | NaN | 1.0 | 0 | B0007 | -80.577366 | 28.561857 | 0
4 | 2013-09-29 | Falcon 9 | 500.000000 | PO | VAFB SLC 4E | False Ocean | 1 | False | False | False | NaN | 1.0 | 0 | B1003 | -120.610829 | 34.632093 | 0
5 | 2013-12-03 | Falcon 9 | 3170.000000 | GTO | CCAFS SLC 40 | None None | 1 | False | False | False | NaN | 1.0 | 0 | B1004 | -80.577366 | 28.561857 | 0

</div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><p style="text-align: left; margin: 0px 0px 0.5em;">Copyright © 2020 IBM Corporation. All rights reserved.</p></div></div></div></div>Several examples of an unsuccessful landing are shown here:



Most unsuccessful landings are planned. Space X performs a controlled landing in the oceans.

Objectives

Perform exploratory Data Analysis and Feature Engineering using Pandas and Matplotlib

Exploratory Data Analysis
Preparing Data Feature Engineering
Import Libraries and Define Auxiliary Functions
We will import the following libraries the lab

# pandas is a software library written for the Python programming language for data manipulation and analysis.
import pandas as pd
#NumPy is a library for the Python programming language, adding support for large, multi-dimensional arrays and matrices, along with a large collection of high-level mathematical functions to operate on these arrays
import numpy as np
# Matplotlib is a plotting library for python and pyplot gives us a MatLab like plotting framework. We will use this in our plotter function to plot data.
import matplotlib.pyplot as plt
#Seaborn is a Python data visualization library based on matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics
import seaborn as sns
Exploratory Data Analysis
First, let's read the SpaceX dataset into a Pandas dataframe and print its summary

df=pd.read_csv("https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/dataset_part_2.csv")

# If you were unable to complete the previous lab correctly you can uncomment and load this csv

# df = pd.read_csv('https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/api/dataset_part_2.csv')

df.head(5)
FlightNumber	Date	BoosterVersion	PayloadMass	Orbit	LaunchSite	Outcome	Flights	GridFins	Reused	Legs	LandingPad	Block	ReusedCount	Serial	Longitude	Latitude	Class
0	1	2010-06-04	Falcon 9	6104.959412	LEO	CCAFS SLC 40	None None	1	False	False	False	NaN	1.0	0	B0003	-80.577366	28.561857	0
1	2	2012-05-22	Falcon 9	525.000000	LEO	CCAFS SLC 40	None None	1	False	False	False	NaN	1.0	0	B0005	-80.577366	28.561857	0
2	3	2013-03-01	Falcon 9	677.000000	ISS	CCAFS SLC 40	None None	1	False	False	False	NaN	1.0	0	B0007	-80.577366	28.561857	0
3	4	2013-09-29	Falcon 9	500.000000	PO	VAFB SLC 4E	False Ocean	1	False	False	False	NaN	1.0	0	B1003	-120.610829	34.632093	0
4	5	2013-12-03	Falcon 9	3170.000000	GTO	CCAFS SLC 40	None None	1	False	False	False	NaN	1.0	0	B1004	-80.577366	28.561857	0
First, let's try to see how the FlightNumber (indicating the continuous launch attempts.) and Payload variables would affect the launch outcome.

We can plot out the FlightNumber vs. PayloadMassand overlay the outcome of the launch. We see that as the flight number increases, the first stage is more likely to land successfully. The payload mass is also important; it seems the more massive the payload, the less likely the first stage will return.

sns.catplot(y="PayloadMass", x="FlightNumber", hue="Class", data=df, aspect = 5)
plt.xlabel("Flight Number",fontsize=20)
plt.ylabel("Pay load Mass (kg)",fontsize=20)
plt.show()

We see that different launch sites have different success rates.  CCAFS LC-40, has a success rate of 60 %, while  KSC LC-39A and VAFB SLC 4E has a success rate of 77%.

Next, let's drill down to each site visualize its detailed launch records.

TASK 1: Visualize the relationship between Flight Number and Launch Site
Use the function catplot to plot FlightNumber vs LaunchSite, set the parameter x parameter to FlightNumber,set the  y to Launch Site and set the parameter hue to 'class'

# Plot a scatter point chart with x axis to be Flight Number and y axis to be the launch site, and hue to be the class value
sns.catplot(x = 'FlightNumber' , y = 'LaunchSite' , data = df , hue = 'Class' , aspect = 5)
plt.xlabel('FlightNumber' , fontsize = 15)
plt.ylabel('Launch Site', fontsize = 15)
plt.title('relationship between Flight Number and Launch Site' , fontsize = 20)
plt.show()

Now try to explain the patterns you found in the Flight Number vs. Launch Site scatter point plots.

note : As the Flight number increase Launch site would be more successful and at the end first and third Launch site have definite successful land over Flight number

TASK 2: Visualize the relationship between Payload and Launch Site
We also want to observe if there is any relationship between launch sites and their payload mass.

# Plot a scatter point chart with x axis to be Pay Load Mass (kg) and y axis to be the launch site, and hue to be the class value
sns.scatterplot(x='PayloadMass' , y = 'LaunchSite' , hue = 'Class' , data = df )
plt.title('the relationship between Payload and Launch Site',fontsize =10)
plt.show()

Now if you observe Payload Vs. Launch Site scatter point chart you will find for the VAFB-SLC launchsite there are no rockets launched for heavypayload mass(greater than 10000).

TASK 3: Visualize the relationship between success rate of each orbit type
Next, we want to visually check if there are any relationship between success rate and orbit type.

Let's create a bar chart for the sucess rate of each orbit

# HINT use groupby method on Orbit column and get the mean of Class column
grouped = df.groupby('Orbit')['Class'].mean() * 100
rate_per_orbit = grouped.reset_index()
plt.bar( grouped.index,grouped.values)
plt.title('relationship between success rate and orbit type',fontsize = 10)
plt.xticks(rotation = 90)
([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
 [Text(0, 0, 'ES-L1'),
  Text(1, 0, 'GEO'),
  Text(2, 0, 'GTO'),
  Text(3, 0, 'HEO'),
  Text(4, 0, 'ISS'),
  Text(5, 0, 'LEO'),
  Text(6, 0, 'MEO'),
  Text(7, 0, 'PO'),
  Text(8, 0, 'SO'),
  Text(9, 0, 'SSO'),
  Text(10, 0, 'VLEO')])

Analyze the ploted bar chart try to find which orbits have high sucess rate.

note : According to this analyze : 'ES-L1' , 'GEO' , 'HEO' , 'SSO' , have more success rate than the others

TASK 4: Visualize the relationship between FlightNumber and Orbit type
For each orbit, we want to see if there is any relationship between FlightNumber and Orbit type.

# Plot a scatter point chart with x axis to be FlightNumber and y axis to be the Orbit, and hue to be the class value
sns.catplot(x = 'FlightNumber' , y = 'Orbit' , hue = 'Class' , data = df , aspect = 5)
plt.title('relationship between FlightNumber and Orbit type',fontsize = 10)
Text(0.5, 1.0, 'relationship between FlightNumber and Orbit type')

You should see that in the LEO orbit the Success appears related to the number of flights; on the other hand, there seems to be no relationship between flight number when in GTO orbit.

TASK 5: Visualize the relationship between Payload and Orbit type
Similarly, we can plot the Payload vs. Orbit scatter point charts to reveal the relationship between Payload and Orbit type

df.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 90 entries, 0 to 89
Data columns (total 18 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   FlightNumber    90 non-null     int64  
 1   Date            90 non-null     object 
 2   BoosterVersion  90 non-null     object 
 3   PayloadMass     90 non-null     float64
 4   Orbit           90 non-null     object 
 5   LaunchSite      90 non-null     object 
 6   Outcome         90 non-null     object 
 7   Flights         90 non-null     int64  
 8   GridFins        90 non-null     bool   
 9   Reused          90 non-null     bool   
 10  Legs            90 non-null     bool   
 11  LandingPad      64 non-null     object 
 12  Block           90 non-null     float64
 13  ReusedCount     90 non-null     int64  
 14  Serial          90 non-null     object 
 15  Longitude       90 non-null     float64
 16  Latitude        90 non-null     float64
 17  Class           90 non-null     int64  
dtypes: bool(3), float64(4), int64(4), object(7)
memory usage: 10.9+ KB
# Plot a scatter point chart with x axis to be Payload and y axis to be the Orbit, and hue to be the class value
sns.catplot(x='PayloadMass' , y='Orbit' , data = df , hue = 'Class' , aspect= 2)
<seaborn.axisgrid.FacetGrid at 0x7e45de4a4b50>

With heavy payloads the successful landing or positive landing rate are more for Polar,LEO and ISS.

However for GTO we cannot distinguish this well as both positive landing rate and negative landing(unsuccessful mission) are both there here.

TASK 6: Visualize the launch success yearly trend
You can plot a line chart with x axis to be Year and y axis to be average success rate, to get the average launch success trend.

The function will help you get the year from the date:

 # A function to Extract years from the date
year=[]
def Extract_year(date):
    for i in df["Date"]:
        year.append(i.split("-")[0])
    return year
# Plot a line chart with x axis to be the extracted year and y axis to be the success rate
df_copy = df.copy()
df_copy['Extracted_year'] = pd.DatetimeIndex(df['Date']).year

# plot line chart
#fig, ax=plt.subplots(figsize=(12,6))
sns.lineplot(data=df_copy, x='Extracted_year', y='Class')
plt.title('Plot of launch success yearly trend');
plt.show()

You can observe that the success rate since 2013 kept increasing till 2017 (stable in 2014) and after 2015 it started increasing.

Features Engineering
By now, you should obtain some preliminary insights about how each important variable would affect the success rate, we will select the features that will be used in success prediction in the future module.

features = df[['FlightNumber', 'PayloadMass', 'Orbit', 'LaunchSite', 'Flights', 'GridFins', 'Reused', 'Legs', 'LandingPad', 'Block', 'ReusedCount', 'Serial']]
features.head()
FlightNumber	PayloadMass	Orbit	LaunchSite	Flights	GridFins	Reused	Legs	LandingPad	Block	ReusedCount	Serial
0	1	6104.959412	LEO	CCAFS SLC 40	1	False	False	False	NaN	1.0	0	B0003
1	2	525.000000	LEO	CCAFS SLC 40	1	False	False	False	NaN	1.0	0	B0005
2	3	677.000000	ISS	CCAFS SLC 40	1	False	False	False	NaN	1.0	0	B0007
3	4	500.000000	PO	VAFB SLC 4E	1	False	False	False	NaN	1.0	0	B1003
4	5	3170.000000	GTO	CCAFS SLC 40	1	False	False	False	NaN	1.0	0	B1004
TASK 7: Create dummy variables to categorical columns
Use the function get_dummies and features dataframe to apply OneHotEncoder to the column Orbits, LaunchSite, LandingPad, and Serial. Assign the value to the variable features_one_hot, display the results using the method head. Your result dataframe must include all features including the encoded ones.

# HINT: Use get_dummies() function on the categorical columns
features_one_hot = pd.get_dummies(features)
features_one_hot.head(5)
FlightNumber	PayloadMass	Flights	GridFins	Reused	Legs	Block	ReusedCount	Orbit_ES-L1	Orbit_GEO	...	Serial_B1048	Serial_B1049	Serial_B1050	Serial_B1051	Serial_B1054	Serial_B1056	Serial_B1058	Serial_B1059	Serial_B1060	Serial_B1062
0	1	6104.959412	1	False	False	False	1.0	0	0	0	...	0	0	0	0	0	0	0	0	0	0
1	2	525.000000	1	False	False	False	1.0	0	0	0	...	0	0	0	0	0	0	0	0	0	0
2	3	677.000000	1	False	False	False	1.0	0	0	0	...	0	0	0	0	0	0	0	0	0	0
3	4	500.000000	1	False	False	False	1.0	0	0	0	...	0	0	0	0	0	0	0	0	0	0
4	5	3170.000000	1	False	False	False	1.0	0	0	0	...	0	0	0	0	0	0	0	0	0	0
5 rows × 80 columns

TASK 8: Cast all numeric columns to float64
Now that our features_one_hot dataframe only contains numbers cast the entire dataframe to variable type float64

# HINT: use astype function
features_one_hot.astype(float)
FlightNumber	PayloadMass	Flights	GridFins	Reused	Legs	Block	ReusedCount	Orbit_ES-L1	Orbit_GEO	...	Serial_B1048	Serial_B1049	Serial_B1050	Serial_B1051	Serial_B1054	Serial_B1056	Serial_B1058	Serial_B1059	Serial_B1060	Serial_B1062
0	1.0	6104.959412	1.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0
1	2.0	525.000000	1.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0
2	3.0	677.000000	1.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0
3	4.0	500.000000	1.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0
4	5.0	3170.000000	1.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0
...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...	...
85	86.0	15400.000000	2.0	1.0	1.0	1.0	5.0	2.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	1.0	0.0
86	87.0	15400.000000	3.0	1.0	1.0	1.0	5.0	2.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	1.0	0.0	0.0	0.0
87	88.0	15400.000000	6.0	1.0	1.0	1.0	5.0	5.0	0.0	0.0	...	0.0	0.0	0.0	1.0	0.0	0.0	0.0	0.0	0.0	0.0
88	89.0	15400.000000	3.0	1.0	1.0	1.0	5.0	2.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	1.0	0.0
89	90.0	3681.000000	1.0	1.0	0.0	1.0	5.0	0.0	0.0	0.0	...	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	0.0	1.0
90 rows × 80 columns

We can now export it to a CSV for the next section,but to make the answers consistent, in the next lab we will provide data in a pre-selected date range.

features_one_hot.to_csv('dataset_part_3.csv', index=False)
features_one_hot.to_csv('dataset_part_3.csv', index=False)

Authors
[Joseph Santarcangelo](https://www.linkedin.com/in/joseph-s-50398b136/) has a PhD in Electrical Engineering, his research focused on using machine learning, signal processing, and computer vision to determine how videos impact human cognition. Joseph has been working for IBM since he completed his PhD.

[Nayef Abou Tayoun](https://www.linkedin.com/in/nayefaboutayoun/) is a Data Scientist at IBM and pursuing a Master of Management in Artificial intelligence degree at Queen's University.

Change Log
Date (YYYY-MM-DD)	Version	Changed By	Change Description
2021-10-12	1.1	Lakshmi Holla	Modified markdown
2020-09-20	1.0	Joseph	Modified Multiple Areas
2020-11-10	1.1	Nayef	updating the input data
Copyright © 2020 IBM Corporation. All rights reserved.