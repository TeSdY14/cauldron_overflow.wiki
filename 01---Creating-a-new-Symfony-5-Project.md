<div class="tab-content p-4">
            <div class="tab-pane active" id="tab-script" role="tabpanel">
                <div data-controller="code-blocks" data-code-blocks-target="wrapper" class="top-margin-script markdown-content">
<p>
<span class="subs-paragraph" data-start-time="0.056">Hey friends! </span><span class="subs-paragraph" data-start-time="4.066">And <em>welcome</em> to the world of Symfony 5... </span><span class="subs-paragraph" data-start-time="7.676">which just <em>happens</em> to be my favorite world! </span><span class="subs-paragraph" data-start-time="11.646">Ok, maybe Disney World is my <em>favorite</em> world... </span><span class="subs-paragraph" data-start-time="15.426">but programming in Symfony 5 is a <em>close</em> second.</span></p>
<p><span class="subs-paragraph" data-start-time="18.666">Symfony 5 is lean and mean: it's lightning fast, starts tiny, </span><span class="subs-paragraph" data-start-time="24.036">but grows with you as your app gets bigger. </span><span class="subs-paragraph" data-start-time="27.516">And that's <em>not</em> marketing jargon! </span><span class="subs-paragraph" data-start-time="29.926">Your Symfony app will <em>literally</em> grow as you need more features. </span><span class="subs-paragraph" data-start-time="35.066">But more on that later.</span></p>
<p><span class="subs-paragraph" data-start-time="37.736">Symfony 5 is <em>also</em> the product of <em>years</em> of work on developer experience. </span><span class="subs-paragraph" data-start-time="44.266">Basically, the people behind Symfony want you to <em>love</em> using it but <em>without</em> sacrificing quality. </span><span class="subs-paragraph" data-start-time="52.826">Yep, you get to write code that you're proud of, love the process, <em>and</em> build things quickly.</span></p>
<p><span class="subs-paragraph" data-start-time="59.136">Symfony is also the <em>fastest</em> major PHP framework, which is no surprise: - </span><span class="subs-paragraph" data-start-time="64.886">its creator <em>also</em> created the PHP profiling system Blackfire. </span><span class="subs-paragraph" data-start-time="69.726">So... performance is always a focus.</span></p>
<div id="note-watch-our-blackfire.io:" class="admonition seealso"><p class="admonition-title"><span class="fa fa-book"></span> Go Deeper!</p><p>Watch our <a href="https://symfonycasts.com/screencast/blackfire">Blackfire.io: Revealing Performance Secrets with Profiling</a>
course to learn about Blackfire.</p>
</div>
<h2 id="downloading-the-symfony-installer" class="headline"><a href="#downloading-the-symfony-installer" title="Permalink to this headline">Downloading the Symfony Installer</a></h2>
<p><span class="subs-paragraph" data-start-time="73.216">So... let's do this! </span><span class="subs-paragraph" data-start-time="75.136">Start off by going to <a href="http://symfony.com">http://symfony.com</a> and clicking "Download". </span><span class="subs-paragraph" data-start-time="79.326">What we're <em>about</em> to download is <em>not</em> actually Symfony. </span><span class="subs-paragraph" data-start-time="83.416">It's an executable tool that will help make local development with Symfony... </span><span class="subs-paragraph" data-start-time="88.486">well.. awesome.</span></p>
<p><span class="subs-paragraph" data-start-time="90.776">Because I'm on a Mac, I'll copy this command </span><span class="subs-paragraph" data-start-time="93.826">and then go open a terminal - I already have one waiting. </span><span class="subs-paragraph" data-start-time="98.996">It doesn't matter <em>where</em> on your filesystem you run this. </span><span class="subs-paragraph" data-start-time="102.756">Paste!</span></p>
<div class="terminal-wrapper js-silent-tag"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line">curl -sS https://get.symfony.com/cli/installer | bash</div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="102.756">This downloads a <em>single</em> executable file and, for me, puts it into my home directory. </span><span class="subs-paragraph" data-start-time="111.506">To make it so that I can run this executable from <em>anywhere</em> on my system, </span><span class="subs-paragraph" data-start-time="116.256">I'll follow the command's advice and move the file somewhere else:</span></p>
<div class="terminal-wrapper js-silent-tag"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line">mv /Users/weaverryan/.symfony/bin/symfony /usr/<span class="hljs-built_in">local</span>/bin/symfony</div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="116.256">Ok, try it!</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="116.256">symfony</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="121.936">It's alive! </span><span class="subs-paragraph" data-start-time="126.316">Say hello to the Symfony CLI: a command-line tool that will help us </span><span class="subs-paragraph" data-start-time="131.626">with various things along our path to programming glory.</span></p>
<h2 id="starting-a-new-symfony-app" class="headline"><a href="#starting-a-new-symfony-app" title="Permalink to this headline">Starting a new Symfony App</a></h2>
<p><span class="subs-paragraph" data-start-time="136.866">Its <em>first</em> job will be to help us create a new Symfony 5 project. </span><span class="subs-paragraph" data-start-time="141.856">Run:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="141.856">symfony new cauldron_overflow</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="146.686">Where <code>cauldron_overflow</code> will be the <em>directory</em> that the new app will live in. </span><span class="subs-paragraph" data-start-time="152.216">This <em>also</em> happens to be the name of the site we're building... </span><span class="subs-paragraph" data-start-time="155.416">but more on that later.</span></p>
<p><span class="subs-paragraph" data-start-time="157.576">Behind the scenes, this command isn't doing anything special: </span><span class="subs-paragraph" data-start-time="161.616">it clones a Git repository called <code>symfony/skeleton</code> and then uses Composer </span><span class="subs-paragraph" data-start-time="167.586">to install that project's dependencies. </span><span class="subs-paragraph" data-start-time="170.386">We'll talk more about that repository <em>and</em> Composer a bit later.</span></p>
<p><span class="subs-paragraph" data-start-time="175.186">When it's done, move into the new directory:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="175.186"><span class="hljs-built_in">cd</span> cauldron_overflow</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="180.896">And then <em>open</em> this directory in your favorite editor. </span><span class="subs-paragraph" data-start-time="184.936">I already have it open in <em>my</em> favorite: PhpStorm, which I did by going to File -&gt; Open Directory </span><span class="subs-paragraph" data-start-time="192.026">and selecting the new project folder. </span><span class="subs-paragraph" data-start-time="195.006">Anyways, say hello to your brand new, shiny, full-of-potential new Symfony 5 project.</span></p>
<h2 id="our-app-is-small" class="headline"><a href="#our-app-is-small" title="Permalink to this headline">Our App is Small!</a></h2>
<p><span class="subs-paragraph" data-start-time="202.906">Before we start hacking away at things, let's create a new git repository and commit. </span><span class="subs-paragraph" data-start-time="208.126">But wait... </span><span class="subs-paragraph" data-start-time="209.476">run:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="209.476">git status</span></div></code></pre></div>
<blockquote><p><span class="subs-paragraph" data-start-time="209.476">On branch master, nothing to commit.</span></p></blockquote>
<p><span class="subs-paragraph" data-start-time="215.076">Surprise! The <code>symfony new</code> command <em>already</em> initialized a git repository </span><span class="subs-paragraph" data-start-time="220.966"><em>for</em> us and made the first commit. </span><span class="subs-paragraph" data-start-time="223.406">You can see it by running:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="223.406">git <span class="hljs-built_in">log</span></span></div></code></pre></div>
<blockquote><p><span class="subs-paragraph" data-start-time="223.406">Add initial set of files</span></p></blockquote>
<p><span class="subs-paragraph" data-start-time="223.406">Nice! </span><span class="subs-paragraph" data-start-time="229.126">Though, I personally would have liked a slightly more epic <em>first</em> commit message... </span><span class="subs-paragraph" data-start-time="235.026">but that's fine.</span></p>
<p><span class="subs-paragraph" data-start-time="236.706">I'll hit "q" to exit this mode.</span></p>
<p><span class="subs-paragraph" data-start-time="239.486">I mentioned earlier that Symfony starts <em>small</em>. </span><span class="subs-paragraph" data-start-time="242.936">To prove it, we can see a list of <em>all</em> the files that were committed </span><span class="subs-paragraph" data-start-time="247.386">by running:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="247.386">git show --name-only</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="247.386">Yea... </span><span class="subs-paragraph" data-start-time="252.486">that's it! </span><span class="subs-paragraph" data-start-time="253.796">Our project - which is <em>fully</em> set up and ready to leverage Symfony - is less than 15 files... </span><span class="subs-paragraph" data-start-time="261.806">if you don't count things like <code>.gitignore</code>. </span><span class="subs-paragraph" data-start-time="264.596">Lean and mean.</span></p>
<h2 id="checking-requirements" class="headline"><a href="#checking-requirements" title="Permalink to this headline">Checking Requirements</a></h2>
<p><span class="subs-paragraph" data-start-time="266.596">Let's hook up a web server to our app and see it in action! </span><span class="subs-paragraph" data-start-time="270.356">First, make sure your computer has everything Symfony needs by running:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="270.356">symfony check:req</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="275.396">For check requirements. </span><span class="subs-paragraph" data-start-time="280.806">We're good - but if you have any issues and need help fixing them, let us know in the comments.</span></p>
<h2 id="starting-the-php-web-server" class="headline"><a href="#starting-the-php-web-server" title="Permalink to this headline">Starting the PHP Web Server</a></h2>
<p><span class="subs-paragraph" data-start-time="286.456">To actually get the project running, look back in PhpStorm. </span><span class="subs-paragraph" data-start-time="290.846">We're going to talk more about each directory soon. </span><span class="subs-paragraph" data-start-time="293.826">But the <em>first</em> thing you need to know is that the <code>public/</code> directory is the "document root". </span><span class="subs-paragraph" data-start-time="300.376">This means that you need to point your web server - </span><span class="subs-paragraph" data-start-time="303.456">like Apache or Nginx - at this directory. </span><span class="subs-paragraph" data-start-time="307.156">Symfony has docs on how to do that.</span></p>
<p><span class="subs-paragraph" data-start-time="309.766">But! To keep life simple, instead of setting up a <em>real</em> server on our local machine, </span><span class="subs-paragraph" data-start-time="315.686">we can use PHP's built-in web server. </span><span class="subs-paragraph" data-start-time="319.036">At the root of your project, run:</span></p>
<div class="terminal-wrapper"><div class="terminal-controls"><span></span><span></span><span></span></div><pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="319.036">php -S 127.0.0.1:8000 -t public/</span></div></code></pre></div>
<p><span class="subs-paragraph" data-start-time="319.036">As soon as we do that, </span><span class="subs-paragraph" data-start-time="330.036">we can spin back over to our browser and go to <a href="http://localhost:8000">http://localhost:8000</a> to find... </span><span class="subs-paragraph" data-start-time="336.716">Welcome to Symfony 5! </span><span class="subs-paragraph" data-start-time="339.126">Ooh, fancy!</span></p>
<p><span class="subs-paragraph" data-start-time="341.606">Next: as <em>easy</em> as it was to run that PHP web server, </span><span class="subs-paragraph" data-start-time="345.456">I'm going to show you an even <em>better</em> option for local development. </span><span class="subs-paragraph" data-start-time="350.266">Then we'll get to know the <em>significance</em> of the directories in our new app <em>and</em> make sure </span><span class="subs-paragraph" data-start-time="356.136">that we have a few plugins installed in PhpStorm... </span><span class="subs-paragraph" data-start-time="359.656">which... make working with Symfony an absolute pleasure.</span></p>

    
                </div>
            </div>
            <div class="tab-pane" id="tab-comment" role="tabpanel">
                <h3>Leave a comment!</h3>
                                                        
        
            <div id="disqus_thread"><iframe id="dsq-app7655" name="dsq-app7655" allowtransparency="true" frameborder="0" scrolling="no" tabindex="0" title="Disqus" width="100%" src="https://disqus.com/embed/comments/?base=default&amp;f=knpuniversity&amp;t_i=course_video_46016&amp;t_u=https%3A%2F%2Fsymfonycasts.com%2Fscreencast%2Fsymfony%2Fsetup&amp;t_d=Creating%20a%20new%20Symfony%205%20Project%20%3E%20Charming%20Development%20in%20Symfony%205%20%7C%20SymfonyCasts&amp;t_t=Creating%20a%20new%20Symfony%205%20Project%20%3E%20Charming%20Development%20in%20Symfony%205%20%7C%20SymfonyCasts&amp;s_o=desc#version=beba9d555eb031d108ecdcadbe9a7405" style="width: 1px !important; min-width: 100% !important; border-top-color: initial !important; border-top-style: none !important; border-top-width: initial !important; border-right-color: initial !important; border-right-style: none !important; border-right-width: initial !important; border-bottom-color: initial !important; border-bottom-style: none !important; border-bottom-width: initial !important; border-left-color: initial !important; border-left-style: none !important; border-left-width: initial !important; overflow-x: hidden !important; overflow-y: hidden !important; height: 0px !important;" horizontalscrolling="no" verticalscrolling="no"></iframe></div>

    


    
                            </div>

                            <div class="tab-pane" id="tab-versions" role="tabpanel">
                    
                                            <div class="mt-3 mb-3">
                                                            <a class="btn btn-sm btn-archived d-inline mr-3 " href="#composer.json">Symfony 5.0</a>
                                                    </div>
                    
                                                                                                <h3 id="composer.json">What PHP libraries does this tutorial use?</h3>

                            <pre><code class="language-json hljs"><span class="hljs-comment">// composer.json</span>
{
    <span class="hljs-attr">"require"</span>: {
        <span class="hljs-attr">"php"</span>: <span class="hljs-string">"^7.2.5"</span>,
        <span class="hljs-attr">"ext-ctype"</span>: <span class="hljs-string">"*"</span>,
        <span class="hljs-attr">"ext-iconv"</span>: <span class="hljs-string">"*"</span>,
        <span class="hljs-attr">"easycorp/easy-log-handler"</span>: <span class="hljs-string">"^1.0.7"</span>, <span class="hljs-comment">// v1.0.9</span>
        <span class="hljs-attr">"sensio/framework-extra-bundle"</span>: <span class="hljs-string">"^5.5"</span>, <span class="hljs-comment">// v5.5.3</span>
        <span class="hljs-attr">"symfony/asset"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.5</span>
        <span class="hljs-attr">"symfony/console"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.4</span>
        <span class="hljs-attr">"symfony/debug-bundle"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.4</span>
        <span class="hljs-attr">"symfony/dotenv"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.4</span>
        <span class="hljs-attr">"symfony/flex"</span>: <span class="hljs-string">"^1.3.1"</span>, <span class="hljs-comment">// v1.9.10</span>
        <span class="hljs-attr">"symfony/framework-bundle"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.4</span>
        <span class="hljs-attr">"symfony/monolog-bundle"</span>: <span class="hljs-string">"^3.0"</span>, <span class="hljs-comment">// v3.5.0</span>
        <span class="hljs-attr">"symfony/profiler-pack"</span>: <span class="hljs-string">"*"</span>, <span class="hljs-comment">// v1.0.4</span>
        <span class="hljs-attr">"symfony/twig-pack"</span>: <span class="hljs-string">"^1.0"</span>, <span class="hljs-comment">// v1.0.0</span>
        <span class="hljs-attr">"symfony/var-dumper"</span>: <span class="hljs-string">"5.0.*"</span>, <span class="hljs-comment">// v5.0.4</span>
        <span class="hljs-attr">"symfony/webpack-encore-bundle"</span>: <span class="hljs-string">"^1.7"</span>, <span class="hljs-comment">// v1.7.3</span>
        <span class="hljs-attr">"symfony/yaml"</span>: <span class="hljs-string">"5.0.*"</span> <span class="hljs-comment">// v5.0.4</span>
    },
    <span class="hljs-attr">"require-dev"</span>: {
        <span class="hljs-attr">"symfony/profiler-pack"</span>: <span class="hljs-string">"^1.0"</span> <span class="hljs-comment">// v1.0.4</span>
    }
}</code></pre>
                                                            </div>
                    </div>