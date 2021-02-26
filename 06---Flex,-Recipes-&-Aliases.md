<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.026">We're going to install a <em>totally</em> new package into our app called the "security checker". </span><span class="subs-paragraph" data-start-time="6.416">The security checker is a tool that looks at your application's dependencies and tell you </span><span class="subs-paragraph" data-start-time="11.916">if any of them have known security vulnerabilities. </span><span class="subs-paragraph" data-start-time="16.496">But, full disclosure, as <em>cool</em> as that is... </span><span class="subs-paragraph" data-start-time="20.316">the <em>real</em> reason I want to install this library is because it's a <em>great</em> way to look </span><span class="subs-paragraph" data-start-time="26.016">at Symfony's all-important "recipe" system.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="30.056">At your terminal, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="30.056">composer require sec-checker</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="30.056">In a real app, </span><span class="subs-paragraph" data-start-time="35.236">you <em>should</em> probably pass <code>--dev</code> to add this to your <em>dev</em> dependencies... </span><span class="subs-paragraph" data-start-time="40.636">but it won't matter for us.</span></p>
            <h2 class="headline" id="flex-aliases"><a href="#flex-aliases" title="Permalink to this headline">Flex
                Aliases</a></h2>
            <p><span class="subs-paragraph" data-start-time="42.866">There <em>is</em>, however, something weird here. </span><span class="subs-paragraph" data-start-time="46.306">Specifically... </span><span class="subs-paragraph" data-start-time="47.626"><code>sec-checker</code> is <em>not</em> a valid package name! </span><span class="subs-paragraph" data-start-time="51.716">In the Composer world, <em>every</em> package <em>must</em> be <code>something/something-else</code>: </span><span class="subs-paragraph" data-start-time="57.856">it can't just be <code>sec-checker</code>. </span><span class="subs-paragraph" data-start-time="60.216">So what the heck is going on?</span></p>
            <p><span class="subs-paragraph" data-start-time="62.766">Back in PhpStorm, open up <code>composer.json</code>. </span><span class="subs-paragraph" data-start-time="66.416">When we started the project, we had just a <em>few</em> dependencies in this file. </span><span class="subs-paragraph" data-start-time="71.766">One of them is <code>symfony/flex</code>.</span></p>
            <p></p>
            <div id="codeblock-4bf6b1df52">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="4bf6b1df52" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="69" data-controller="code-blocks">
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
                            <a href="#codeblock-4bf6b1df52" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="3" data-code-blocks-lines-guid-value="4bf6b1df52" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"sensiolabs/security-checker"</span>: <span class="hljs-string">"^6.0"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/console"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/dotenv"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/flex"</span>: <span class="hljs-string">"^1.3.1"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/framework-bundle"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/yaml"</span>: <span class="hljs-string">"5.0.*"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="67" data-code-blocks-lines-guid-value="4bf6b1df52" data-code-blocks-lines-start-gap-line-value="16" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 16 - 67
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
            <p><span class="subs-paragraph" data-start-time="74.916">This is a composer <em>plugin</em> that adds <em>two</em> special features to Composer itself. </span><span class="subs-paragraph" data-start-time="81.756">The first is called "aliases".</span></p>
            <p><span class="subs-paragraph" data-start-time="85.186">At your browser, go to <a href="http://flex.symfony.com">http://flex.symfony.com</a> to find and big page full of packages. </span><span class="subs-paragraph" data-start-time="91.196">Search for <code>security</code>. </span><span class="subs-paragraph" data-start-time="94.516">Better, search for <code>sec-checker</code>. </span><span class="subs-paragraph" data-start-time="97.586">Boom! This says that there is a package called <code>sensiolabs/security-checker</code> and it has aliases </span><span class="subs-paragraph" data-start-time="106.146">of <code>sec-check</code>, <code>sec-checker</code>, <code>security-checker</code> and some more.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="112.026">The alias system is simple: because Symfony Flex is in our app, </span><span class="subs-paragraph" data-start-time="116.896">we can say <code>composer require security-checker</code>, </span><span class="subs-paragraph" data-start-time="120.736">and it will <em>really</em> download <code>sensiolabs/security-checker</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="126.146">You can see this in our terminal: we said <code>sec-checker</code>, </span><span class="subs-paragraph" data-start-time="130.036">but ultimately it downloaded <code>sensiolabs/security-checker</code>. </span><span class="subs-paragraph" data-start-time="134.866">That's also what Composer added to our <code>composer.json</code> file. </span><span class="subs-paragraph" data-start-time="139.916">So... aliases are just a nice shortcut feature... </span><span class="subs-paragraph" data-start-time="143.896">but it's kinda cool! </span><span class="subs-paragraph" data-start-time="146.136">You can almost <em>guess</em> an alias when you want to install something. </span><span class="subs-paragraph" data-start-time="150.236">Want a logger? </span><span class="subs-paragraph" data-start-time="151.676">Run <code>composer require logger</code> to get the recommended logger. </span><span class="subs-paragraph" data-start-time="156.676">Need to mail something? </span><span class="subs-paragraph" data-start-time="158.956"><code>composer require mailer</code>. </span><span class="subs-paragraph" data-start-time="163.226">Need to eat a cake? </span><span class="subs-paragraph" data-start-time="164.486"><code>composer require cake</code>!</span></p>
            <h2 class="headline" id="flex-recipes"><a href="#flex-recipes" title="Permalink to this headline">Flex
                Recipes</a></h2>
            <p><span class="subs-paragraph" data-start-time="166.926">The <em>second</em> feature that Flex adds to Composer is the <em>really</em> important one. </span><span class="subs-paragraph" data-start-time="171.786">It's the recipe system.</span></p>
            <p><span class="subs-paragraph" data-start-time="173.406">Back at the terminal, after installing the package, it said:</span>
            </p>
            <blockquote><p><span class="subs-paragraph" data-start-time="173.406">Symfony operations: </span><span class="subs-paragraph" data-start-time="180.486">1 recipe configuring sensiolabs/security-checker.</span></p></blockquote>
            <p><span class="subs-paragraph" data-start-time="186.396">Interesting. </span><span class="subs-paragraph" data-start-time="187.466">Run:</span>
            </p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="187.466">git status</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="187.466">Whoa! </span><span class="subs-paragraph" data-start-time="192.056">We expected <code>composer.json</code> and <code>composer.lock</code> to be modified... </span><span class="subs-paragraph" data-start-time="196.996">that's how composer works. </span><span class="subs-paragraph" data-start-time="199.026">But something <em>also</em> modified a <code>symfony.lock</code> file... </span><span class="subs-paragraph" data-start-time="203.156">and added a totally <em>new</em> <code>security_checker.yaml</code> file!</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="209.036">Ok, first, <code>symfony.lock</code> is a file that's managed by Flex. </span><span class="subs-paragraph" data-start-time="214.236">You don't need to worry about it, but you <em>should</em> commit it. </span><span class="subs-paragraph" data-start-time="218.286">It keeps a big list of which recipes have been installed.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="223.356">So, who created the other file? </span><span class="subs-paragraph" data-start-time="225.696">Open it up: <code>config/packages/security_checker.yaml</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-ae0e8f67cb">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="ae0e8f67cb" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="9" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 9 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-ae0e8f67cb" title="config/packages/security_checker.yaml">config/packages/security_checker.yaml</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-attr">services:</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">_defaults:</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">autowire:</span> <span class="hljs-literal">true</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">autoconfigure:</span> <span class="hljs-literal">true</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-string">SensioLabs\Security\SecurityChecker:</span> <span class="hljs-literal">null</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-string">SensioLabs\Security\Command\SecurityCheckerCommand:</span> <span class="hljs-literal">null</span></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="230.976">Each package you install <em>may</em> have a Flex "recipe". </span><span class="subs-paragraph" data-start-time="235.516">The idea is <em>beautifully</em> simple. </span><span class="subs-paragraph" data-start-time="239.006">Instead of telling people to install a package and <em>then</em> create this file, </span><span class="subs-paragraph" data-start-time="243.986">and update this other file in order to get things working, Flex executes a <em>recipe</em> which... </span><span class="subs-paragraph" data-start-time="250.646">just does that stuff for you! </span><span class="subs-paragraph" data-start-time="253.226">This file was added by the <code>sensiolabs/security-checker</code> recipe!</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="258.836">You don't need to worry about the specifics of what's <em>inside</em> this file right now. </span><span class="subs-paragraph" data-start-time="263.596">The point is, <em>thanks</em> to this file, we have a new <code>bin/console</code> command. </span><span class="subs-paragraph" data-start-time="269.166">Run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="269.166">php bin/console</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="269.166">See that <code>security:check</code> command? </span><span class="subs-paragraph" data-start-time="275.396">That wasn't there a second ago. </span><span class="subs-paragraph" data-start-time="277.756">It's there <em>now</em> thanks to the new YAML file. </span><span class="subs-paragraph" data-start-time="281.626">Try it:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="281.626">php bin/console security:check</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="281.626">No packages have known vulnerabilities! </span><span class="subs-paragraph" data-start-time="289.376">Awesome!</span></p>
            <h2 class="headline" id="how-recipes-work"><a href="#how-recipes-work" title="Permalink to this headline">How
                Recipes Work</a></h2>
            <p><span class="subs-paragraph" data-start-time="289.376">Here is the <em>big</em> picture: thanks to the recipe system, whenever you install a package, </span><span class="subs-paragraph" data-start-time="297.276">Flex will check to see if that package has a recipe and, if it does, will install it. </span><span class="subs-paragraph" data-start-time="303.966">A recipe can do many things, like add files, create directories or even <em>modify</em> a <em>few</em> files, </span><span class="subs-paragraph" data-start-time="312.576">like adding new lines to your <code>.gitignore</code> file.</span></p>
            <p><span class="subs-paragraph" data-start-time="316.496">The recipe system is a <em>game-changer</em>. </span><span class="subs-paragraph" data-start-time="319.716">I <em>love</em> it because anytime I need a new package, all I need to do is install it. </span><span class="subs-paragraph" data-start-time="325.816">I don't need to add configuration files or modify anything </span><span class="subs-paragraph" data-start-time="329.316">because the recipe automates all that boring work.</span></p>
            <h2 class="headline" id="recipes-can-modify-files"><a href="#recipes-can-modify-files" title="Permalink to this headline">Recipes can Modify
                Files</a></h2>
            <p><span class="subs-paragraph" data-start-time="333.046">In fact, this recipe did something <em>else</em> we didn't notice. </span><span class="subs-paragraph" data-start-time="336.816">At the terminal, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="336.816">git diff composer.json</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="336.816">We expected </span><span class="subs-paragraph" data-start-time="342.306">that Composer would add this new line to the <code>require</code> section. </span><span class="subs-paragraph" data-start-time="346.136">But there is <em>also</em> a new line under the <code>scripts</code> section. </span><span class="subs-paragraph" data-start-time="350.276">That was done by the recipe.</span></p>
            <p></p>
            <div id="codeblock-28230b4aec">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="28230b4aec" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="69" data-controller="code-blocks">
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
                            <a href="#codeblock-28230b4aec" title="composer.json">composer.json</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="3" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="2" data-controller="code-blocks-lines">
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
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="5" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 5 - 8
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"sensiolabs/security-checker"</span>: <span class="hljs-string">"^6.0"</span>,</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="14" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="10" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 10 - 14
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="45" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="16" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 16 - 45
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="46"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"scripts"</span>: {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="47"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"auto-scripts"</span>: {</span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="49" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="48" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 48 - 49
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="50"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="hljs-attr">"security-checker security:check"</span>: <span class="hljs-string">"script"</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="51"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="57" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="52" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 52 - 57
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="58"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="67" data-code-blocks-lines-guid-value="28230b4aec" data-code-blocks-lines-start-gap-line-value="59" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 59 - 67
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
            <p><span class="subs-paragraph" data-start-time="353.026">Thanks to this, whenever you run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="353.026">composer install</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="353.026">After it finishes, </span><span class="subs-paragraph" data-start-time="358.256">it automatically runs the security checker.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="362.036">The point is: to use the security checker, the <em>only</em> thing we needed to do was... </span><span class="subs-paragraph" data-start-time="367.896">install it. </span><span class="subs-paragraph" data-start-time="368.996">Its recipe took care of the rest of the setup.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="373.136">Now... if you're wondering:</span></p>
            <blockquote><p><span class="subs-paragraph" data-start-time="373.136">Hey! </span><span class="subs-paragraph" data-start-time="375.346">Where the heck does this recipe live? </span><span class="subs-paragraph" data-start-time="377.686">Can I see it?</span></p></blockquote>
            <p><span class="subs-paragraph" data-start-time="379.136">That's a <em>great</em> question! </span><span class="subs-paragraph" data-start-time="384.326">Let's find out where these recipes live and what they look like next.</span>
            </p>
        </div>
    </div>
</div>