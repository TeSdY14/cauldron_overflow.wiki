<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.036">Creating a route in YAML that points to a controller function is pretty simple. </span><span class="subs-paragraph" data-start-time="5.596">But there's an even <em>easier</em> way to create routes... </span><span class="subs-paragraph" data-start-time="8.846">and I <em>love</em> it. </span><span class="subs-paragraph" data-start-time="10.996">It's called: annotations.</span></p>
            <p><span class="subs-paragraph" data-start-time="12.666">First, comment-out the YAML route. </span><span class="subs-paragraph" data-start-time="16.816">Basically, remove it entirely. </span><span class="subs-paragraph" data-start-time="19.386">To prove it's not working, refresh the homepage. </span><span class="subs-paragraph" data-start-time="22.126">Yep! It's back to the welcome page.</span></p>
            <p></p>
            <div id="codeblock-6249b6bc32">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="6249b6bc32" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="4" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 4 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-6249b6bc32" title="config/routes.yaml">config/routes.yaml</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-comment">#index:</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-comment">#    path: /</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-comment">#    controller: App\Controller\QuestionController::homepage</span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <h2 class="headline" id="installing-annotations-support"><a href="#installing-annotations-support" title="Permalink to this headline">Installing
                Annotations Support</a></h2>
            <p><span class="subs-paragraph" data-start-time="24.866">Annotations are a special config format... </span><span class="subs-paragraph" data-start-time="27.976">and support for annotations is <em>not</em> something that comes standard in our tiny Symfony app. </span><span class="subs-paragraph" data-start-time="34.576">And... that's fine! </span><span class="subs-paragraph" data-start-time="36.656">In fact, that's the <em>whole</em> philosophy of Symfony: start small and add features when you need them.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="43.556">To add annotations support, we'll use Composer to require a new package. </span><span class="subs-paragraph" data-start-time="48.806">If you don't have Composer installed already, go to <a href="https://getcomposer.org">https://getcomposer.org</a>.</span></p>
            <p><span class="subs-paragraph" data-start-time="52.856">Once you <em>do</em>, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="52.856">composer require annotations</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="52.856">If you're familiar with composer, </span><span class="subs-paragraph" data-start-time="58.956">that package name might look strange. </span><span class="subs-paragraph" data-start-time="62.696">And in reality, it installed a totally <em>different</em> package: <code>sensio/framework-extra-bundle</code>. </span><span class="subs-paragraph" data-start-time="70.766">Near the bottom of the command, it mentions something about two recipes. </span><span class="subs-paragraph" data-start-time="75.876">We'll talk about what's going on soon: it's part of what makes Symfony special.</span>
            </p>
            <h2 class="headline" id="adding-a-route-annotation"><a href="#adding-a-route-annotation" title="Permalink to this headline">Adding a Route
                Annotation</a></h2>
            <p><span class="subs-paragraph" data-start-time="82.336">Anyways, now that annotations support is installed, </span><span class="subs-paragraph" data-start-time="85.966">we can re-add our route via annotations. </span><span class="subs-paragraph" data-start-time="89.816">What does that mean? </span><span class="subs-paragraph" data-start-time="91.706">Above your controller function, say <code>/**</code> and hit enter to create a PHPDoc section. </span><span class="subs-paragraph" data-start-time="99.566">Then say <code>@Route</code> and auto-complete the one from the Routing component. </span><span class="subs-paragraph" data-start-time="105.696">Just like before, PhpStorm added the <code>use</code> statement at the top of the class automatically.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="112.056">Inside the parentheses, say <code>"/"</code>.</span></p>
            <p></p>
            <div id="codeblock-8f140f527a">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="8f140f527a" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="18" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 18 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-8f140f527a" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="5" data-code-blocks-lines-guid-value="8f140f527a" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 5
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">Symfony</span>\<span class="hljs-title">Component</span>\<span class="hljs-title">Routing</span>\<span class="hljs-title">Annotation</span>\<span class="hljs-title">Route</span>;</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-comment">/**</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">* <span class="hljs-doctag">@Route</span>("/")</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">*/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">homepage</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="15" data-code-blocks-lines-guid-value="8f140f527a" data-code-blocks-lines-start-gap-line-value="15" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 15
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="113.866">That's it! </span><span class="subs-paragraph" data-start-time="114.506">When the user goes to the homepage, it will execute the function right below this. </span><span class="subs-paragraph" data-start-time="124.256">I <em>love</em> annotations because they're simple to read and keep the route </span><span class="subs-paragraph" data-start-time="128.866">and controller right next to each other. </span><span class="subs-paragraph" data-start-time="132.276">And yes... </span><span class="subs-paragraph" data-start-time="133.366">annotations are <em>literally</em> configuration inside PHP comments. </span><span class="subs-paragraph" data-start-time="138.666">If you don't like them, you can always use YAML or XML instead: Symfony is super flexible. </span><span class="subs-paragraph" data-start-time="145.676">From a performance standpoint, all the formats are the same.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="149.946">Now when we refresh the homepage... </span><span class="subs-paragraph" data-start-time="151.806">we're back!</span></p>
            <h2 class="headline" id="a-second-route-and-controller"><a href="#a-second-route-and-controller" title="Permalink to this headline">A Second Route
                and Controller</a></h2>
            <p><span class="subs-paragraph" data-start-time="154.006">This page will eventually list some recently-asked questions. </span><span class="subs-paragraph" data-start-time="158.516">When you click on a specific question, it will need its <em>own</em> page. </span><span class="subs-paragraph" data-start-time="163.706">Let's create a second route and controller for that. </span><span class="subs-paragraph" data-start-time="166.066">How? By creating a second method. </span><span class="subs-paragraph" data-start-time="168.926">How about: <code>public function show()</code>.</span></p>
            <p></p>
            <div id="codeblock-fe1ec280ee">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="fe1ec280ee" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="26" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 26 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-fe1ec280ee" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="fe1ec280ee" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="20" data-code-blocks-lines-guid-value="fe1ec280ee" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 20
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="23" data-code-blocks-lines-guid-value="fe1ec280ee" data-code-blocks-lines-start-gap-line-value="23" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 23
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="173.816">Above this, add <code>@Route()</code> and set the URL to, how about, </span><span class="subs-paragraph" data-start-time="180.526"><code>/questions/how-to-tie-my-shoes-with-magic</code>. </span><span class="subs-paragraph" data-start-time="185.246">That would be awesome!</span></p>
            <p></p>
            <div id="codeblock-6a6c0c73d5">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="6a6c0c73d5" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="26" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 26 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-6a6c0c73d5" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="6a6c0c73d5" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="6a6c0c73d5" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 17
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-comment">/**</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">* <span class="hljs-doctag">@Route</span>("/questions/how-to-tie-my-shoes-with-magic")</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">*/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="23" data-code-blocks-lines-guid-value="6a6c0c73d5" data-code-blocks-lines-start-gap-line-value="23" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 23
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="187.256">Inside, just like last time, return a new <code>Response</code>: the one from <code>HttpFoundation</code>.</span>
            </p>
            <blockquote><p><span class="subs-paragraph" data-start-time="194.936">Future page to show a question</span>
            </p></blockquote>
            <p><span class="subs-paragraph" data-start-time="194.936"></span></p>
            <div id="codeblock-7b17b4ef63">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="7b17b4ef63" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="26" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 26 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-7b17b4ef63" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="7b17b4ef63" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="7b17b4ef63" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 17
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-comment">/**</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">* <span class="hljs-doctag">@Route</span>("/questions/how-to-tie-my-shoes-with-magic")</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">*/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">new</span> Response(<span class="hljs-string">'Future page to show a question!'</span>);</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="194.936">Let's try it! </span><span class="subs-paragraph" data-start-time="199.696">Copy the URL, move over to your browser, paste and... </span><span class="subs-paragraph" data-start-time="204.716">it works! We just created a <em>second</em> page... </span><span class="subs-paragraph" data-start-time="208.656">in less than a minute.</span></p>
            <h2 class="headline" id="the-front-controller-working-behind-the-scenes"><a href="#the-front-controller-working-behind-the-scenes" title="Permalink to this headline">The Front
                Controller: Working Behind-the-Scenes</a></h2>
            <p><span class="subs-paragraph" data-start-time="210.736">By the way, no matter what URL we go to - like this one or the homepage - </span><span class="subs-paragraph" data-start-time="215.966">the PHP file that our web server is executing is <code>index.php</code>. </span><span class="subs-paragraph" data-start-time="221.336">It's as <em>if</em> we are going to <code>/index.php/questions/how-to-tie-my-shoes-with-magic</code>. </span><span class="subs-paragraph" data-start-time="229.276">The only reason you don't <em>need</em> to have <code>index.php</code> in the URL is </span><span class="subs-paragraph" data-start-time="234.646">because our local web server is configured to execute <code>index.php</code> automatically. </span><span class="subs-paragraph" data-start-time="241.166">On production, your Nginx or Apache config will do the same. </span><span class="subs-paragraph" data-start-time="245.536">Check the Symfony docs to learn how.</span></p>
            <h2 class="headline" id="a-wildcard-route"><a href="#a-wildcard-route" title="Permalink to this headline">A
                Wildcard Route</a></h2>
            <p><span class="subs-paragraph" data-start-time="248.316">Eventually, we're going to have a database <em>full</em> of questions. </span><span class="subs-paragraph" data-start-time="252.296">And so, no, we are <em>not</em> going to manually create one route per question. </span><span class="subs-paragraph" data-start-time="258.986">Instead, we can make this route smarter. </span><span class="subs-paragraph" data-start-time="262.336">Replace the <code>how-to-tie-my-shoes-with-magic</code> part with <code>{slug}</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="267.496">When you have something between curly braces in a route, it becomes a <em>wildcard</em>. </span><span class="subs-paragraph" data-start-time="276.446">This route now matches <code>/questions/ANYTHING</code>. </span><span class="subs-paragraph" data-start-time="281.006">The name <code>{slug}</code> is not important: we could have used anything... </span><span class="subs-paragraph" data-start-time="285.236">like <code>{slugulusErecto}</code>! </span><span class="subs-paragraph" data-start-time="288.326">That makes no difference.</span></p>
            <p><span class="subs-paragraph" data-start-time="290.326">But <em>whatever</em> we call this wildcard - like <code>{slug}</code> - we are now <em>allowed</em> to have an argument </span><span class="subs-paragraph" data-start-time="298.186">to our controller with the same <em>name</em>: <code>$slug</code>... </span><span class="subs-paragraph" data-start-time="303.346">which will be set to whatever that part of the URL is.</span>
            </p>
            <p></p>
            <div id="codeblock-d16dfb89a7">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="d16dfb89a7" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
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
                            <a href="#codeblock-d16dfb89a7" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="d16dfb89a7" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="d16dfb89a7" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 17
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-comment">/**</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">* <span class="hljs-doctag">@Route</span>("/questions/{slug}")</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">*/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="26" data-code-blocks-lines-guid-value="d16dfb89a7" data-code-blocks-lines-start-gap-line-value="23" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 23 - 26
                            </td>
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
            <p><span class="subs-paragraph" data-start-time="307.946">Let's use that to make our page fancier! </span><span class="subs-paragraph" data-start-time="310.266">Let's use <code>sprintf()</code>, say "the" question and add a <code>%s</code> placeholder. </span><span class="subs-paragraph" data-start-time="321.076">Pass <code>$slug</code> for that placeholder.</span></p>
            <p></p>
            <div id="codeblock-4b1f6f7659">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="4b1f6f7659" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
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
                            <a href="#codeblock-4b1f6f7659" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="4b1f6f7659" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="17" data-code-blocks-lines-guid-value="4b1f6f7659" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 17
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-comment">/**</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">* <span class="hljs-doctag">@Route</span>("/questions/{slug}")</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">     <span class="hljs-comment">*/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">new</span> Response(sprintf(</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-string">'Future page to show the question "%s"!'</span>,</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            $slug</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ));</span></td>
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
            <p><span class="subs-paragraph" data-start-time="323.926">Sweet! Move over, refresh and... </span><span class="subs-paragraph" data-start-time="327.296">love it! Change the URL to <code>/questions/accidentally-turned-cat-into-furry-shoes</code> and... </span><span class="subs-paragraph" data-start-time="337.956">that works too.</span></p>
            <p><span class="subs-paragraph" data-start-time="338.706">In the future, we'll use the <code>$slug</code> to query the database for the question. </span><span class="subs-paragraph" data-start-time="344.276">But since we're not there yet, I'll use <code>str_replace()</code> ... </span><span class="subs-paragraph" data-start-time="351.226">and <code>ucwords()</code> to make this <em>just</em> a little more elegant. </span><span class="subs-paragraph" data-start-time="357.306">It's still early, but the page is <em>starting</em> come alive!</span>
            </p>
            <p></p>
            <div id="codeblock-497e56f24a">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="497e56f24a" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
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
                            <a href="#codeblock-497e56f24a" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="7" data-code-blocks-lines-guid-value="497e56f24a" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="20" data-code-blocks-lines-guid-value="497e56f24a" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 20
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">show</span><span class="hljs-params">($slug)</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">new</span> Response(sprintf(</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="24" data-code-blocks-lines-guid-value="497e56f24a" data-code-blocks-lines-start-gap-line-value="24" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 24
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            ucwords(str_replace(<span class="hljs-string">'-'</span>, <span class="hljs-string">' '</span>, $slug))</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        ));</span></td>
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
            <p><span class="subs-paragraph" data-start-time="361.376">Next, our new app is hiding a secret! </span><span class="subs-paragraph" data-start-time="364.696">A little command-line executable that's <em>filled</em> with goodies.</span>
            </p>
        </div>
    </div>
</div>