<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.056">The page we're looking at right now... </span><span class="subs-paragraph" data-start-time="3.106">which is super fun... </span><span class="subs-paragraph" data-start-time="4.766">and even changes colors... </span><span class="subs-paragraph" data-start-time="6.996">is <em>just</em> here to say "Hello!". </span><span class="subs-paragraph" data-start-time="9.716">Symfony is rendering this because, in reality, our app doesn't have <em>any</em> real pages yet. </span><span class="subs-paragraph" data-start-time="16.866">Let's change that.</span></p>
            <h2 class="headline" id="route-controller-page"><a href="#route-controller-page" title="Permalink to this headline">Route + Controller =
                Page</a></h2>
            <p><span class="subs-paragraph" data-start-time="18.296">Every web framework... </span><span class="subs-paragraph" data-start-time="20.106">in <em>any</em> language... </span><span class="subs-paragraph" data-start-time="21.476">has the same main job: to give you a route &amp; controller system: </span><span class="subs-paragraph" data-start-time="26.906">a 2-step system to build pages. </span><span class="subs-paragraph" data-start-time="30.576">A route defines the URL of the page and the controller is where we write PHP code to <em>build</em> </span><span class="subs-paragraph" data-start-time="38.356">that page, like the HTML or JSON.</span></p>
            <p><span class="subs-paragraph" data-start-time="42.226">Open up <code>config/routes.yaml</code>:</span></p>
            <p></p>
            <div id="codeblock-4ab87bc059">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="4ab87bc059" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="4" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 4 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-4ab87bc059" title="config/routes.yaml">config/routes.yaml</a>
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-comment">#    controller: App\Controller\DefaultController::index</span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="45.666">Hey! We already have an example! </span><span class="subs-paragraph" data-start-time="49.016">Uncomment that. </span><span class="subs-paragraph" data-start-time="51.016">If you're not familiar with YAML, it's super friendly: </span><span class="subs-paragraph" data-start-time="54.506">it's a key-value config format that's separated by colons. </span><span class="subs-paragraph" data-start-time="60.066">Indentation is also important.</span></p>
            <p><span class="subs-paragraph" data-start-time="62.826">This creates a single route whose URL is <code>/</code>. The controller points </span><span class="subs-paragraph" data-start-time="68.656">to a <em>function</em> that will <em>build</em> this page... </span><span class="subs-paragraph" data-start-time="72.596">really, it points to a method on a class. </span><span class="subs-paragraph" data-start-time="76.236">Overall, this route says:</span></p>
            <blockquote><p><span class="subs-paragraph" data-start-time="76.236">when the user goes to the homepage, </span><span class="subs-paragraph" data-start-time="80.786">please execute the <code>index</code> method on the <code>DefaultController</code> class.</span>
            </p></blockquote>
            <p><span class="subs-paragraph" data-start-time="86.066">Oh, and you can ignore that <code>index</code> key at the top of the YAML: </span><span class="subs-paragraph" data-start-time="90.106">that's an internal name for the route... </span><span class="subs-paragraph" data-start-time="92.186">and it's not important yet.</span></p>
            <h2 class="headline" id="our-app"><a href="#our-app" title="Permalink to this headline">Our App</a></h2>
            <p><span class="subs-paragraph" data-start-time="94.966">The project we're building is called "Cauldron Overflow". </span><span class="subs-paragraph" data-start-time="99.306">We <em>originally</em> wanted to create a site where developers could ask questions </span><span class="subs-paragraph" data-start-time="104.416">and other developers answered them but... </span><span class="subs-paragraph" data-start-time="107.336">someone beat us to it... </span><span class="subs-paragraph" data-start-time="109.326">by... like 10 years. </span><span class="subs-paragraph" data-start-time="111.466">So like all impressive startups, we're pivoting! </span><span class="subs-paragraph" data-start-time="116.386">We've noticed a lot of wizards accidentally blowing themselves up... </span><span class="subs-paragraph" data-start-time="121.166">or conjuring fire-breathing dragons when they meant </span><span class="subs-paragraph" data-start-time="125.406">to create a small fire for roasting marshmallows. </span><span class="subs-paragraph" data-start-time="129.496">And so... Cauldron Overflow is here to become <em>the</em> place for witches and wizards to ask </span><span class="subs-paragraph" data-start-time="135.996">and answer questions about magical misadventures.</span></p>
            <h2 class="headline" id="creating-a-controller"><a href="#creating-a-controller" title="Permalink to this headline">Creating a
                Controller</a></h2>
            <p><span class="subs-paragraph" data-start-time="140.456">On the homepage, we will eventually list some of the most recent questions. </span><span class="subs-paragraph" data-start-time="145.476">So let's change the controller class to <code>QuestionController</code> and the method to <code>homepage</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-b54cc0bccb">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="b54cc0bccb" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="4" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 4 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-b54cc0bccb" title="config/routes.yaml">config/routes.yaml</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-attr">index:</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">path:</span> <span class="hljs-string">/</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">controller:</span> <span class="hljs-string">App\Controller\QuestionController::homepage</span></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="151.846">Ok, route done: it defines the URL and points to the controller that will build the page. </span><span class="subs-paragraph" data-start-time="159.306">Now... we need to create that controller! </span><span class="subs-paragraph" data-start-time="162.996">Inside the <code>src/</code> directory, there's already a <code>Controller/</code> directory... </span><span class="subs-paragraph" data-start-time="166.896">but it's empty. </span><span class="subs-paragraph" data-start-time="168.696">I'll right click on this and select "New PHP class". </span><span class="subs-paragraph" data-start-time="172.536">Call it <code>QuestionController</code>.</span></p>
            <h2 class="headline" id="namespaces-amp-the-src-directory"><a href="#namespaces-amp-the-src-directory" title="Permalink to this headline">Namespaces
                &amp; the src/ Directory</a></h2>
            <p><span class="subs-paragraph" data-start-time="175.006">Ooh, check this out. </span><span class="subs-paragraph" data-start-time="176.576">It pre-filled the <em>namespace</em>! </span><span class="subs-paragraph" data-start-time="179.096">That's awesome! </span><span class="subs-paragraph" data-start-time="181.086">This is thanks to the Composer PhpStorm configuration we did in the last chapter.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="187.206">Here's the deal: every class we create in the <code>src/</code> directory will need a namespace. </span><span class="subs-paragraph" data-start-time="193.706">And... for reasons that aren't super important, </span><span class="subs-paragraph" data-start-time="197.036">the namespace must be <code>App\</code> followed whatever directory the file lives in. </span><span class="subs-paragraph" data-start-time="203.446">Because we're creating this file in the <code>Controller/</code> directory, </span><span class="subs-paragraph" data-start-time="206.976">its namespace must be <code>App\Controller</code>. </span><span class="subs-paragraph" data-start-time="210.986">PhpStorm will pre-fill this every time.</span></p>
            <p></p>
            <div id="codeblock-7dbf5d18ac">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="7dbf5d18ac" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="14" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 14 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-7dbf5d18ac" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="2" data-code-blocks-lines-guid-value="7dbf5d18ac" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 2
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">namespace</span> <span class="hljs-title">App</span>\<span class="hljs-title">Controller</span>;</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="6" data-code-blocks-lines-guid-value="7dbf5d18ac" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 6
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="12" data-code-blocks-lines-guid-value="7dbf5d18ac" data-code-blocks-lines-start-gap-line-value="9" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 9 - 12
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="214.426">Perfect! Now, because in <code>routes.yaml</code> we decided to call the method <code>homepage</code>, </span><span class="subs-paragraph" data-start-time="221.076">create that here: <code>public function homepage()</code>.</span></p>
            <p></p>
            <div id="codeblock-a74e0fbea7">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="a74e0fbea7" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="14" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 14 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-a74e0fbea7" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="2" data-code-blocks-lines-guid-value="a74e0fbea7" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 2
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">namespace</span> <span class="hljs-title">App</span>\<span class="hljs-title">Controller</span>;</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="6" data-code-blocks-lines-guid-value="a74e0fbea7" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 6
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">homepage</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="11" data-code-blocks-lines-guid-value="a74e0fbea7" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 11
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <h2 class="headline" id="controllers-return-a-response"><a href="#controllers-return-a-response" title="Permalink to this headline">Controllers
                Return a Response</a></h2>
            <p><span class="subs-paragraph" data-start-time="224.886">And.. congratulations! </span><span class="subs-paragraph" data-start-time="227.176">You are inside of a controller function, which is also sometimes called an "action"... </span><span class="subs-paragraph" data-start-time="233.286">to confuse things. </span><span class="subs-paragraph" data-start-time="235.376">Our job here is simple: to build the page. </span><span class="subs-paragraph" data-start-time="239.806">We can write <em>any</em> code we need to do that - like to make database queries, cache things, </span><span class="subs-paragraph" data-start-time="245.696">perform API calls, mine cryptocurrencies... </span><span class="subs-paragraph" data-start-time="249.096">whatever. The <em>only</em> rule is that a controller function <em>must</em> return a Symfony <code>Response</code> object.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="256.126">Say <code>return new Response()</code>. </span><span class="subs-paragraph" data-start-time="259.246">PhpStorm tries to auto-complete this... </span><span class="subs-paragraph" data-start-time="261.896">but there are <em>multiple</em> <code>Response</code> classes in our app. </span><span class="subs-paragraph" data-start-time="265.686">The one we want is from <code>Symfony\Component\HttpFoundation</code>. </span><span class="subs-paragraph" data-start-time="270.966">HttpFoundation is one of the most important parts - or "components" - in Symfony. </span><span class="subs-paragraph" data-start-time="277.456">Hit tab to auto-complete it.</span></p>
            <p><span class="subs-paragraph" data-start-time="279.636">But stop! Did you see that? </span><span class="subs-paragraph" data-start-time="282.166">Because we let PhpStorm auto-complete that class for us, it wrote <code>Response</code>, </span><span class="subs-paragraph" data-start-time="287.576">but it <em>also</em> added the <code>use</code> statement for this class at the top of the file! </span><span class="subs-paragraph" data-start-time="292.756">That is one of the <em>best</em> features of PhpStorm and I'm going to use it a <em>lot</em>. </span><span class="subs-paragraph" data-start-time="298.896">You will <em>constantly</em> see me type a class and allow PhpStorm to auto-complete it </span><span class="subs-paragraph" data-start-time="304.346">so that it adds the <code>use</code> statement to the top of the file for me.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="308.666">Inside <code>new Response()</code>, add some text:</span>
            </p>
            <blockquote><p><span class="subs-paragraph" data-start-time="308.666">What a bewitching controller we have conjured!</span>
            </p></blockquote>
            <p></p>
            <div id="codeblock-b1af94625a">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="b1af94625a" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="14" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 14 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-b1af94625a" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="2" data-code-blocks-lines-guid-value="b1af94625a" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 1 - 2
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">namespace</span> <span class="hljs-title">App</span>\<span class="hljs-title">Controller</span>;</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">Symfony</span>\<span class="hljs-title">Component</span>\<span class="hljs-title">HttpFoundation</span>\<span class="hljs-title">Response</span>;</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">QuestionController</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">homepage</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">new</span> Response(<span class="hljs-string">'What a bewitching controller we have conjured!'</span>);</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="315.206">And... done! </span><span class="subs-paragraph" data-start-time="316.676">We just created our first page! </span><span class="subs-paragraph" data-start-time="319.506">Let's try it! </span><span class="subs-paragraph" data-start-time="320.866">When we go to the homepage, it should execute our controller function... </span><span class="subs-paragraph" data-start-time="324.966">which returns the message.</span></p>
            <p><span class="subs-paragraph" data-start-time="326.876">Find your browser. </span><span class="subs-paragraph" data-start-time="328.006">We're already on the homepage... </span><span class="subs-paragraph" data-start-time="329.576">so just refresh. </span><span class="subs-paragraph" data-start-time="332.196">Say hello to our <em>very</em> first page. </span><span class="subs-paragraph" data-start-time="335.246">I know, it's not much to look at yet, but we've already covered the most <em>foundational</em> part </span><span class="subs-paragraph" data-start-time="341.786">of Symfony: the route and controller system.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="345.316">Next, let's make our route fancier by using something called annotations. </span><span class="subs-paragraph" data-start-time="350.886">We'll also create a second page with a route that matches a <em>wildcard</em> path.</span>
            </p>
        </div>
    </div>
</div>