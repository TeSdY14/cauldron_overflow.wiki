<div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
    <p><span class="subs-paragraph" data-start-time="1.226">One of my <em>main</em> goals in these tutorials will be </span><span class="subs-paragraph" data-start-time="4.216">to help you <em>really</em> understand how Symfony - how your <em>application</em> - works.</span>
    </p>
    <p><span class="subs-paragraph" data-start-time="8.676">To start with that, let's take a quick look at the directory structure.</span>
    </p>
    <h2 class="headline" id="the-public-directory"><a href="#the-public-directory" title="Permalink to this headline">The
        public/ Directory</a></h2>
    <p><span class="subs-paragraph" data-start-time="13.006">There are only three directories you need to think about. </span><span class="subs-paragraph" data-start-time="17.056">First, <code>public/</code> is the document root: so it will hold all files </span><span class="subs-paragraph" data-start-time="22.196">that need to be accessible by a browser. </span><span class="subs-paragraph" data-start-time="25.046">And... there's only one right now: <code>index.php</code>:</span></p>
    <p></p>
    <div id="codeblock-36cb7c15bf">
        <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="36cb7c15bf" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="28" data-controller="code-blocks">
            <div class="meta">
                <div class="actions">
                    <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy Code" data-placement="top" data-toggle="tooltip" title=""></span>
                </div>
                <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 28 lines
                    <span class="meta-divider"></span>
                    <a href="#codeblock-36cb7c15bf" title="public/index.php">public/index.php</a>
                </div>
            </div>
            <table class="hljs code-block-table">
                <tbody class="js-tr-container">
                <tr data-code-blocks-lines-end-gap-line-value="2" data-code-blocks-lines-guid-value="36cb7c15bf" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">App</span>\<span class="hljs-title">Kernel</span>;</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">Symfony</span>\<span class="hljs-title">Component</span>\<span class="hljs-title">ErrorHandler</span>\<span class="hljs-title">Debug</span>;</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">use</span> <span class="hljs-title">Symfony</span>\<span class="hljs-title">Component</span>\<span class="hljs-title">HttpFoundation</span>\<span class="hljs-title">Request</span>;</span>
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">require</span> dirname(<span class="hljs-keyword">__DIR__</span>).<span class="hljs-string">'/config/bootstrap.php'</span>;</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">if</span> ($_SERVER[<span class="hljs-string">'APP_DEBUG'</span>]) {</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    umask(<span class="hljs-number">0000</span>);</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    Debug::enable();</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">if</span> ($trustedProxies = $_SERVER[<span class="hljs-string">'TRUSTED_PROXIES'</span>] ?? $_ENV[<span class="hljs-string">'TRUSTED_PROXIES'</span>] ?? <span class="hljs-keyword">false</span>) {</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    Request::setTrustedProxies(explode(<span class="hljs-string">','</span>, $trustedProxies), Request::HEADER_X_FORWARDED_ALL ^ Request::HEADER_X_FORWARDED_HOST);</span>
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-keyword">if</span> ($trustedHosts = $_SERVER[<span class="hljs-string">'TRUSTED_HOSTS'</span>] ?? $_ENV[<span class="hljs-string">'TRUSTED_HOSTS'</span>] ?? <span class="hljs-keyword">false</span>) {</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    Request::setTrustedHosts([$trustedHosts]);</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                    <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">$kernel = <span class="hljs-keyword">new</span> Kernel($_SERVER[<span class="hljs-string">'APP_ENV'</span>], (bool) $_SERVER[<span class="hljs-string">'APP_DEBUG'</span>]);</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">$request = Request::createFromGlobals();</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">$response = $kernel-&gt;handle($request);</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">$response-&gt;send();</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">$kernel-&gt;terminate($request, $response);</span></td>
                </tr>
                </tbody>
            </table>
        </div>
    </div>
    <p><span class="subs-paragraph" data-start-time="29.176">This is called the "front controller": a fancy word that programmers invented to mean </span><span class="subs-paragraph" data-start-time="35.026">that this is the file that's executed by your web server.</span></p>
    <p><span class="subs-paragraph" data-start-time="38.996">But, really, other than putting CSS or image files into <code>public/</code>, </span><span class="subs-paragraph" data-start-time="43.826">you'll almost never need to think about it.</span></p>
    <h2 class="headline" id="src-and-config"><a href="#src-and-config" title="Permalink to this headline">src/ and
        config/</a></h2>
    <p><span class="subs-paragraph" data-start-time="46.226">So... I kinda lied. </span><span class="subs-paragraph" data-start-time="49.736">There are <em>truly</em> only <em>two</em> directories that you need to think about: <code>config/</code> and <code>src/</code>. </span><span class="subs-paragraph" data-start-time="56.366"><code>config/</code> holds... </span><span class="subs-paragraph" data-start-time="57.556">um... puppies? </span><span class="subs-paragraph" data-start-time="59.296">No, <code>config/</code> holds config files and <code>src/</code> is where all your PHP code will go. </span><span class="subs-paragraph" data-start-time="66.536">It's just that simple.</span></p>
    <p><span class="subs-paragraph" data-start-time="69.236">Where is Symfony? </span><span class="subs-paragraph" data-start-time="71.276">Our project <em>started</em> with a <code>composer.json</code>:</span>
    </p>
    <p><span class="subs-paragraph" data-start-time="71.276"></span></p>
    <div id="codeblock-e8bb6427f4">
        <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="e8bb6427f4" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="66" data-controller="code-blocks">
            <div class="meta">
                <div class="actions">
                    <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                </div>
                <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 66 lines
                    <span class="meta-divider"></span>
                    <a href="#codeblock-e8bb6427f4" title="composer.json">composer.json</a>
                </div>
            </div>
            <table class="hljs code-block-table">
                <tbody class="js-tr-container">
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="1"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">{</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="2"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"type"</span>: <span class="hljs-string">"project"</span>,</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="3"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"license"</span>: <span class="hljs-string">"proprietary"</span>,</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"require"</span>: {</span>
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"php"</span>: <span class="hljs-string">"^7.2.5"</span>,</span></td>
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
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/console"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/dotenv"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/flex"</span>: <span class="hljs-string">"^1.3.1"</span>,</span>
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/framework-bundle"</span>: <span class="hljs-string">"5.0.*"</span>,</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-attr">"symfony/yaml"</span>: <span class="hljs-string">"5.0.*"</span></span>
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-attr">"require-dev"</span>: {</span></td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">    },</span></td>
                </tr>
                <tr data-code-blocks-lines-end-gap-line-value="64" data-code-blocks-lines-guid-value="e8bb6427f4" data-code-blocks-lines-start-gap-line-value="16" data-controller="code-blocks-lines">
                    <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                        <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                        <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                    </td>
                    <td class="gap-line">
                        ... lines 16 - 64
                    </td>
                </tr>
                <tr>
                    <td class="line-number line-number-displayed" data-line-number-displayed="65"></td>
                    <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                </tr>
                </tbody>
            </table>
        </div>
    </div>
    <p><span class="subs-paragraph" data-start-time="71.276">file, </span><span class="subs-paragraph" data-start-time="74.626">which lists all the third-party libraries that our app <em>requires</em>. </span><span class="subs-paragraph" data-start-time="80.866">Behind the scenes, that <code>symfony new</code> command used composer to install these... </span><span class="subs-paragraph" data-start-time="86.356">which is a <em>fancy</em> way of saying that Composer downloaded a bunch </span><span class="subs-paragraph" data-start-time="90.386">of libraries into the <code>vendor/</code> directory... </span><span class="subs-paragraph" data-start-time="93.436">including Symfony itself.</span></p>
    <p><span class="subs-paragraph" data-start-time="96.426">We'll talk more about the other files and directories along the way... </span><span class="subs-paragraph" data-start-time="100.106">but they're not important yet.</span></p>
    <h2 class="headline" id="using-the-symfony-local-web-server"><a href="#using-the-symfony-local-web-server" title="Permalink to this headline">Using the Symfony
        Local Web Server</a></h2>
    <p><span class="subs-paragraph" data-start-time="101.936">A few minutes ago, we used PHP itself to start a local web server. </span><span class="subs-paragraph" data-start-time="107.996">Cool. But hit Ctrl+C to quit that. </span><span class="subs-paragraph" data-start-time="112.326">Why? Because that handy symfony binary tool we installed comes </span><span class="subs-paragraph" data-start-time="117.556">with a more <em>powerful</em> local server. </span><span class="subs-paragraph" data-start-time="120.536">Run:</span></p>
    <div class="terminal-wrapper">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs">
        <div class="line"><span class="subs-paragraph" data-start-time="120.536">symfony serve</span></div></code></pre>
    </div>
    <p><span class="subs-paragraph" data-start-time="120.536">That's it. </span><span class="subs-paragraph" data-start-time="123.776">The first time you run this, it may ask you about installing a certificate. </span><span class="subs-paragraph" data-start-time="129.436">That's optional. </span><span class="subs-paragraph" data-start-time="130.636">If you <em>do</em> install it - I did - it will start the web server with https. </span><span class="subs-paragraph" data-start-time="137.496">Yep, you get https locally with zero config.</span></p>
    <p><span class="subs-paragraph" data-start-time="142.536">Once it's running, move over to your browser and refresh. </span><span class="subs-paragraph" data-start-time="146.776">It works! And the little lock icon proves that we're now using https.</span>
    </p>
    <p><span class="subs-paragraph" data-start-time="153.546">To stop the web server, just hit Control + C. You can see all of this command's options </span><span class="subs-paragraph" data-start-time="159.096">by running:</span></p>
    <div class="terminal-wrapper">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="159.096">symfony serve --<span class="hljs-built_in">help</span></span></div></code></pre>
    </div>
    <p><span class="subs-paragraph" data-start-time="159.096">Like ways to control the port number. </span><span class="subs-paragraph" data-start-time="165.886">When <em>I</em> use this command, I usually run:</span></p>
    <div class="terminal-wrapper">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="165.886">symfony serve -d</span></div></code></pre>
    </div>
    <p><span class="subs-paragraph" data-start-time="165.886">The <code>-d</code> means to run as a daemon. </span><span class="subs-paragraph" data-start-time="175.886">It does the exact same thing except that <em>now</em> it runs in the background... </span><span class="subs-paragraph" data-start-time="182.066">which means I can still use this terminal. </span><span class="subs-paragraph" data-start-time="185.326">Running:</span></p>
    <div class="terminal-wrapper">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="185.326">symfony server:status</span></div></code></pre>
    </div>
    <p><span class="subs-paragraph" data-start-time="185.326">Shows me that the server is running and:</span></p>
    <div class="terminal-wrapper">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="185.326">symfony server:stop</span></div></code></pre>
    </div>
    <p><span class="subs-paragraph" data-start-time="191.476">Will stop it. </span><span class="subs-paragraph" data-start-time="194.396">Let's start it again:</span>
    </p>
    <div class="terminal-wrapper js-silent-tag">
        <div class="terminal-controls"><span></span><span></span><span></span></div>
        <pre class="notranslate"><code class="language-bash hljs"><div class="line">symfony serve -d</div></code></pre>
    </div>
    <h2 class="headline" id="installing-phpstorm-plugins"><a href="#installing-phpstorm-plugins" title="Permalink to this headline">Installing PhpStorm
        Plugins</a></h2>
    <p><span class="subs-paragraph" data-start-time="194.396">Ok: we're about to start doing a <em>lot</em> of coding... </span><span class="subs-paragraph" data-start-time="200.766">so I want to make sure your editor is ready to go. </span><span class="subs-paragraph" data-start-time="204.346">And, yea, you can use <em>whatever</em> editor your want. </span><span class="subs-paragraph" data-start-time="208.946">But I <em>highly</em> recommend PhpStorm! </span><span class="subs-paragraph" data-start-time="212.296">Seriously, it makes developing in Symfony a <em>dream</em>! </span><span class="subs-paragraph" data-start-time="216.486">And no, the nice people at PhpStorm aren't paying me to say this... </span><span class="subs-paragraph" data-start-time="221.626">though... they <em>do</em> actually sponsor several open source PHP devs... </span><span class="subs-paragraph" data-start-time="226.946">which is kinda better.</span></p>
    <p><span class="subs-paragraph" data-start-time="229.606">To <em>really</em> make PhpStorm awesome, you need to do two things. </span><span class="subs-paragraph" data-start-time="233.416">First, open the Preferences, select "Plugins" and click "Marketplace". </span><span class="subs-paragraph" data-start-time="241.656">Search for "Symfony".</span></p>
    <p><span class="subs-paragraph" data-start-time="244.836">This plugin is <em>amazing</em>... </span><span class="subs-paragraph" data-start-time="247.676">proven by the nearly 4 million downloads. </span><span class="subs-paragraph" data-start-time="251.316">This will give us all <em>kinds</em> of extra auto-completion &amp; intelligence for Symfony. </span><span class="subs-paragraph" data-start-time="256.496">If you don't have it already, install it. </span><span class="subs-paragraph" data-start-time="260.266">You should <em>also</em> install the "PHP Annotations" and "PHP toolbox" plugins. </span><span class="subs-paragraph" data-start-time="266.566">If you search for "php toolbox"... </span><span class="subs-paragraph" data-start-time="269.346">you can see all three of them. </span><span class="subs-paragraph" data-start-time="273.406">Install them and restart PhpStorm.</span></p>
    <p><span class="subs-paragraph" data-start-time="276.966">Once you've restarted, go <em>back</em> to Preferences and Search for Symfony. </span><span class="subs-paragraph" data-start-time="283.426">In addition to installing the plugin, you <em>also</em> need to enable it on a project-by-project basis. </span><span class="subs-paragraph" data-start-time="292.326">Check Enable and then apply. </span><span class="subs-paragraph" data-start-time="295.546">It says you need to restart PhpStorm... </span><span class="subs-paragraph" data-start-time="297.546">but I don't think that's true.</span></p>
    <p><span class="subs-paragraph" data-start-time="300.526">The <em>second</em> thing you need to do in PhpStorm is to search for Composer and find the "Languages </span><span class="subs-paragraph" data-start-time="306.956">and Frameworks", "PHP", "Composer" section. </span><span class="subs-paragraph" data-start-time="310.036">Make sure the "Synchronize IDE settings with composer.json" box is checked... </span><span class="subs-paragraph" data-start-time="316.436">which automatically configures several useful things.</span></p>
    <p><span class="subs-paragraph" data-start-time="320.996">Hit "Ok" and... </span><span class="subs-paragraph" data-start-time="322.446">we are ready! </span><span class="subs-paragraph" data-start-time="324.846">Let's create our very first page and see what Symfony is all about, next.</span>
    </p>
</div>