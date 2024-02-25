<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h1 align="center" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin: var(--jp-content-heading-margin-top) 0 var(--jp-content-heading-margin-bottom) 0; font-size: var(--jp-content-font-size5);"><font size="5">Assignment: SQL Notebook for Peer Assignment</font></h1><p style="text-align: left; margin: 0px 0px 1em;">Estimated time needed:<span class="Apple-converted-space"> </span><strong style="font-weight: bold;">60</strong><span class="Apple-converted-space"> </span>minutes.</p><h2 id="Introduction" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin: var(--jp-content-heading-margin-top) 0 var(--jp-content-heading-margin-bottom) 0; font-size: var(--jp-content-font-size4);">Introduction</h2><p style="text-align: left; margin: 0px 0px 1em;">Using this Python notebook you will:</p><ol style="list-style: decimal; margin-bottom: 0.5em; padding-left: 2em;"><li>Understand the Spacex DataSet</li><li>Load the dataset into the corresponding table in a Db2 database</li><li>Execute SQL queries to answer assignment questions</li></ol></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h2 id="Overview-of-the-DataSet" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); font-size: var(--jp-content-font-size4);">Overview of the DataSet</h2><p style="text-align: left; margin: 0px 0px 1em;">SpaceX has gained worldwide attention for a series of historic milestones.</p><p style="text-align: left; margin: 0px 0px 1em;">It is the only private company ever to return a spacecraft from low-earth orbit, which it first accomplished in December 2010. SpaceX advertises Falcon 9 rocket launches on its website with a cost of 62 million dollars wheras other providers cost upward of 165 million dollars each, much of the savings is because Space X can reuse the first stage.</p><p style="text-align: left; margin: 0px 0px 1em;">Therefore if we can determine if the first stage will land, we can determine the cost of a launch.</p><p style="text-align: left; margin: 0px 0px 1em;">This information can be used if an alternate company wants to bid against SpaceX for a rocket launch.</p><p style="text-align: left; margin: 0px 0px 0.5em;">This dataset includes a record for each payload carried during a SpaceX mission into outer space.</p></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h3 id="Download-the-datasets" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); font-size: var(--jp-content-font-size3);">Download the datasets</h3><p style="text-align: left; margin: 0px 0px 1em;">This assignment requires you to load the spacex dataset.</p><p style="text-align: left; margin: 0px 0px 1em;">In many cases the dataset to be analyzed is available as a .CSV (comma separated values) file, perhaps on the internet. Click on the link below to download and save the dataset (.CSV file):</p><p style="text-align: left; margin: 0px 0px 0.5em;"><a href="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/labs/module_2/data/Spacex.csv" style="text-decoration: none; color: var(--jp-content-link-color);">Spacex DataSet</a></p></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">!</span>pip<span class="w" style="color: var(--jp-mirror-editor-variable-color);"> </span>install<span class="w" style="color: var(--jp-mirror-editor-variable-color);"> </span><span class="nv">sqlalchemy</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">==</span><span class="m" style="color: var(--jp-mirror-editor-number-color);">1</span>.3.9
</pre></div></div></div></div></div></div><div class="jp-Cell jp-MarkdownCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div class="jp-InputPrompt jp-InputArea-prompt" style="display: table-row; vertical-align: top; width: var(--jp-cell-prompt-width); color: var(--jp-cell-prompt-not-active-font-color); font-family: var(--jp-cell-prompt-font-family); padding: var(--jp-code-padding); letter-spacing: var(--jp-cell-prompt-letter-spacing); opacity: var(--jp-cell-prompt-not-active-opacity); line-height: var(--jp-code-line-height); font-size: var(--jp-content-font-size1); border: var(--jp-border-width) solid transparent; text-align: left; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; -webkit-user-select: none; cursor: move;"></div><div data-mime-type="text/markdown" class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-cell; width: 646px; margin-top: 0px; margin-bottom: 0px; padding-left: var(--jp-code-padding); overflow: auto;"><h3 id="Connect-to-the-database" style="line-height: var(--jp-content-heading-line-height); font-weight: var(--jp-content-heading-font-weight); font-style: normal; margin-top: calc(0.5 * var(--jp-content-heading-margin-top)); font-size: var(--jp-content-font-size3);">Connect to the database</h3><p style="text-align: left; margin: 0px 0px 0.5em;">Let us first load the SQL extension and establish a connection with the database</p></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">%</span><span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">load_ext</span> sql
</pre></div></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">csv</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">,</span> <span class="nn">sqlite3</span>

<span class="n">con</span> <span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">=</span> <span class="n">sqlite3</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">connect</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">(</span><span class="s2" style="color: var(--jp-mirror-editor-string-color);">"my_data1.db"</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">)</span>
<span class="n">cur</span> <span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">=</span> <span class="n">con</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">cursor</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">()</span>
</pre></div></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">!</span>pip<span class="w" style="color: var(--jp-mirror-editor-variable-color);"> </span>install<span class="w" style="color: var(--jp-mirror-editor-variable-color);"> </span>-q<span class="w" style="color: var(--jp-mirror-editor-variable-color);"> </span><span class="nv">pandas</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">==</span><span class="m" style="color: var(--jp-mirror-editor-number-color);">1</span>.1.5
</pre></div></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">%</span><span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">sql</span> sqlite:///my_data1.db
</pre></div></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="kn" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">import</span> <span class="nn">pandas</span> <span class="k" style="color: var(--jp-mirror-editor-keyword-color); font-weight: bold;">as</span> <span class="nn">pd</span>
<span class="n">df</span> <span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">=</span> <span class="n">pd</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">read_csv</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">(</span><span class="s2" style="color: var(--jp-mirror-editor-string-color);">"https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/labs/module_2/data/Spacex.csv"</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">)</span>
<span class="c1" style="color: var(--jp-mirror-editor-comment-color); font-style: italic;">#df.to_sql("SPACEXTBL", con, if_exists='replace', index=False,method="multi")</span>
</pre></div></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="n">df</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">info</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">()</span>
</pre></div></div></div></div></div><div class="jp-Cell-outputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 5px 0px 0px; overflow: visible;"><div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1; min-height: var(--jp-cell-collapser-min-height);"></div><div class="jp-OutputArea jp-Cell-outputArea" style="overflow-y: auto; flex: 1 1 auto;"><div class="jp-OutputArea-child" style="display: table; table-layout: fixed; width: 671px; overflow: hidden;"><div data-mime-type="text/plain" class="jp-RenderedText jp-OutputArea-output" style="text-align: left; padding-left: 1ch; line-height: var(--jp-code-line-height); font-family: var(--jp-code-font-family); display: table-row; width: 663.1875px; height: auto; overflow: auto; -webkit-user-select: text; margin-left: var(--jp-notebook-padding);"><pre style="line-height: 16.25px; color: var(--jp-content-font-color1); font-size: var(--jp-code-font-size); border: medium; margin: 0px; padding: 0px; overflow: auto; word-break: break-all; overflow-wrap: break-word; white-space: pre-wrap;">&lt;class 'pandas.core.frame.DataFrame'&gt;
RangeIndex: 101 entries, 0 to 100
Data columns (total 10 columns):
 #   Column             Non-Null Count  Dtype 
---  ------             --------------  ----- 
 0   Date               101 non-null    object
 1   Time (UTC)         101 non-null    object
 2   Booster_Version    101 non-null    object
 3   Launch_Site        101 non-null    object
 4   Payload            101 non-null    object
 5   PAYLOAD_MASS__KG_  101 non-null    int64 
 6   Orbit              101 non-null    object
 7   Customer           101 non-null    object
 8   Mission_Outcome    101 non-null    object
 9   Landing_Outcome    101 non-null    object
dtypes: int64(1), object(9)
memory usage: 8.0+ KB
</pre></div></div></div></div></div><div class="jp-Cell jp-CodeCell jp-Notebook-cell" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; padding: var(--jp-cell-padding); margin: 0px; border: medium; outline: currentcolor; background: none; overflow: visible; caret-color: rgba(0, 0, 0, 0.87); color: rgba(0, 0, 0, 0.87); font-size: 13px;"><div class="jp-Cell-inputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 0px; overflow: visible;"><div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1;"></div><div class="jp-InputArea jp-Cell-inputArea" style="display: table; table-layout: fixed; width: 671px; overflow: hidden; flex: 1 1 auto;"><div data-type="inline" class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" style="cursor: text; display: table-row; overflow: hidden; vertical-align: top; border: var(--jp-border-width) solid var(--jp-cell-editor-border-color); border-radius: 0px; background: var(--jp-cell-editor-background); margin-left: var(--jp-notebook-padding);"><div class="cm-editor cm-s-jupyter" style="line-height: var(--jp-code-line-height); font-size: var(--jp-code-font-size); font-family: var(--jp-code-font-family); border: 0px; border-radius: 0px; height: auto;"><div class="highlight hl-ipython3" style="background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color); margin: 0.4em;"><pre style="line-height: 16.25px; padding: 0 var(--jp-code-padding);"><span></span><span class="n">df</span><span class="o" style="color: var(--jp-mirror-editor-operator-color); font-weight: bold;">.</span><span class="n">head</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">(</span><span class="mi" style="color: var(--jp-mirror-editor-number-color);">2</span><span class="p" style="color: var(--jp-mirror-editor-punctuation-color);">)</span>
</pre></div></div></div></div></div><div class="jp-Cell-outputWrapper" style="display: flex; flex-direction: row; padding: 0px; margin: 5px 0px 0px; overflow: visible;"><div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser" style="flex: 0 0 var(--jp-cell-collapser-width); padding: 0px; margin: 0px; border: medium; outline: currentcolor; background: none; border-radius: var(--jp-border-radius); opacity: 1; min-height: var(--jp-cell-collapser-min-height);"></div><div class="jp-OutputArea jp-Cell-outputArea" style="overflow-y: auto; flex: 1 1 auto;"><div class="jp-OutputArea-child jp-OutputArea-executeResult" style="display: table; table-layout: fixed; width: 671px; overflow: hidden;"><div data-mime-type="text/html" class="jp-RenderedHTMLCommon jp-RenderedHTML jp-OutputArea-output jp-OutputArea-executeResult" style="color: var(--jp-content-font-color1); font-family: var(--jp-content-font-family); font-size: var(--jp-content-font-size1); line-height: var(--jp-content-line-height); padding-right: 20px; display: table-row; width: 651px; height: auto; overflow: auto; -webkit-user-select: text; margin-left: var(--jp-notebook-padding);"><div class="colab-df-container" id="df-d74a18ef-bb59-48b3-9856-2980a79656ac" style="margin-bottom: 0.5em;"><div>
  | Date | Time (UTC) | Booster_Version | Launch_Site | Payload | PAYLOAD_MASS__KG_ | Orbit | Customer | Mission_Outcome | Landing_Outcome
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
2010-06-04 | 18:45:00 | F9 v1.0 B0003 | CCAFS LC-40 | Dragon Spacecraft Qualification Unit | 0 | LEO | SpaceX | Success | Failure (parachute)
2010-12-08 | 15:43:00 | F9 v1.0 B0004 | CCAFS LC-40 | Dragon demo flight C1, two CubeSats, barrel of... | 0 | LEO (ISS) | NASA (COTS) NRO | Success | Failure (parachute)

</div></div></div></div>Assignment: SQL Notebook for Peer Assignment

Estimated time needed: 60 minutes.

Introduction

Using this Python notebook you will:

Understand the Spacex DataSet
Load the dataset into the corresponding table in a Db2 database
Execute SQL queries to answer assignment questions
Overview of the DataSet

SpaceX has gained worldwide attention for a series of historic milestones.

It is the only private company ever to return a spacecraft from low-earth orbit, which it first accomplished in December 2010. SpaceX advertises Falcon 9 rocket launches on its website with a cost of 62 million dollars wheras other providers cost upward of 165 million dollars each, much of the savings is because Space X can reuse the first stage.

Therefore if we can determine if the first stage will land, we can determine the cost of a launch.

This information can be used if an alternate company wants to bid against SpaceX for a rocket launch.

This dataset includes a record for each payload carried during a SpaceX mission into outer space.

Download the datasets

This assignment requires you to load the spacex dataset.

In many cases the dataset to be analyzed is available as a .CSV (comma separated values) file, perhaps on the internet. Click on the link below to download and save the dataset (.CSV file):

[Spacex DataSet](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/labs/module_2/data/Spacex.csv)

!pip install sqlalchemy==1.3.9
Connect to the database

Let us first load the SQL extension and establish a connection with the database

%load_ext sql
import csv, sqlite3

con = sqlite3.connect("my_data1.db")
cur = con.cursor()
!pip install -q pandas==1.1.5
%sql sqlite:///my_data1.db
import pandas as pd
df = pd.read_csv("https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/labs/module_2/data/Spacex.csv")
#df.to_sql("SPACEXTBL", con, if_exists='replace', index=False,method="multi")
df.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 101 entries, 0 to 100
Data columns (total 10 columns):
 #   Column             Non-Null Count  Dtype 
---  ------             --------------  ----- 
 0   Date               101 non-null    object
 1   Time (UTC)         101 non-null    object
 2   Booster_Version    101 non-null    object
 3   Launch_Site        101 non-null    object
 4   Payload            101 non-null    object
 5   PAYLOAD_MASS__KG_  101 non-null    int64 
 6   Orbit              101 non-null    object
 7   Customer           101 non-null    object
 8   Mission_Outcome    101 non-null    object
 9   Landing_Outcome    101 non-null    object
dtypes: int64(1), object(9)
memory usage: 8.0+ KB
df.head(2)
Date	Time (UTC)	Booster_Version	Launch_Site	Payload	PAYLOAD_MASS__KG_	Orbit	Customer	Mission_Outcome	Landing_Outcome
0	2010-06-04	18:45:00	F9 v1.0 B0003	CCAFS LC-40	Dragon Spacecraft Qualification Unit	0	LEO	SpaceX	Success	Failure (parachute)
1	2010-12-08	15:43:00	F9 v1.0 B0004	CCAFS LC-40	Dragon demo flight C1, two CubeSats, barrel of...	0	LEO (ISS)	NASA (COTS) NRO	Success	Failure (parachute)
Note:This below code is added to remove blank rows from table

%sql create table SPACEXTABLE as select * from SPACEXTBL where Date is not null
Tasks

Now write and execute SQL queries to solve the assignment tasks.

Note: If the column names are in mixed case enclose it in double quotes For Example "Landing_Outcome"

Task 1

Display the names of the unique launch sites in the space mission
set(df['Launch_Site'])
{'CCAFS LC-40', 'CCAFS SLC-40', 'KSC LC-39A', 'VAFB SLC-4E'}
Task 2

Display 5 records where launch sites begin with the string 'CCA'
df['Launch_Site'].value_counts()
CCAFS SLC-40    34
CCAFS LC-40     26
KSC LC-39A      25
VAFB SLC-4E     16
Name: Launch_Site, dtype: int64
CCA1 = df[df['Launch_Site'].str.contains('CCAFS SLC-40')]
CCA1.head()
Task 3

Display the total payload mass carried by boosters launched by NASA (CRS)
#by NASA (CRS)
df_CRS = df[df['Customer'].str.contains('CRS')]
df_Mass = df_CRS[['PAYLOAD_MASS__KG_','Booster_Version']]
df_Mass
Task 4

Display average payload mass carried by booster version F9 v1.1
df_F9 = df[df['Booster_Version'].str.contains('F9 v1.1')]
df_F9['PAYLOAD_MASS__KG_'].mean()
2534.6666666666665
Task 5

List the date when the first succesful landing outcome in ground pad was acheived.

Hint:Use min function

df['Landing_Outcome'].value_counts()
df_Land = df[df['Landing_Outcome'] == 'Success (ground pad)']
df_Land['Date'].min()
'2015-12-22'
Task 6

List the names of the boosters which have success in drone ship and have payload mass greater than 4000 but less than 6000
df_boost = df[(df['PAYLOAD_MASS__KG_'] > 4000) & (df['PAYLOAD_MASS__KG_']<6000) & (df['Landing_Outcome'] == 'Success (drone ship)')]
set(df_boost['Booster_Version'])
{'F9 FT  B1021.2', 'F9 FT  B1031.2', 'F9 FT B1022', 'F9 FT B1026'}
Task 7

List the total number of successful and failure mission outcomes
df['Mission_Outcome'].value_counts()
Success                             98
Failure (in flight)                  1
Success (payload status unclear)     1
Success                              1
Name: Mission_Outcome, dtype: int64
dF_success = df[df['Mission_Outcome'].str.contains('Success')]
len(dF_success['Mission_Outcome'])
100
Task 8

List the names of the booster_versions which have carried the maximum payload mass. Use a subquery
df_Load = df[df['PAYLOAD_MASS__KG_'] == df['PAYLOAD_MASS__KG_'].max()]
print(set(df_Load['Booster_Version']))
{'F9 B5 B1048.5', 'F9 B5 B1049.5', 'F9 B5 B1049.4', 'F9 B5 B1051.3', 'F9 B5 B1056.4', 'F9 B5 B1051.4', 'F9 B5 B1060.2 ', 'F9 B5 B1058.3 ', 'F9 B5 B1048.4', 'F9 B5 B1051.6', 'F9 B5 B1049.7 ', 'F9 B5 B1060.3'}
Task 9

List the records which will display the month names, failure landing_outcomes in drone ship ,booster versions, launch_site for the months in year 2015.

Note: SQLLite does not support monthnames. So you need to use substr(Date, 6,2) as month to get the months and substr(Date,0,5)='2015' for year.

import datetime
df_date = df[['Date','Booster_Version','Launch_Site','Landing_Outcome']]
df_date
df_date['Date'] = pd.to_datetime(df_date['Date'] , format='%Y-%m-%d')
<ipython-input-135-5556fd9b828f>:1: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  df_date['Date'] = pd.to_datetime(df_date['Date'] , format='%Y-%m-%d')
df_2015 = df_date[df_date['Date'].dt.strftime('%Y') == '2015']
df_month = df_2015[df_2015['Landing_Outcome'] == 'Failure (drone ship)']
df_month['Date']
# January
# April
13   2015-01-10
16   2015-04-14
Name: Date, dtype: datetime64[ns]
Task 10

Rank the count of landing outcomes (such as Failure (drone ship) or Success (ground pad)) between the date 2010-06-04 and 2017-03-20, in descending order.
df['Landing_Outcome'].value_counts()
df_new = df[(df['Date'] > '2010-06-04') & (df['Date'] < '2017-03-20') & (df['Landing_Outcome'] == 'Success (ground pad)')]
df_new
df_new['Landing_Outcome'].count()
3
Reference Links

[Hands-on Lab : String Patterns, Sorting and Grouping](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/Labs_Coursera_V5/labs/Lab%20-%20String%20Patterns%20-%20Sorting%20-%20Grouping/instructional-labs.md.html?origin=www.coursera.org)

[Hands-on Lab: Built-in functions](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/Labs_Coursera_V5/labs/Lab%20-%20Built-in%20functions%20/Hands-on_Lab__Built-in_Functions.md.html?origin=www.coursera.org)

[Hands-on Lab : Sub-queries and Nested SELECT Statements](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/Labs_Coursera_V5/labs/Lab%20-%20Sub-queries%20and%20Nested%20SELECTs%20/instructional-labs.md.html?origin=www.coursera.org)

[Hands-on Tutorial: Accessing Databases with SQL magic](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/Module%205/DB0201EN-Week3-1-3-SQLmagic.ipynb)

[Hands-on Lab: Analyzing a real World Data Set](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/Module%205/DB0201EN-Week3-1-4-Analyzing.ipynb)

Author(s)

Lakshmi Holla
Other Contributors

Rav Ahuja
Change log

Date	Version	Changed by	Change Description
2021-07-09	0.2	Lakshmi Holla	Changes made in magic sql
2021-05-20	0.1	Lakshmi Holla	Created Initial Version
© IBM Corporation 2021. All rights reserved.