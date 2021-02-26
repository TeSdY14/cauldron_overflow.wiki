<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.086">We're making some <em>pretty</em> serious progress - you should be proud! </span><span class="subs-paragraph" data-start-time="5.726">Let's check out what files we've modified:</span></p>
            <div class="terminal-wrapper js-silent-tag">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line">git status</div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="5.726">Add everything:</span></p>
            <div class="terminal-wrapper js-silent-tag">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line">git add .</div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="5.726">And commit:</span></p>
            <div class="terminal-wrapper js-silent-tag">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line">git commit -m <span class="hljs-string">"Added some Twiggy goodness"</span></div></code></pre>
            </div>
            <h2 class="headline" id="installing-the-profiler"><a href="#installing-the-profiler" title="Permalink to this headline">Installing the
                Profiler</a></h2>
            <p><span class="subs-paragraph" data-start-time="5.726">Because <em>now</em> I want </span><span class="subs-paragraph" data-start-time="15.156">to install one of my <em>absolute</em> favorite tools in Symfony. </span><span class="subs-paragraph" data-start-time="19.876">Run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="19.876">composer require profiler --dev</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="19.876">I'm using <code>--dev</code> because the profiler is a tool </span><span class="subs-paragraph" data-start-time="27.586">that we'll only need while we're <em>developing</em>: it won't be used on production. </span><span class="subs-paragraph" data-start-time="32.606">This means Composer adds it to the <code>require-dev</code> section of <code>composer.json</code>. </span><span class="subs-paragraph" data-start-time="37.176">This isn't that important, but this is the right way to do it.</span>
            </p>
            <div class="admonition tip" id="note-in-newer-projects,"><p class="admonition-title"><span class="fa fa-lightbulb"></span> Tip</p>
                <p>In newer projects, instead of <code>symfony/profiler-pack</code>, you may see 3 packages here,
                    including
                    <code>symfony/web-profiler-bundle</code>. That's ok! We'll explain what's going on in a few minutes.
                </p>
            </div>
            <p></p>
            <div id="codeblock-3b179e857b">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="3b179e857b" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="69" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 69 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-3b179e857b" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="15" data-code-blocks-lines-guid-value="3b179e857b" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 2 - 15
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"require-dev"</span>: {</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/profiler-pack"</span>: <span class="hljs-string">"^1.0"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="67" data-code-blocks-lines-guid-value="3b179e857b" data-code-blocks-lines-start-gap-line-value="19" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 19 - 67
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="68"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="41.956">And... at this point, it should be <em>no</em> surprise that this configured a recipe! </span><span class="subs-paragraph" data-start-time="48.416">Run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="48.416">git status</span></div></code></pre>
            </div>
            <h2 class="headline" id="hello-web-debug-toolbar"><a href="#hello-web-debug-toolbar" title="Permalink to this headline">Hello Web Debug
                Toolbar</a></h2>
            <p><span class="subs-paragraph" data-start-time="48.416">Oh, wow! </span><span class="subs-paragraph" data-start-time="51.586">It added <em>three</em> config files. </span><span class="subs-paragraph" data-start-time="53.966">Thanks to these, the feature will work <em>instantly</em>. </span><span class="subs-paragraph" data-start-time="57.596">Try it: back at your browser, refresh the page. </span><span class="subs-paragraph" data-start-time="61.206">Hello web debug toolbar! </span><span class="subs-paragraph" data-start-time="64.236">The fancy little black bar on the bottom. </span><span class="subs-paragraph" data-start-time="67.106">This will now show up on <em>every</em> HTML page while we're developing. </span><span class="subs-paragraph" data-start-time="71.806">It tells us the status code, which controller and route were used, speed, memory, Twig calls </span><span class="subs-paragraph" data-start-time="78.626">and even <em>more</em> icons will show up as we start using more parts of Symfony.</span>
            </p>
            <h2 class="headline" id="and-hello-profiler"><a href="#and-hello-profiler" title="Permalink to this headline">And Hello Profiler</a>
            </h2>
            <p><span class="subs-paragraph" data-start-time="83.406">The <em>best</em> part is that you can click any of these icons to jump into... </span><span class="subs-paragraph" data-start-time="87.446">the <em>profiler</em>. </span><span class="subs-paragraph" data-start-time="89.266">This is basically the expanded version of the toolbar and it is <em>packed</em> with information </span><span class="subs-paragraph" data-start-time="95.516">about that page load, including request info, response info </span><span class="subs-paragraph" data-start-time="100.626">and even a super-cool performance tab. </span><span class="subs-paragraph" data-start-time="103.516">This is not <em>only</em> a nice way to debug the performance </span><span class="subs-paragraph" data-start-time="106.996">of your app, it's <em>also</em> a great way to... </span><span class="subs-paragraph" data-start-time="109.996">just understand what's going on inside Symfony.</span></p>
            <p><span class="subs-paragraph" data-start-time="114.416">There are other sections for Twig, configuration, </span><span class="subs-paragraph" data-start-time="117.056">caching and eventually there will be a tab to debug database queries. </span><span class="subs-paragraph" data-start-time="122.886">By the way, this isn't just for HTML pages: you can <em>also</em> access the profiler </span><span class="subs-paragraph" data-start-time="128.716">for AJAX calls that you make to your app. </span><span class="subs-paragraph" data-start-time="131.866">I'll show you how later.</span></p>
            <h2 class="headline" id="the-dump-and-dd-functions"><a href="#the-dump-and-dd-functions" title="Permalink to this headline">The dump() and
                dd() Functions</a></h2>
            <p><span class="subs-paragraph" data-start-time="133.806">When we installed the profiler, we also got one other handy tool called <code>dump()</code>. </span><span class="subs-paragraph" data-start-time="138.266">I'll click back a few times to get to the page. </span><span class="subs-paragraph" data-start-time="141.046">Open up the controller: <code>src/Controller/QuestionController.php</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="145.856">Imagine we want to debug a variable. </span><span class="subs-paragraph" data-start-time="148.486">Normally I'd use <code>var_dump()</code>. </span><span class="subs-paragraph" data-start-time="150.876">Instead, use <code>dump()</code> and let's dump the <code>$slug</code> and... </span><span class="subs-paragraph" data-start-time="155.926">how about <code>$this</code> object itself.</span>
            </p>
            <p></p>
            <div id="codeblock-277ed16960">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="277ed16960" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="38" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 38 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-277ed16960" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="277ed16960" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 8
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span> <span class="hljs-keyword">extends</span> <span class="hljs-title">AbstractController</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="277ed16960" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 21
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="29" data-code-blocks-lines-guid-value="277ed16960" data-code-blocks-lines-start-gap-line-value="24" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 24 - 29
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        dump($slug, <span class="hljs-keyword">$this</span>);</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="35" data-code-blocks-lines-guid-value="277ed16960" data-code-blocks-lines-start-gap-line-value="31" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 31 - 35
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="36"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="158.936">When we refresh, woh! </span><span class="subs-paragraph" data-start-time="162.146">It works <em>exactly</em> like <code>var_dump()</code> except... </span><span class="subs-paragraph" data-start-time="165.046"><em>way</em> more beautiful and useful. </span><span class="subs-paragraph" data-start-time="168.086">The controller apparently has a <code>container</code> property... </span><span class="subs-paragraph" data-start-time="171.336">and we can dig deeper and deeper.</span></p>
            <p><span class="subs-paragraph" data-start-time="176.406">If you're <em>really</em> lazy... </span><span class="subs-paragraph" data-start-time="178.176">like most of us are... </span><span class="subs-paragraph" data-start-time="179.666">you can also use <code>dd()</code> which stands for <code>dump()</code> and <code>die()</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-8ac0d89ffd">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="8ac0d89ffd" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="38" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 38 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-8ac0d89ffd" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="8ac0d89ffd" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 8
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span> <span class="hljs-keyword">extends</span> <span class="hljs-title">AbstractController</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="8ac0d89ffd" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 21
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="29" data-code-blocks-lines-guid-value="8ac0d89ffd" data-code-blocks-lines-start-gap-line-value="24" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 24 - 29
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        dd($slug, <span class="hljs-keyword">$this</span>);</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="35" data-code-blocks-lines-guid-value="8ac0d89ffd" data-code-blocks-lines-start-gap-line-value="31" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 31 - 35
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="36"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="184.696">Now when we reload... </span><span class="subs-paragraph" data-start-time="186.666">it dumps, but <em>also</em> kills the page. </span><span class="subs-paragraph" data-start-time="189.286">We've now perfected dump-and-die-driven development. </span><span class="subs-paragraph" data-start-time="193.076">I think we should be proud?</span></p>
            <h2 class="headline" id="installing-the-debug-package"><a href="#installing-the-debug-package" title="Permalink to this headline">Installing the
                debug Package</a></h2>
            <p><span class="subs-paragraph" data-start-time="195.626">Change that back to <code>dump()</code>... </span><span class="subs-paragraph" data-start-time="196.956">and let's <em>just</em> <code>dump()</code> <code>$this</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-fc22997937">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="fc22997937" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="38" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 38 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-fc22997937" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="fc22997937" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 8
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span> <span class="hljs-keyword">extends</span> <span class="hljs-title">AbstractController</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="fc22997937" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 21
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="29" data-code-blocks-lines-guid-value="fc22997937" data-code-blocks-lines-start-gap-line-value="24" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 24 - 29
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        dump(<span class="hljs-keyword">$this</span>);</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="35" data-code-blocks-lines-guid-value="fc22997937" data-code-blocks-lines-start-gap-line-value="31" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 31 - 35
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="36"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="200.146">There's <em>one</em> other library that we can install for debugging tools. </span><span class="subs-paragraph" data-start-time="203.876">This one is less important - but still nice to have. </span><span class="subs-paragraph" data-start-time="206.626">At your terminal, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="206.626">composer require debug</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="206.626">This time I'm <em>not</em> using <code>--dev</code> because this will install something that I <em>do</em> want on production. </span><span class="subs-paragraph" data-start-time="217.426">It installs DebugBundle - that's not something we need on production - </span><span class="subs-paragraph" data-start-time="221.056">but <em>also</em> Monolog, which is a logging library. </span><span class="subs-paragraph" data-start-time="225.426">And we probably <em>do</em> want to log things on production.</span>
            </p>
            <h2 class="headline" id="composer-packs"><a href="#composer-packs" title="Permalink to this headline">Composer
                Packs?</a></h2>
            <p><span class="subs-paragraph" data-start-time="228.246">Before we talk about what this gave us, check out the name </span><span class="subs-paragraph" data-start-time="232.286">of the package it installed: <code>debug-pack</code>. </span><span class="subs-paragraph" data-start-time="235.916">This is not the first time that we've installed a library with "pack" in its name.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="241.376">A "pack" is a special concept in Symfony: it's sort of a "fake" package whose only job is </span><span class="subs-paragraph" data-start-time="247.356">to help install several packages at once. </span><span class="subs-paragraph" data-start-time="250.716">Check it out: copy the package name, find your browser, </span><span class="subs-paragraph" data-start-time="254.316">and go to <a href="https://github.com/symfony/debug-pack">https://github.com/symfony/debug-pack</a>. </span><span class="subs-paragraph" data-start-time="258.926">Woh! It's nothing more than a <code>composer.json</code> file! </span><span class="subs-paragraph" data-start-time="263.076">This gives us an easy way to install just <em>this</em> package... </span><span class="subs-paragraph" data-start-time="267.266">but actually get <em>all</em> of these libraries.</span></p>
            <div class="admonition tip" id="note-in-my-project,"><p class="admonition-title"><span class="fa fa-lightbulb"></span> Tip</p>
                <p>In my project, installing a "pack" would add just <em>one</em> line to <code>composer.json</code>:
                    <code>symfony/debug-pack</code>.
                    But starting in <code>symfony/flex</code> 1.9, when you install a pack, instead of adding <code>symfony/debug-pack</code>
                    to <code>composer.json</code>, it will add these 5 packages instead. You still get the same code,
                    but this makes
                    it easier to manage the package versions.</p>
            </div>
            <p><span class="subs-paragraph" data-start-time="270.946">So thanks to this, we have two new things in our app. </span><span class="subs-paragraph" data-start-time="273.946">The first is a logger! </span><span class="subs-paragraph" data-start-time="275.786">If we refresh the page... </span><span class="subs-paragraph" data-start-time="277.706">and click into the profiler, we have a "Logs" section </span><span class="subs-paragraph" data-start-time="282.696">that shows us <em>all</em> the logs for that request. </span><span class="subs-paragraph" data-start-time="286.316">These are <em>also</em> being saved to a <code>var/log/dev.log</code> file.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="290.816">The second new thing in our app is... </span><span class="subs-paragraph" data-start-time="292.926">well... if you were watching closely, the <code>dump()</code> is gone from the page! </span><span class="subs-paragraph" data-start-time="298.576">The DebugBundle integrates the <code>dump()</code> function even <em>more</em> into Symfony. </span><span class="subs-paragraph" data-start-time="303.376">Now if you use <code>dump()</code>, instead of printing in the middle of the page, </span><span class="subs-paragraph" data-start-time="307.446">it puts it down here on the web debug toolbar. </span><span class="subs-paragraph" data-start-time="310.376">You can click it to see a bigger version. </span><span class="subs-paragraph" data-start-time="312.696">It's not that important... </span><span class="subs-paragraph" data-start-time="314.126">just another example of how Symfony gets smarter as you install more stuff.</span>
            </p>
            <h2 class="headline" id="the-server-dump-command"><a href="#the-server-dump-command" title="Permalink to this headline">The server:dump
                Command</a></h2>
            <p><span class="subs-paragraph" data-start-time="319.776">Oh, while we're talking about it, </span><span class="subs-paragraph" data-start-time="321.336">the DebugBundle gave us one handle new console command. </span><span class="subs-paragraph" data-start-time="325.456">At your terminal, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="325.456">php bin/console server:dump</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="325.456">This starts a little server </span><span class="subs-paragraph" data-start-time="330.956">in the background. </span><span class="subs-paragraph" data-start-time="334.436"><em>Now</em> whenever <code>dump()</code> is called in our code, it still shows up on the toolbar... </span><span class="subs-paragraph" data-start-time="340.096">but it <em>also</em> gets dumped out in the terminal! </span><span class="subs-paragraph" data-start-time="343.616">That's a great way to see dumped data for AJAX requests. </span><span class="subs-paragraph" data-start-time="348.276">I'll hit Control-C to stop that.</span></p>
            <h2 class="headline" id="unpacking-packs"><a href="#unpacking-packs" title="Permalink to this headline">Unpacking
                Packs</a></h2>
            <p><span class="subs-paragraph" data-start-time="351.246">Oh, and about these "packs", if you open your <code>composer.json</code> file, </span><span class="subs-paragraph" data-start-time="355.656">the one problem with packs is that we only have <code>debug-pack</code> version <code>1.0</code> here: </span><span class="subs-paragraph" data-start-time="361.906">we can't control the versions of the packages inside. </span><span class="subs-paragraph" data-start-time="365.486">You just get whatever versions the pack allows.</span></p>
            <p></p>
            <div id="codeblock-e5f946509a">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="e5f946509a" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="70" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 70 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-e5f946509a" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="3" data-code-blocks-lines-guid-value="e5f946509a" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 2 - 3
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"require"</span>: {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="9" data-code-blocks-lines-guid-value="e5f946509a" data-code-blocks-lines-start-gap-line-value="5" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 5 - 9
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/debug-pack"</span>: <span class="hljs-string">"^1.0"</span>,</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="15" data-code-blocks-lines-guid-value="e5f946509a" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 15
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="68" data-code-blocks-lines-guid-value="e5f946509a" data-code-blocks-lines-start-gap-line-value="17" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 17 - 68
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="69"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="368.146">If you need more control, no problem... </span><span class="subs-paragraph" data-start-time="371.266">just unpack the pack:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="371.266">composer unpack symfony/debug-pack</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="377.876">That does exactly what you expect: it removes <code>debug-pack</code> from <code>composer.json</code> </span><span class="subs-paragraph" data-start-time="383.466">and <em>adds</em> its underlying packages, like <code>debug-bundle</code> and <code>monolog</code>. </span><span class="subs-paragraph" data-start-time="389.276">Oh, and because the <code>profiler-pack</code> is a dependency </span><span class="subs-paragraph" data-start-time="392.576">of the <code>debug-pack</code>, it's in both places. </span><span class="subs-paragraph" data-start-time="395.676">I'll remove the extra one from <code>require</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-fce7601089">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="fce7601089" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="74" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 74 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-fce7601089" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="3" data-code-blocks-lines-guid-value="fce7601089" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 2 - 3
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"require"</span>: {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"php"</span>: <span class="hljs-string">"^7.2.5"</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"ext-ctype"</span>: <span class="hljs-string">"*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"ext-iconv"</span>: <span class="hljs-string">"*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"easycorp/easy-log-handler"</span>: <span class="hljs-string">"^1.0.7"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"sensio/framework-extra-bundle"</span>: <span class="hljs-string">"^5.5"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/console"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/debug-bundle"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/dotenv"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/flex"</span>: <span class="hljs-string">"^1.3.1"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/framework-bundle"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/monolog-bundle"</span>: <span class="hljs-string">"^3.0"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/profiler-pack"</span>: <span class="hljs-string">"*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/twig-pack"</span>: <span class="hljs-string">"^1.0"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/var-dumper"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/yaml"</span>: <span class="hljs-string">"5.0.*"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="72" data-code-blocks-lines-guid-value="fce7601089" data-code-blocks-lines-start-gap-line-value="21" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 21 - 72
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="73"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="399.366">Next, let's make our site prettier by bringing CSS into our app.</span>
            </p>
        </div>
    </div>
</div>