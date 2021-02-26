<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.146">Unless you're building a pure API - and we <em>will</em> talk about returning JSON later </span><span class="subs-paragraph" data-start-time="6.296">in this tutorial - you're going to need to write some HTML. </span><span class="subs-paragraph" data-start-time="9.806">And... putting text or HTML in a controller like this is... </span><span class="subs-paragraph" data-start-time="14.826">ugly.</span></p>
            <p><span class="subs-paragraph" data-start-time="14.826">No worries! </span><span class="subs-paragraph" data-start-time="17.246">Symfony has <em>great</em> integration with an <em>incredible</em> template library called Twig. </span><span class="subs-paragraph" data-start-time="23.566">There's just one problem: our Symfony app is <em>so</em> small that Twig isn't even installed yet! </span><span class="subs-paragraph" data-start-time="30.746">Ah, but that's not <em>really</em> a problem... </span><span class="subs-paragraph" data-start-time="33.746">thanks to the recipe system.</span></p>
            <h2 class="headline" id="installing-twig"><a href="#installing-twig" title="Permalink to this headline">Installing
                Twig</a></h2>
            <p><span class="subs-paragraph" data-start-time="35.356">Head back to <a href="https://flex.symfony.com">https://flex.symfony.com</a> and search for "template". </span><span class="subs-paragraph" data-start-time="40.246">There it is! </span><span class="subs-paragraph" data-start-time="41.376">Apparently Symfony's recommended "template" library is something called <code>twig-pack</code>. </span><span class="subs-paragraph" data-start-time="47.946">Let's install it!</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="47.946">composer require template</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="49.536">This installs a few packages... </span><span class="subs-paragraph" data-start-time="56.906">and yea! 2 recipes! </span><span class="subs-paragraph" data-start-time="60.676">Let's see what they did:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="60.676">git status</span></div></code></pre>
            </div>
            <h2 class="headline" id="checking-out-the-recipe-changes"><a href="#checking-out-the-recipe-changes" title="Permalink to this headline">Checking out
                the Recipe Changes</a></h2>
            <p><span class="subs-paragraph" data-start-time="60.676">Whoa, awesome. </span><span class="subs-paragraph" data-start-time="65.116">Okay: we expected changes to <code>composer.json</code>, <code>composer.lock</code> and <code>symfony.lock</code>. </span><span class="subs-paragraph" data-start-time="71.666">Everything <em>else</em> was done by those recipes.</span>
            </p>
            <h2 class="headline" id="what-are-bundles"><a href="#what-are-bundles" title="Permalink to this headline">What
                are Bundles?</a></h2>
            <p><span class="subs-paragraph" data-start-time="75.366">Let's look at <code>bundles.php</code> first:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="75.366">git diff config/bundles.php</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="77.856">Interesting: it added two lines. </span><span class="subs-paragraph" data-start-time="85.566">Go open that: <code>config/bundles.php</code>.</span></p>
            <p></p>
            <div id="codeblock-4dc1ee719f">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="4dc1ee719f" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="9" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 9 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-4dc1ee719f" title="config/bundles.php">config/bundles.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="2" data-code-blocks-lines-guid-value="4dc1ee719f" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">return</span> [</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    Symfony\Bundle\FrameworkBundle\FrameworkBundle::class =&gt; [<span class="hljs-string">'all'</span> =&gt; <span class="hljs-keyword">true</span>],</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    Sensio\Bundle\FrameworkExtraBundle\SensioFrameworkExtraBundle::class =&gt; [<span class="hljs-string">'all'</span> =&gt; <span class="hljs-keyword">true</span>],</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    Symfony\Bundle\TwigBundle\TwigBundle::class =&gt; [<span class="hljs-string">'all'</span> =&gt; <span class="hljs-keyword">true</span>],</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    Twig\Extra\TwigExtraBundle\TwigExtraBundle::class =&gt; [<span class="hljs-string">'all'</span> =&gt; <span class="hljs-keyword">true</span>],</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">];</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="90.516">A "bundle" is a Symfony <em>plugin</em>. </span><span class="subs-paragraph" data-start-time="94.066">Pretty commonly, when you want to add a new feature to your app, you'll install a bundle. </span><span class="subs-paragraph" data-start-time="99.996">And when you install a bundle, you need to <em>enable</em> it in your application. </span><span class="subs-paragraph" data-start-time="105.426">A long time ago, doing this was manual. </span><span class="subs-paragraph" data-start-time="108.926">But thanks to Symfony Flex, whenever you install a Symfony bundle, </span><span class="subs-paragraph" data-start-time="112.896">it automatically updates this to enable it for you. </span><span class="subs-paragraph" data-start-time="117.086">So... now that we've talked about this file, </span><span class="subs-paragraph" data-start-time="120.376">you'll probably <em>never</em> need to think about it again.</span>
            </p>
            <h2 class="headline" id="the-templates-directory-and-config"><a href="#the-templates-directory-and-config" title="Permalink to this headline">The
                templates/ Directory and Config</a></h2>
            <p><span class="subs-paragraph" data-start-time="124.036">The recipe <em>also</em> added a <code>templates/</code> directory. </span><span class="subs-paragraph" data-start-time="127.456">So if you were wondering where your templates are supposed to live... </span><span class="subs-paragraph" data-start-time="132.046">the recipe kinda answered that question! </span><span class="subs-paragraph" data-start-time="135.246">It also added a <code>base.html.twig</code> layout file that we'll talk about soon.</span>
            </p>
            <p></p>
            <div id="codeblock-f9e2431ee2">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="f9e2431ee2" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="13" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 13 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-f9e2431ee2" title="templates/base.html.twig">templates/base.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-meta">&lt;!DOCTYPE <span class="hljs-meta-keyword">html</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">html</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">head</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">meta</span> <span class="hljs-attr">charset</span>=<span class="hljs-string">"UTF-8"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">title</span>&gt;</span></span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> title %}</span><span class="xml">Welcome!</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">title</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> stylesheets %}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">head</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">body</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> body %}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> javascripts %}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">body</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">html</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="140.666">So... apparently our templates are supposed to live in <code>templates/</code>. </span><span class="subs-paragraph" data-start-time="145.056">But why? I mean, is that path hardcoded deep in some core Twig file? </span><span class="subs-paragraph" data-start-time="152.516">Nope! It lives right in <em>our</em> code, thanks to a <code>twig.yaml</code> file that was created by the recipe. </span><span class="subs-paragraph" data-start-time="160.616">Let's check that out: <code>config/packages/twig.yaml</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-0f072819a3">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="0f072819a3" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="3" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 3 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-0f072819a3" title="config/packages/twig.yaml">config/packages/twig.yaml</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-attr">twig:</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">default_path:</span> <span class="hljs-string">'%kernel.project_dir%/templates'</span></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="164.266">We're going to talk more about these YAML files in another tutorial. </span><span class="subs-paragraph" data-start-time="168.436">But without understanding a lot about this file, it... </span><span class="subs-paragraph" data-start-time="171.446">already makes sense! </span><span class="subs-paragraph" data-start-time="173.876">This <code>default_path</code> config points to the <code>templates/</code> directory. </span><span class="subs-paragraph" data-start-time="178.276">Want your templates to live somewhere else? </span><span class="subs-paragraph" data-start-time="180.666">Just change this and... </span><span class="subs-paragraph" data-start-time="182.076">done! You're in control.</span></p>
            <p><span class="subs-paragraph" data-start-time="185.406">By the way, don't worry about this weird <code>%kernel.project_dir%</code> syntax. </span><span class="subs-paragraph" data-start-time="191.256">We'll learn about that later. </span><span class="subs-paragraph" data-start-time="193.056">But basically, it's a fancy way to point to the root of our project.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="198.176">The recipe also created one other <code>twig.yaml</code> file </span><span class="subs-paragraph" data-start-time="201.436">which is less important: <code>config/packages/test/twig.yaml</code>. </span><span class="subs-paragraph" data-start-time="206.516">This makes a <em>tiny</em> change to Twig inside your automated tests. </span><span class="subs-paragraph" data-start-time="211.976">The details don't really matter. </span><span class="subs-paragraph" data-start-time="213.876">The point is: we installed Twig and its recipe handled everything else. </span><span class="subs-paragraph" data-start-time="219.826">We are 100% ready to use it in our app. </span><span class="subs-paragraph" data-start-time="223.586">Let's do that next.</span></p>
        </div>
    </div>
</div>