<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.146">Let's make our <code>show()</code> controller render some <em>real</em> HTML by using a template. </span><span class="subs-paragraph" data-start-time="7.056">As <em>soon</em> as you want to render a template, </span><span class="subs-paragraph" data-start-time="9.426">you need to make your controller extend <code>AbstractController</code>. </span><span class="subs-paragraph" data-start-time="14.306">Don't forget to let PhpStorm auto-complete this so it adds the <code>use</code> statement.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="19.446">Now, obviously, a controller doesn't <em>need</em> to extend this base class - </span><span class="subs-paragraph" data-start-time="24.806">Symfony doesn't really care about that. </span><span class="subs-paragraph" data-start-time="27.616"><em>But</em>, you usually <em>will</em> extend <code>AbstractController</code> </span><span class="subs-paragraph" data-start-time="31.616">for one simple reason: it gives us shortcut methods!</span></p>
            <p></p>
            <div id="codeblock-71f9a2e8a4">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="71f9a2e8a4" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 29 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-71f9a2e8a4" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="4" data-code-blocks-lines-guid-value="71f9a2e8a4" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 4
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">Symfony</span>\<span class="hljs-title">Bundle</span>\<span class="hljs-title">FrameworkBundle</span>\<span class="hljs-title">Controller</span>\<span class="hljs-title">AbstractController</span>;</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="71f9a2e8a4" data-code-blocks-lines-start-gap-line-value="6" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 6 - 8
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
                        <tr data-code-blocks-lines-end-gap-line-value="27" data-code-blocks-lines-guid-value="71f9a2e8a4" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 27
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <h2 class="headline" id="rendering-a-template"><a href="#rendering-a-template" title="Permalink to this headline">Rendering a
                Template</a></h2>
            <p><span class="subs-paragraph" data-start-time="37.046">The first useful shortcut method is <code>render</code>. </span><span class="subs-paragraph" data-start-time="39.836">We can say: <code>return this-&gt;render()</code> and pass two arguments. </span><span class="subs-paragraph" data-start-time="45.426">The first is the filename of the template: we can put anything here, but usually - </span><span class="subs-paragraph" data-start-time="51.016">because we value our sanity - we name this after our controller: <code>question/show.html.twig</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="61.696">The second argument is an array of any variables that we want to pass into the template. </span><span class="subs-paragraph" data-start-time="69.096">Eventually, we're going to query the database for a specific question </span><span class="subs-paragraph" data-start-time="73.336">and pass that data into the template. </span><span class="subs-paragraph" data-start-time="75.906">Right now, let's fake it. </span><span class="subs-paragraph" data-start-time="78.246">I'll copy my <code>ucwords()</code> line and delete the old code. </span><span class="subs-paragraph" data-start-time="83.566">Let's pass a variable into the template called - how about, <code>question</code> - set to this string.</span>
            </p>
            <p></p>
            <div id="codeblock-1926626360">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="1926626360" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 29 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-1926626360" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="1926626360" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="1926626360" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">$this</span>-&gt;render(<span class="hljs-string">'question/show.html.twig'</span>, [</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'question'</span> =&gt; ucwords(str_replace(<span class="hljs-string">'-'</span>, <span class="hljs-string">' '</span>, $slug))</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ]);</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="90.016">Pop quiz time! </span><span class="subs-paragraph" data-start-time="91.346">What do you think that <code>render()</code> method returns? </span><span class="subs-paragraph" data-start-time="95.096">A string? Something else? </span><span class="subs-paragraph" data-start-time="97.806">The answer is: a <code>Response</code> object... </span><span class="subs-paragraph" data-start-time="101.236">with HTML inside. </span><span class="subs-paragraph" data-start-time="102.976">Because remember: the <em>one</em> rule of a controller is that it must <em>always</em> return a <code>Response</code>.</span>
            </p>
            <div class="admonition tip" id="note-a-controller-can"><p class="admonition-title"><span class="fa fa-lightbulb"></span> Tip</p>
                <p>A controller <em>can</em> actually return something <em>other</em> than a Response,
                    but don't worry about that right now... or maybe ever.</p>
            </div>
            <h2 class="headline" id="creating-the-template"><a href="#creating-the-template" title="Permalink to this headline">Creating the
                Template</a></h2>
            <p><span class="subs-paragraph" data-start-time="110.076">Anyways, let's go create that template! </span><span class="subs-paragraph" data-start-time="113.096">Inside <code>templates/</code>, create a <code>question</code> sub-directory, </span><span class="subs-paragraph" data-start-time="117.596">then a new file called <code>show.html.twig</code>. </span><span class="subs-paragraph" data-start-time="121.896">Let's start simple: an <code>&lt;h1&gt;</code> and then <code>{{ question }}</code> to render the question <em>variable</em>. </span><span class="subs-paragraph" data-start-time="132.486">And... I'll put some extra markup below this.</span></p>
            <p></p>
            <div id="codeblock-1f01513b8b">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="1f01513b8b" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="7" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 7 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-1f01513b8b" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span>&gt;</span></span><span class="hljs-template-variable">{{ question }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml">Eventually, we'll print the full question here!</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <h2 class="headline" id="the-3-syntaxes-of-twig"><a href="#the-3-syntaxes-of-twig" title="Permalink to this headline">The 3 Syntaxes of
                Twig!</a></h2>
            <p><span class="subs-paragraph" data-start-time="136.496">We <em>just</em> wrote our first Twig code! </span><span class="subs-paragraph" data-start-time="139.616">Twig is <em>super</em> friendly: it's a plain HTML file until your write one of its <em>two</em> syntaxes.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="148.606">The first is the "say something" syntax. </span><span class="subs-paragraph" data-start-time="152.906">Anytime you want to print something, use <code>{{</code>, the thing you want to print, then <code>}}</code>. </span><span class="subs-paragraph" data-start-time="158.746">Inside the curly braces, you're writing Twig code... </span><span class="subs-paragraph" data-start-time="164.426">which is a lot like JavaScript. </span><span class="subs-paragraph" data-start-time="167.466">This prints the <code>question</code> variable. </span><span class="subs-paragraph" data-start-time="169.946">If we put quotes around it, it would print the <em>string</em> <code>question</code>. </span><span class="subs-paragraph" data-start-time="174.456">And yea, you can do more complex stuff - like the ternary operator. </span><span class="subs-paragraph" data-start-time="179.386">Again, it's <em>very</em> much like JavaScript.</span></p>
            <p><span class="subs-paragraph" data-start-time="184.026">The <em>second</em> syntax I call the "do something" syntax. </span><span class="subs-paragraph" data-start-time="188.296">It's <code>{%</code> followed by whatever you need to do, like <code>if</code> or <code>for</code> to do a loop. </span><span class="subs-paragraph" data-start-time="195.596">We'll talk more about this in a second.</span></p>
            <p><span class="subs-paragraph" data-start-time="198.006">And... that's it! </span><span class="subs-paragraph" data-start-time="199.696">You're either printing something with <code>{{</code> or <em>doing</em> something, like an <code>if</code> statement, with <code>{%</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="208.106">Ok, <em>small</em> lie, there <em>is</em> a third syntax... </span><span class="subs-paragraph" data-start-time="212.216">but it's just comments: <code>{#</code>, a comment... </span><span class="subs-paragraph" data-start-time="216.596">then <code>#}</code>.</span></p>
            <p><span class="subs-paragraph" data-start-time="216.596"></span></p>
            <div id="codeblock-ae7ce3ba5c">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="ae7ce3ba5c" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="9" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 9 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-ae7ce3ba5c" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span>&gt;</span></span><span class="hljs-template-variable">{{ question }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-comment">{# oh, I'm just a comment hiding here #}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml">Eventually, we'll print the full question here!</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="216.596">Let's see if this works! </span><span class="subs-paragraph" data-start-time="220.716">Move over refresh and... </span><span class="subs-paragraph" data-start-time="223.946">got it! If you view the HTML source, notice that there is <em>no</em> HTML layout yet. </span><span class="subs-paragraph" data-start-time="231.866">It's literally the markup from our template and nothing else. </span><span class="subs-paragraph" data-start-time="236.646">We'll add a layout in a few minutes.</span></p>
            <h2 class="headline" id="looping-with-the-for-tag"><a href="#looping-with-the-for-tag" title="Permalink to this headline">Looping with the {%
                for Tag</a></h2>
            <p><span class="subs-paragraph" data-start-time="239.916">Ok: we have a fake question. </span><span class="subs-paragraph" data-start-time="242.256">I think it deserves some fake answers! </span><span class="subs-paragraph" data-start-time="246.296">Back in the controller, up in the <code>show()</code> action, I'm going to paste in three fake answers.</span>
            </p>
            <p></p>
            <div id="codeblock-9dbcca778c">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="9dbcca778c" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="36" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 36 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-9dbcca778c" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="9dbcca778c" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="9dbcca778c" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        $answers = [</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Make sure your cat is sitting purrrfectly still 🤣'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Honestly, I like furry shoes better than MY cat'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Maybe... try saying the spell backwards?'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ];</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="33" data-code-blocks-lines-guid-value="9dbcca778c" data-code-blocks-lines-start-gap-line-value="29" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 29 - 33
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="34"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="35"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="252.606">Again, once we talked about databases, we will query the database for these. </span><span class="subs-paragraph" data-start-time="257.636">But this will work beautifully to start. </span><span class="subs-paragraph" data-start-time="260.776">Pass these into the template as a <em>second</em> variable called <code>answers</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-4847bce1ac">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="4847bce1ac" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="36" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 36 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-4847bce1ac" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="4847bce1ac" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="4847bce1ac" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        $answers = [</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Make sure your cat is sitting purrrfectly still 🤣'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Honestly, I like furry shoes better than MY cat'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Maybe... try saying the spell backwards?'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ];</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="29"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">$this</span>-&gt;render(<span class="hljs-string">'question/show.html.twig'</span>, [</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="31"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'question'</span> =&gt; ucwords(str_replace(<span class="hljs-string">'-'</span>, <span class="hljs-string">' '</span>, $slug)),</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="32"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'answers'</span> =&gt; $answers,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="33"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ]);</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="34"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="35"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="267.756">Back in the template, how can we print those? </span><span class="subs-paragraph" data-start-time="270.676">We can't just say <code>{{ answers }}</code>... </span><span class="subs-paragraph" data-start-time="275.636">because it's an array. </span><span class="subs-paragraph" data-start-time="277.856">What we <em>really</em> want to do is loop <em>over</em> that array and print each individual answer. </span><span class="subs-paragraph" data-start-time="285.316">To do that, <em>we</em> get to use our first "do something" tag! </span><span class="subs-paragraph" data-start-time="289.916">It looks like this: <code>{% for answer in answers %}</code>. </span><span class="subs-paragraph" data-start-time="294.616">And most "do something" tags also have an end tag: <code>{% endfor %}</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="299.756">Let's surround this with a <code>ul</code> and, inside the loop, say <code>&lt;li&gt;</code> and <code>{{ answer }}</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-c91fba0be4">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="c91fba0be4" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="17" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 17 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-c91fba0be4" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="c91fba0be4" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h2</span>&gt;</span>Answers<span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">ul</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">for</span></span> answer in answers %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">li</span>&gt;</span></span><span class="hljs-template-variable">{{ answer }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">li</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endfor</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">ul</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="c91fba0be4" data-code-blocks-lines-start-gap-line-value="16" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="1" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 16 - 17
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="306.596">I love that! </span><span class="subs-paragraph" data-start-time="310.676">Ok browser, reload! </span><span class="subs-paragraph" data-start-time="312.876">It works! I mean, it's so, <em>so</em>, ugly... </span><span class="subs-paragraph" data-start-time="317.426">but we'll fix that soon.</span></p>
            <h2 class="headline" id="the-twig-reference-tags-filters-functions"><a href="#the-twig-reference-tags-filters-functions" title="Permalink to this headline">The Twig
                Reference: Tags, Filters, Functions</a></h2>
            <p><span class="subs-paragraph" data-start-time="318.806">Head to <a href="https://twig.symfony.com">https://twig.symfony.com</a>. </span><span class="subs-paragraph" data-start-time="322.296">Twig is its own library with its <em>own</em> documentation. </span><span class="subs-paragraph" data-start-time="326.926">There's a lot of good stuff here... </span><span class="subs-paragraph" data-start-time="328.426">but what I <em>really</em> love is down here: the <a href="https://twig.symfony.com/doc/3.x/#reference">Twig Reference</a>.</span></p>
            <p><span class="subs-paragraph" data-start-time="334.226">See these "Tags" on the left? </span><span class="subs-paragraph" data-start-time="336.516">These are <em>all</em> of the "do something" tags that exist. </span><span class="subs-paragraph" data-start-time="341.266">Yep, it will <em>always</em> be <code>{%</code> and then <em>one</em> of these words - like <code>for</code>, <code>if</code> or <code>{% set</code>. </span><span class="subs-paragraph" data-start-time="350.666">If you try <code>{% pizza</code>, I'll think it's funny, but Twig will yell at you.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="357.146">Twig also has functions... </span><span class="subs-paragraph" data-start-time="358.846">like every language... </span><span class="subs-paragraph" data-start-time="365.376">and a cool feature called "tests", which is a bit unique. </span><span class="subs-paragraph" data-start-time="370.446">These allow you to say things like: <code>if foo is defined</code> or <code>if number is even</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="379.596">But the <em>biggest</em> and <em>coolest</em> section is for "filters". </span><span class="subs-paragraph" data-start-time="384.516">Filters are basically functions... </span><span class="subs-paragraph" data-start-time="387.186">but more hipster. </span><span class="subs-paragraph" data-start-time="388.786">Check out the <code>length</code> filter. </span><span class="subs-paragraph" data-start-time="391.516">Filters work like "pipes" on the command line: we "pipe" the <code>users</code> variable </span><span class="subs-paragraph" data-start-time="397.256">into the <code>length</code> filter, which counts it. </span><span class="subs-paragraph" data-start-time="400.526">The value goes from left to right. </span><span class="subs-paragraph" data-start-time="403.056">Filters are really functions... </span><span class="subs-paragraph" data-start-time="405.156">with a friendlier syntax.</span></p>
            <p><span class="subs-paragraph" data-start-time="407.966">Let's use this filter to print out the <em>number</em> of answers. </span><span class="subs-paragraph" data-start-time="411.766">I'll add some parenthesis, then <code>{{ answers|length }}</code>. </span><span class="subs-paragraph" data-start-time="418.726">When we try that... </span><span class="subs-paragraph" data-start-time="421.086">super nice!</span></p>
            <p></p>
            <div id="codeblock-136272c6c0">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="136272c6c0" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="17" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 17 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-136272c6c0" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="136272c6c0" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 7
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h2</span>&gt;</span>Answers </span><span class="hljs-template-variable">{{ answers|<span class="hljs-keyword">length</span> }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="136272c6c0" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="1" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 17
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <h2 class="headline" id="twig-template-inheritance-extends"><a href="#twig-template-inheritance-extends" title="Permalink to this headline">Twig
                Template Inheritance: extends</a></h2>
            <p><span class="subs-paragraph" data-start-time="422.616">At this point, you're <em>well</em> on your way to being a Twig pro. </span><span class="subs-paragraph" data-start-time="428.526">There's just <em>one</em> last big feature we need to talk about, </span><span class="subs-paragraph" data-start-time="431.956">and it's a good one: template inheritance.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="435.776">Most of our pages will share an HTML layout. </span><span class="subs-paragraph" data-start-time="438.876">Right now, we don't have <em>any</em> HTML structure. </span><span class="subs-paragraph" data-start-time="442.706">To give it some, at the <em>top</em> of the template, add <code>{% extends 'base.html.twig' %}</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-5db9f912d5">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="5db9f912d5" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="19" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 19 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-5db9f912d5" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">extends</span></span> 'base.html.twig' %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span>&gt;</span></span><span class="hljs-template-variable">{{ question }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="19" data-code-blocks-lines-guid-value="5db9f912d5" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="1" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 19
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="452.956">This tells Twig that we want to use this <code>base.html.twig</code> template as our layout. </span><span class="subs-paragraph" data-start-time="459.646">This file is <em>super</em> basic right now, but it's <em>ours</em> to customize - and we will soon.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="465.856">But if you refresh the page... </span><span class="subs-paragraph" data-start-time="468.326">hide! Huge error!</span></p>
            <blockquote><p><span class="subs-paragraph" data-start-time="471.016">A template that extends another one cannot include content outside Twig blocks.</span>
            </p></blockquote>
            <p><span class="subs-paragraph" data-start-time="477.406">When you add <code>extends</code> to a template, you're saying that you want the content </span><span class="subs-paragraph" data-start-time="481.856">from this template to go <em>inside</em> of <code>base.html.twig</code>. </span><span class="subs-paragraph" data-start-time="487.356">But... where? </span><span class="subs-paragraph" data-start-time="489.056">Should Twig put it all the way on top? </span><span class="subs-paragraph" data-start-time="491.646">On the bottom? </span><span class="subs-paragraph" data-start-time="492.976">Somewhere in the middle? </span><span class="subs-paragraph" data-start-time="494.716">Twig doesn't know!</span></p>
            <p><span class="subs-paragraph" data-start-time="496.396">I'm sure you already noticed these <code>block</code> things, like <code>stylesheets</code>, <code>title</code> and <code>body</code>. </span><span class="subs-paragraph" data-start-time="502.766">Blocks are "holes" that a child template can put content <em>into</em>. </span><span class="subs-paragraph" data-start-time="508.766">We can't <em>just</em> extend <code>base.html.twig</code>: we need to tell it which <em>block</em> the content should go into. </span><span class="subs-paragraph" data-start-time="516.976">The <code>body</code> block is a perfect spot.</span></p>
            <p><span class="subs-paragraph" data-start-time="520.036">How do we do this? </span><span class="subs-paragraph" data-start-time="521.616">By <em>overriding</em> the block. </span><span class="subs-paragraph" data-start-time="526.096">Above the content add <code>{% block body %}</code>, and after, <code>{% endblock %}</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-e74ca95c2e">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="e74ca95c2e" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="21" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 21 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-e74ca95c2e" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">extends</span></span> 'base.html.twig' %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> body %}</span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="18" data-code-blocks-lines-guid-value="e74ca95c2e" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 18
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="21" data-code-blocks-lines-guid-value="e74ca95c2e" data-code-blocks-lines-start-gap-line-value="20" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="1" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 20 - 21
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="534.196">Try it now. </span><span class="subs-paragraph" data-start-time="536.256">It works! It doesn't look like much yet... </span><span class="subs-paragraph" data-start-time="540.096">because our base layout is so simple, but if you check out the page source, </span><span class="subs-paragraph" data-start-time="544.386">we <em>do</em> have the basic HTML structure.</span></p>
            <h2 class="headline" id="adding-removing-changing-blocks"><a href="#adding-removing-changing-blocks" title="Permalink to this headline">Adding,
                Removing, Changing Blocks?</a></h2>
            <p><span class="subs-paragraph" data-start-time="548.316">By the way, these blocks in <code>base.html.twig</code> aren't special: you can rename them, </span><span class="subs-paragraph" data-start-time="554.396">move them around, add more or remove some. </span><span class="subs-paragraph" data-start-time="557.796">The more blocks you add, the more flexibility your "child" templates have </span><span class="subs-paragraph" data-start-time="562.536">to put content into different spots.</span></p>
            <p><span class="subs-paragraph" data-start-time="565.406">Most of the existing blocks are empty... </span><span class="subs-paragraph" data-start-time="567.896">but a block <em>can</em> define <em>default</em> content... </span><span class="subs-paragraph" data-start-time="571.546">like the <code>title</code> block. </span><span class="subs-paragraph" data-start-time="573.856">See this <code>Welcome</code>? </span><span class="subs-paragraph" data-start-time="575.546">No surprise, that's the current <code>title</code> of the page.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="579.446">Because this is surrounded by a block, we can <em>override</em> that in any template. </span><span class="subs-paragraph" data-start-time="585.006">Check it out: anywhere in <code>show.html.twig</code>, add <code>{% block title %}</code>, Question, </span><span class="subs-paragraph" data-start-time="593.536">print the question, then <code>{% endblock %}</code>.</span></p>
            <p></p>
            <div id="codeblock-21972d43f6">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="21972d43f6" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="23" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 23 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-21972d43f6" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">extends</span></span> 'base.html.twig' %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> title %}</span><span class="xml">Question: </span><span class="hljs-template-variable">{{ question }}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> body %}</span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="20" data-code-blocks-lines-guid-value="21972d43f6" data-code-blocks-lines-start-gap-line-value="6" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 6 - 20
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="23" data-code-blocks-lines-guid-value="21972d43f6" data-code-blocks-lines-start-gap-line-value="22" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="1" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 22 - 23
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="597.496">This time when we reload... </span><span class="subs-paragraph" data-start-time="599.516">we have a <em>new</em> title!</span></p>
            <p><span class="subs-paragraph" data-start-time="602.586">Ok, with Twig behind us, let's look at one of the <em>killer</em> features of Symfony... </span><span class="subs-paragraph" data-start-time="607.846">and your new best friend for debugging: the Symfony profiler.</span>
            </p>
        </div>
    </div>
</div>