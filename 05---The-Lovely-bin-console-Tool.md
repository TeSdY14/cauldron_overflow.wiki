<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.006">Let's commit our progress so far. </span><span class="subs-paragraph" data-start-time="3.396">I'll clear the screen and run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="3.396">git status</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="3.396">Interesting: </span><span class="subs-paragraph" data-start-time="8.776">there are a few <em>new</em> files here that I didn't create. </span><span class="subs-paragraph" data-start-time="13.646">Don't worry: we're going to talk about that <em>exactly</em> in the next chapter. </span><span class="subs-paragraph" data-start-time="18.816">Add everything with:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="18.816">git add .</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="22.106"><em>Normally</em>... </span><span class="subs-paragraph" data-start-time="23.166">this command can be dangerous - </span><span class="subs-paragraph" data-start-time="25.506">we might accidentally add some files that we <em>don't</em> want to commit! </span><span class="subs-paragraph" data-start-time="31.126">Fortunately, our project came with a pre-filled <code>.gitignore</code> file </span><span class="subs-paragraph" data-start-time="36.096">which ignores the important stuff, like <code>vendor/</code> and some other paths we'll talk about later. </span><span class="subs-paragraph" data-start-time="41.766">For example, <code>var/</code> holds cache and log files. </span><span class="subs-paragraph" data-start-time="46.646">The point is, Symfony has our back.</span></p>
            <p><span class="subs-paragraph" data-start-time="51.346">Commit with:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="51.346">git commit -m <span class="hljs-string">"we are ROCKING this Symfony thing"</span></span></div></code></pre>
            </div>
            <h2 class="headline" id="hello-bin-console-command"><a href="#hello-bin-console-command" title="Permalink to this headline">Hello bin/console
                Command</a></h2>
            <p><span class="subs-paragraph" data-start-time="51.346">You can interact </span><span class="subs-paragraph" data-start-time="59.276">with your Symfony app in <em>two</em> different ways. </span><span class="subs-paragraph" data-start-time="62.116">The first is by loading a page in your browser. </span><span class="subs-paragraph" data-start-time="64.896">The <em>second</em> is with a handy command-line script called <code>bin/console</code>. </span><span class="subs-paragraph" data-start-time="70.496">At your terminal, run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="70.496">php bin/console</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="70.496">Woh! </span><span class="subs-paragraph" data-start-time="76.236">This command lists a <em>bunch</em> of different things you can do with it, </span><span class="subs-paragraph" data-start-time="80.956">including a <em>lot</em> of debugging tools. </span><span class="subs-paragraph" data-start-time="84.046">Now, just to demystify this a little, there is <em>literally</em> a <code>bin/</code> directory in our app </span><span class="subs-paragraph" data-start-time="90.526">with a file called <code>console</code> inside. </span><span class="subs-paragraph" data-start-time="94.106">So this <code>bin/console</code> thing is not some global command that got installed on our system: </span><span class="subs-paragraph" data-start-time="99.856">we are literally executing a physical PHP file.</span></p>
            <p><span class="subs-paragraph" data-start-time="105.606">The <code>bin/console</code> command can do <em>many</em> things - </span><span class="subs-paragraph" data-start-time="108.216">and we'll discover my favorite features along the way. </span><span class="subs-paragraph" data-start-time="111.696">For example, want to see a list of <em>every</em> route in your app? </span><span class="subs-paragraph" data-start-time="115.986">Run:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="115.986">php bin/console debug:router</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="115.986">Yep! </span><span class="subs-paragraph" data-start-time="121.976">There are our <em>two</em> routes... </span><span class="subs-paragraph" data-start-time="123.986">plus another one that Symfony adds automatically during development.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="129.216">The <code>bin/console</code> tool <em>already</em> contains <em>many</em> useful commands like this. </span><span class="subs-paragraph" data-start-time="134.266">But the list of commands it supports is <em>not</em> static. </span><span class="subs-paragraph" data-start-time="139.186">New commands can be added by <em>us</em>... </span><span class="subs-paragraph" data-start-time="142.116"><em>or</em> by new packages that we install into our project. </span><span class="subs-paragraph" data-start-time="146.366">That's my "not-so-subtle" foreshadowing.</span></p>
            <p><span class="subs-paragraph" data-start-time="150.446">Next: let's talk about Symfony Flex, Composer aliases and the recipes system. </span><span class="subs-paragraph" data-start-time="156.886">Basically, the tools that makes Symfony truly unique.</span>
            </p>
        </div>
    </div>
</div>