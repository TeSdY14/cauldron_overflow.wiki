<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.106">Where do these Flex recipes lives? </span><span class="subs-paragraph" data-start-time="3.666">They live... </span><span class="subs-paragraph" data-start-time="4.586">in the <em>cloud</em>. </span><span class="subs-paragraph" data-start-time="6.396">More specifically, if you look back at <a href="https://flex.symfony.com">https://flex.symfony.com</a>, </span><span class="subs-paragraph" data-start-time="11.126">you can click to view the Recipe for any of the packages. </span><span class="subs-paragraph" data-start-time="15.816">This goes to... </span><span class="subs-paragraph" data-start-time="16.946">interesting: a GitHub repository called <code>symfony/recipes</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="22.136">Go to the homepage of this repository. </span><span class="subs-paragraph" data-start-time="24.946">This is <em>the</em> central repository for recipes, organized by the name of the package... </span><span class="subs-paragraph" data-start-time="31.366">and then each package can have different recipes for different versions. </span><span class="subs-paragraph" data-start-time="35.366">Our recipe lives in <code>sensiolabs/security-checker/4.0</code>.</span>
            </p>
            <h2 class="headline" id="looking-at-the-source-of-a-recipe"><a href="#looking-at-the-source-of-a-recipe" title="Permalink to this headline">Looking at
                the Source of a Recipe</a></h2>
            <p><span class="subs-paragraph" data-start-time="41.386">Every recipe has <em>at least</em> this <code>manifest.json</code> file, </span><span class="subs-paragraph" data-start-time="46.216">which describes all of the "things" it should do. </span><span class="subs-paragraph" data-start-time="50.186">This <code>copy-from-recipe</code> says that the contents of the <code>config/</code> directory </span><span class="subs-paragraph" data-start-time="54.886">in the recipe should be copied into our project. </span><span class="subs-paragraph" data-start-time="59.136"><em>This</em> is why a <code>config/packages/security_checker.yaml</code> file was </span><span class="subs-paragraph" data-start-time="64.496">added to our app.</span></p>
            <p><span class="subs-paragraph" data-start-time="66.526">Back in the manifest, the <code>composer-scripts</code> section tells Flex </span><span class="subs-paragraph" data-start-time="70.746">to add this line to our <code>composer.json</code> file... </span><span class="subs-paragraph" data-start-time="74.666">and <code>aliases</code> define... </span><span class="subs-paragraph" data-start-time="76.656">well... the aliases that should <em>map</em> to this package.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="80.736">There <em>are</em> a few other things that a recipe can do, but this is the basic idea.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="85.416">So... <em>all</em> Symfony recipes live in this <em>one</em> repository. </span><span class="subs-paragraph" data-start-time="90.626">Hmm, actually, that's not true: all Symfony recipes lives in this repository </span><span class="subs-paragraph" data-start-time="96.146"><em>or</em> in another one called <code>recipes-contrib</code>. </span><span class="subs-paragraph" data-start-time="100.926">There's no difference between these, except that quality control is higher </span><span class="subs-paragraph" data-start-time="105.466">on recipes merged into the <em>main</em> repository.</span>
            </p>
            <h2 class="headline" id="using-composer-to-view-recipes"><a href="#using-composer-to-view-recipes" title="Permalink to this headline">Using
                Composer to View Recipes</a></h2>
            <p><span class="subs-paragraph" data-start-time="110.696">Another way you can see details about the recipes is via Composer itself. </span><span class="subs-paragraph" data-start-time="115.606">Run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="115.606">composer recipes</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="115.606">These are the 7 recipes that have been installed into our app. </span><span class="subs-paragraph" data-start-time="124.096">And if we run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="124.096">composer recipes sensiolabs/security-checker</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="124.096">We can see more </span><span class="subs-paragraph" data-start-time="129.696">details, like the URL to the recipe and files it copied into our app.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="135.756"><em>Anyways</em>, the recipe system is going to be our <em>best</em> friend: allowing our app to start tiny, </span><span class="subs-paragraph" data-start-time="143.046">but grow <em>automatically</em> when we install new packages.</span>
            </p>
            <h2 class="headline" id="removing-a-package-amp-recipe"><a href="#removing-a-package-amp-recipe" title="Permalink to this headline">Removing a
                Package &amp; Recipe</a></h2>
            <p><span class="subs-paragraph" data-start-time="147.236">Oh, and if you decide that you want to <em>remove</em> a package, its recipe will be <em>uninstalled</em>. </span><span class="subs-paragraph" data-start-time="154.246">Check it out:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="154.246">composer remove sec-checker</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="154.246">That - of course - will remove the package... </span><span class="subs-paragraph" data-start-time="161.206">but it <em>also</em> "unconfigured" the recipe. </span><span class="subs-paragraph" data-start-time="165.796">When we run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="165.796">git status</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="165.796">It's clean! </span><span class="subs-paragraph" data-start-time="168.926">It reverted the change in <code>composer.json</code> and removed the config file.</span>
            </p>
            <p></p>
            <div id="codeblock-eff0f785dc">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="eff0f785dc" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="67" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 67 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-eff0f785dc" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="3" data-code-blocks-lines-guid-value="eff0f785dc" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"sensio/framework-extra-bundle"</span>: <span class="hljs-string">"^5.5"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/console"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/dotenv"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/flex"</span>: <span class="hljs-string">"^1.3.1"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/framework-bundle"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/yaml"</span>: <span class="hljs-string">"5.0.*"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="44" data-code-blocks-lines-guid-value="eff0f785dc" data-code-blocks-lines-start-gap-line-value="15" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 15 - 44
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="45"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"scripts"</span>: {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="46"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"auto-scripts"</span>: {</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="47"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-attr">"cache:clear"</span>: <span class="hljs-string">"symfony-cmd"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="48"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-attr">"assets:install %PUBLIC_DIR%"</span>: <span class="hljs-string">"symfony-cmd"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="49"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="55" data-code-blocks-lines-guid-value="eff0f785dc" data-code-blocks-lines-start-gap-line-value="50" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 50 - 55
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="56"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="65" data-code-blocks-lines-guid-value="eff0f785dc" data-code-blocks-lines-start-gap-line-value="57" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 57 - 65
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="66"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="173.576">Next: let's install Twig - Symfony's templating engine - so we can create HTML templates. </span><span class="subs-paragraph" data-start-time="181.616">The Twig recipe is going to make this <em>so</em> easy.</span>
            </p>
        </div>
    </div>
</div>