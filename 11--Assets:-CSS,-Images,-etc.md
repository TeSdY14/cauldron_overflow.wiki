<div class="tab-content p-4">
    <div class="tab-pane active" id="tab-script" role="tabpanel">
        <div class="top-margin-script markdown-content" data-code-blocks-target="wrapper" data-controller="code-blocks">
            <p><span class="subs-paragraph" data-start-time="1.176">We're doing really well, but yikes! </span><span class="subs-paragraph" data-start-time="4.376">Our site is <em>ugly</em>. </span><span class="subs-paragraph" data-start-time="6.996">Time to fix that.</span></p>
            <p><span class="subs-paragraph" data-start-time="8.086">If you download the course code from this page, after you unzip it, </span><span class="subs-paragraph" data-start-time="14.116">you'll find a <code>start/</code> directory with a <code>tutorial/</code> directory inside: </span><span class="subs-paragraph" data-start-time="18.616">the same <code>tutorial/</code> directory you see here. </span><span class="subs-paragraph" data-start-time="21.386">We're going to copy a few files from it over the next few minutes.</span>
            </p>
            <h2 class="headline" id="copying-the-base-layout-amp-main-css-file"><a href="#copying-the-base-layout-amp-main-css-file" title="Permalink to this headline">Copying the
                Base Layout &amp; Main CSS File</a></h2>
            <p><span class="subs-paragraph" data-start-time="25.116">The first is <code>base.html.twig</code>. </span><span class="subs-paragraph" data-start-time="29.486">I'll open it up, copy its contents, close it, and then open <em>our</em> <code>templates/base.html.twig</code>. </span><span class="subs-paragraph" data-start-time="39.176">Paste the new stuff here.</span></p>
            <p></p>
            <div id="codeblock-21a000cf1e">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="21a000cf1e" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                            29 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-21a000cf1e" title="templates/base.html.twig">templates/base.html.twig</a>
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
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> stylesheets %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css"</span> <span class="hljs-attr">integrity</span>=<span class="hljs-string">"sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh"</span> <span class="hljs-attr">crossorigin</span>=<span class="hljs-string">"anonymous"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://fonts.googleapis.com/css?family=Spartan&amp;display=swap"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.12.1/css/all.min.css"</span> <span class="hljs-attr">integrity</span>=<span class="hljs-string">"sha256-mmgLkCYLUQbXn0B1SRqzHar6dCnv9oZFPEC1g1cwlkk="</span> <span class="hljs-attr">crossorigin</span>=<span class="hljs-string">"anonymous"</span> /&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"/css/app.css"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">head</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">body</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">nav</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"navbar navbar-light bg-light"</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"height: 100px;"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">          <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"navbar-brand"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: #444; font-size: 2rem;"</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"pb-1 fad fa-cauldron"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"pl-2 d-inline font-weight-bold"</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: #444;"</span>&gt;</span>Cauldron Overflow<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">          <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">          <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">button</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"btn btn-dark"</span>&gt;</span>Sign up<span class="hljs-tag">&lt;/<span class="hljs-name">button</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">nav</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> body %}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">footer</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mt-5 p-3 text-center"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml">Made with <span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: red;"</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-heart"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span> by the guys and gals at <span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: #444; text-decoration: underline;"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://symfonycasts.com"</span>&gt;</span>SymfonyCasts<span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">footer</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> javascripts %}</span><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">body</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">html</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="41.426">This was <em>not</em> a huge change: this added some CSS files - </span><span class="subs-paragraph" data-start-time="45.716">including Bootstrap - and some basic HTML markup. </span><span class="subs-paragraph" data-start-time="49.976">But we have the same blocks as before: <code>{% block body %}</code> in the middle, <code>{% block javascripts %}</code>, </span><span class="subs-paragraph" data-start-time="55.356"><code>{% block title %}</code>, etc.</span></p>
            <p><span class="subs-paragraph" data-start-time="55.356">Notice that the link tags are <em>inside</em> a block called <code>stylesheets</code>. </span><span class="subs-paragraph" data-start-time="63.936">But that's not important yet. </span><span class="subs-paragraph" data-start-time="66.696">I'll explain why it's done that way a bit later.</span></p>
            <p></p>
            <div id="codeblock-13ee9de667">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="13ee9de667" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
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
                            <a href="#codeblock-13ee9de667" title="templates/base.html.twig">templates/base.html.twig</a>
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
                        <tr data-code-blocks-lines-end-gap-line-value="5" data-code-blocks-lines-guid-value="13ee9de667" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 5
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> stylesheets %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css"</span> <span class="hljs-attr">integrity</span>=<span class="hljs-string">"sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh"</span> <span class="hljs-attr">crossorigin</span>=<span class="hljs-string">"anonymous"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://fonts.googleapis.com/css?family=Spartan&amp;display=swap"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.12.1/css/all.min.css"</span> <span class="hljs-attr">integrity</span>=<span class="hljs-string">"sha256-mmgLkCYLUQbXn0B1SRqzHar6dCnv9oZFPEC1g1cwlkk="</span> <span class="hljs-attr">crossorigin</span>=<span class="hljs-string">"anonymous"</span> /&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"/css/app.css"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">head</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="27" data-code-blocks-lines-guid-value="13ee9de667" data-code-blocks-lines-start-gap-line-value="13" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 13 - 27
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">html</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="70.176">One of the link tags is pointing to <code>/css/app.css</code>. </span><span class="subs-paragraph" data-start-time="75.536">That's <em>another</em> file that lives in this <code>tutorial/</code> directory. </span><span class="subs-paragraph" data-start-time="79.316">In fact, select the <code>images/</code> directory <em>and</em> <code>app.css</code> and copy both. </span><span class="subs-paragraph" data-start-time="85.336">Now, select the <code>public/</code> folder and paste. </span><span class="subs-paragraph" data-start-time="91.546">Add another <code>css/</code> directory and move <code>app.css</code> inside.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="100.006">Remember: the <code>public/</code> directory is our document root. </span><span class="subs-paragraph" data-start-time="103.436">So if you need a file to be accessible by a user's browser, it needs to live here. </span><span class="subs-paragraph" data-start-time="110.506">The path <code>/css/app.css</code> will load this <code>public/css/app.css</code> file.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="119.056">Let's see what this looks like! </span><span class="subs-paragraph" data-start-time="120.996">Spin over to your browser and refresh. </span><span class="subs-paragraph" data-start-time="123.946"><em>Much</em> better. </span><span class="subs-paragraph" data-start-time="125.546">The middle still looks terrible... </span><span class="subs-paragraph" data-start-time="127.986">but that's because we haven't added any markup to the template for this page.</span>
            </p>
            <h2 class="headline" id="does-symfony-care-about-your-assets"><a href="#does-symfony-care-about-your-assets" title="Permalink to this headline">Does
                Symfony Care about your Assets</a></h2>
            <p><span class="subs-paragraph" data-start-time="132.636">So let me ask a question... </span><span class="subs-paragraph" data-start-time="135.406">and answer it: what features does Symfony offer when it comes to CSS and JavaScript? </span><span class="subs-paragraph" data-start-time="142.976">The answer is... </span><span class="subs-paragraph" data-start-time="144.146">none... or a lot!</span></p>
            <p><span class="subs-paragraph" data-start-time="146.446">Symfony has two different levels of integration with CSS and JavaScript. </span><span class="subs-paragraph" data-start-time="152.516">Right now, we're using the basic level. </span><span class="subs-paragraph" data-start-time="155.706">Really, right now, Symfony isn't doing <em>anything</em> for us: we created a CSS file, </span><span class="subs-paragraph" data-start-time="162.306">then added a very traditional link tag to it in HTML. </span><span class="subs-paragraph" data-start-time="166.916">Symfony is doing <em>nothing</em>: it's all up to you.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="171.146">The <em>other</em>, <em>bigger</em> level of integration is to use something called Webpack Encore: </span><span class="subs-paragraph" data-start-time="177.156">a <em>fantastic</em> library that handles minification, Sass support, </span><span class="subs-paragraph" data-start-time="182.216">React or Vue.js support and many other things. </span><span class="subs-paragraph" data-start-time="185.966">I'll give you a crash course into Webpack Encore at the end of this tutorial.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="190.626">But right now, we're going to keep it simple: you create CSS or JavaScript files, </span><span class="subs-paragraph" data-start-time="195.716">put them in the <code>public/</code> directory, and then create <code>link</code> or <code>script</code> tags that point to them.</span>
            </p>
            <h2 class="headline" id="the-not-so-important-asset-function"><a href="#the-not-so-important-asset-function" title="Permalink to this headline">The
                Not-So-Important asset() Function</a></h2>
            <p><span class="subs-paragraph" data-start-time="201.346">Well, actually, even with this, "basic" integration, </span><span class="subs-paragraph" data-start-time="205.096">there is <em>one</em> small Symfony feature you should use.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="209.146">Before I show you, go into your PhpStorm preference... </span><span class="subs-paragraph" data-start-time="212.886">and search again for "Symfony" to find the Symfony plugin. </span><span class="subs-paragraph" data-start-time="216.826">See this web directory option? </span><span class="subs-paragraph" data-start-time="219.926">Change that to <code>public/</code> - this was called <code>web/</code> in older versions of Symfony. </span><span class="subs-paragraph" data-start-time="225.746">This will give us better auto-completion soon. </span><span class="subs-paragraph" data-start-time="228.546">Hit "Ok".</span></p>
            <p><span class="subs-paragraph" data-start-time="228.546">Here's the deal: whenever you reference a static file on your site - </span><span class="subs-paragraph" data-start-time="234.426">like a CSS file, JavaScript file or image, instead of just putting <code>/css/app.css</code>, </span><span class="subs-paragraph" data-start-time="242.536">you should use a Twig function called <code>asset()</code>. </span><span class="subs-paragraph" data-start-time="246.076">So, <code>{{ asset() }}</code> and then the <em>same</em> path as before, but without the opening <code>/</code>: <code>css/app.css</code>.</span>
            </p>
            <p></p>
            <div id="codeblock-e90509371d">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="e90509371d" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="29" data-controller="code-blocks">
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
                            <a href="#codeblock-e90509371d" title="templates/base.html.twig">templates/base.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="1" data-code-blocks-lines-guid-value="e90509371d" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 1
                            </td>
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
                        <tr data-code-blocks-lines-end-gap-line-value="5" data-code-blocks-lines-guid-value="e90509371d" data-code-blocks-lines-start-gap-line-value="4" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 4 - 5
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> stylesheets %}</span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="9" data-code-blocks-lines-guid-value="e90509371d" data-code-blocks-lines-start-gap-line-value="7" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 7 - 9
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">link</span> <span class="hljs-attr">rel</span>=<span class="hljs-string">"stylesheet"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"</span></span></span><span class="hljs-template-variable">{{ asset('css/app.css') }}</span><span class="xml"><span class="hljs-tag"><span class="hljs-string">"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">head</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="27" data-code-blocks-lines-guid-value="e90509371d" data-code-blocks-lines-start-gap-line-value="13" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 13 - 27
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">html</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="257.416">What does this super-cool-looking <code>asset()</code> function do? </span><span class="subs-paragraph" data-start-time="261.316">Almost... nothing. </span><span class="subs-paragraph" data-start-time="263.216">In fact, this will output the <em>exact</em> same path as before: <code>/css/app.css</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="271.356">So why are we bothering to use a function that does nothing? </span><span class="subs-paragraph" data-start-time="275.916">Well, it <em>does</em> do <em>two</em> things... </span><span class="subs-paragraph" data-start-time="278.516">which you may or may not care about. </span><span class="subs-paragraph" data-start-time="280.806">First, if you decide to deploy your app to a <em>subdirectory</em> of a domain - </span><span class="subs-paragraph" data-start-time="286.996">like <code>ILikeMagic.com/cauldron_overflow</code>, </span><span class="subs-paragraph" data-start-time="291.806">the <code>asset()</code> function will automatically prefix all the paths with <code>/cauldron_overflow</code>. </span><span class="subs-paragraph" data-start-time="298.866"><em>Super</em> great... </span><span class="subs-paragraph" data-start-time="299.976">if you care.</span></p>
            <p><span class="subs-paragraph" data-start-time="301.386">The <em>second</em> thing it does is more useful: if you decide to deploy your assets to a CDN, </span><span class="subs-paragraph" data-start-time="308.946">by adding one line to one config file, suddenly, </span><span class="subs-paragraph" data-start-time="313.116">Symfony will prefix <em>every</em> path with the URL to your CDN.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="317.506">So... it's really not <em>that</em> important, but if you use <code>asset()</code> everywhere, </span><span class="subs-paragraph" data-start-time="324.016">you'll be happy later when you need it.</span></p>
            <p><span class="subs-paragraph" data-start-time="326.546">But... if we move over and refresh... </span><span class="subs-paragraph" data-start-time="329.226">surprise! It explodes!</span></p>
            <blockquote><p><span class="subs-paragraph" data-start-time="332.816">Did you forget to run <code>composer require symfony/asset</code>? </span><span class="subs-paragraph" data-start-time="336.956">Unknown function <code>asset</code>.</span></p>
            </blockquote>
            <p><span class="subs-paragraph" data-start-time="338.946">How cool is that? </span><span class="subs-paragraph" data-start-time="340.576">Remember, Symfony starts small: you install things <em>when</em> you need them. </span><span class="subs-paragraph" data-start-time="345.976">In this case, we're trying to use a feature that's not installed... </span><span class="subs-paragraph" data-start-time="350.126">so Symfony gives us the <em>exact</em> command we need to run. </span><span class="subs-paragraph" data-start-time="355.206">Copy it, move over and go:</span></p>
            <div class="terminal-wrapper">
                <div class="terminal-controls"><span></span><span></span><span></span></div>
                <pre class="notranslate"><code class="language-bash hljs"><div class="line"><span class="subs-paragraph" data-start-time="355.206">composer require symfony/asset</span></div></code></pre>
            </div>
            <p><span class="subs-paragraph" data-start-time="355.206">When this finishes... </span><span class="subs-paragraph" data-start-time="366.076">move back over and... </span><span class="subs-paragraph" data-start-time="367.846">it works. If you look at the HTML source and search for <code>app.css</code>... </span><span class="subs-paragraph" data-start-time="374.066">yep! It's printing the same path as before.</span>
            </p>
            <h2 class="headline" id="making-the-show-page-pretty"><a href="#making-the-show-page-pretty" title="Permalink to this headline">Making the
                "show" page Pretty</a></h2>
            <p><span class="subs-paragraph" data-start-time="379.916">Let's make the middle of our page look a bit nicer. </span><span class="subs-paragraph" data-start-time="382.846">Back in the <code>tutorial/</code> directory, open <code>show.html.twig</code>, copy its contents, close it, </span><span class="subs-paragraph" data-start-time="389.546">then open up our version: <code>templates/question/show.html.twig</code>. </span><span class="subs-paragraph" data-start-time="395.496">Paste the new code.</span></p>
            <p></p>
            <div id="codeblock-7807b55f2a">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="7807b55f2a" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="59" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 59 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-7807b55f2a" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"container"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-12"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h2</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"my-4"</span>&gt;</span>Question<span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"box-shadow: 2px 3px 9px 4px rgba(0,0,0,0.04);"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-container-show p-4"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-2 text-center"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"/images/tisha.png"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"100"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"100"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-title-show"</span>&gt;</span></span><span class="hljs-template-variable">{{ question }}</span><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-display p-3"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-quote-left mr-3"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-inline"</span>&gt;</span>I've been turned into a cat, any thoughts on how to turn back? While I'm adorable, I don't really care for cat food.<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"pt-4"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">strong</span>&gt;</span>--Tisha<span class="hljs-tag">&lt;/<span class="hljs-name">strong</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="29"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-flex justify-content-between my-4"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="31"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h2</span> <span class="hljs-attr">class</span>=<span class="hljs-string">""</span>&gt;</span>Answers <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"font-size:1.2rem;"</span>&gt;</span>(</span><span class="hljs-template-variable">{{ answers|<span class="hljs-keyword">length</span> }}</span><span class="xml">)<span class="hljs-tag">&lt;/<span class="hljs-name">span</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="32"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">button</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"btn btn-sm btn-secondary"</span>&gt;</span>Submit an Answer<span class="hljs-tag">&lt;/<span class="hljs-name">button</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="33"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="34"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="35"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="36"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">ul</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"list-unstyled"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="38"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">for</span></span> answer in answers %}</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="39"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">li</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mb-4"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="40"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-flex justify-content-center"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="41"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mr-2 pt-2"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="42"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"/images/tisha.png"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"50"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"50"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="43"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="44"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mr-3 pt-2"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="45"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="hljs-template-variable">{{ answer }}</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="46"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span>&gt;</span>-- Mallory<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="47"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="48"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-arrows flex-fill pt-2"</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"min-width: 90px;"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="49"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-up"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-up"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="50"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-down"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-down"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="51"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">span</span>&gt;</span>+ 6<span class="hljs-tag">&lt;/<span class="hljs-name">span</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="52"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="53"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="54"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">li</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="55"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endfor</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="56"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">ul</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="57"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="58"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="397.346">Once again, there's nothing important happening here: </span><span class="subs-paragraph" data-start-time="401.046">we're still overriding the same <code>title</code> and <code>body</code> blocks. </span><span class="subs-paragraph" data-start-time="404.416">We're still using the same <code>question</code> variable and we're still looping over the <code>answers</code> down here. </span><span class="subs-paragraph" data-start-time="410.646">There's just a lot of extra markup... </span><span class="subs-paragraph" data-start-time="413.406">which... ya know... </span><span class="subs-paragraph" data-start-time="414.696">makes things pretty.</span></p>
            <p><span class="subs-paragraph" data-start-time="416.946">When we refresh... </span><span class="subs-paragraph" data-start-time="418.416">see! Pretty! </span><span class="subs-paragraph" data-start-time="421.506">Back in the template, notice that this page has a few <code>img</code> tags... </span><span class="subs-paragraph" data-start-time="426.046">but these are <em>not</em> using the <code>asset()</code> function. </span><span class="subs-paragraph" data-start-time="429.186">Let's fix that. </span><span class="subs-paragraph" data-start-time="430.396">I'll use a shortcut! </span><span class="subs-paragraph" data-start-time="432.406">I can just type "tisha", hit tab and... </span><span class="subs-paragraph" data-start-time="436.016">boom! It takes care of the rest. </span><span class="subs-paragraph" data-start-time="438.336">Search for <code>img</code>... </span><span class="subs-paragraph" data-start-time="441.686">and replace this one too with "tisha". </span><span class="subs-paragraph" data-start-time="445.246">Wondering who tisha is? </span><span class="subs-paragraph" data-start-time="447.406">Oh, just one of the several cats we keep on staff here at SymfonyCasts. </span><span class="subs-paragraph" data-start-time="452.676">This one manages Vladimir.</span></p>
            <p></p>
            <div id="codeblock-c3b798bd91">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="c3b798bd91" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="59" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info">
                        <span class="js-expand-all" data-action="click->code-blocks#loadAllLines" data-original-title="Show All Lines" data-placement="top" data-toggle="tooltip" title="">
                <i class="fa fa-expand js-icon-load-more"></i>
                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
            </span> 59 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-c3b798bd91" title="templates/question/show.html.twig">templates/question/show.html.twig</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="4" data-code-blocks-lines-guid-value="c3b798bd91" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">block</span></span> body %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"container"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-12"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="9" data-code-blocks-lines-guid-value="c3b798bd91" data-code-blocks-lines-start-gap-line-value="9" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... line 9
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"box-shadow: 2px 3px 9px 4px rgba(0,0,0,0.04);"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-container-show p-4"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-2 text-center"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"</span></span></span><span class="hljs-template-variable">{{ asset('images/tisha.png') }}</span><span class="xml"><span class="hljs-tag"><span class="hljs-string">"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"100"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"100"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="23" data-code-blocks-lines-guid-value="c3b798bd91" data-code-blocks-lines-start-gap-line-value="16" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 16 - 23
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="36" data-code-blocks-lines-guid-value="c3b798bd91" data-code-blocks-lines-start-gap-line-value="29" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 29 - 36
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">ul</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"list-unstyled"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="38"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">for</span></span> answer in answers %}</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="39"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">li</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mb-4"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="40"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-flex justify-content-center"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="41"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"mr-2 pt-2"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="42"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"</span></span></span><span class="hljs-template-variable">{{ asset('images/tisha.png') }}</span><span class="xml"><span class="hljs-tag"><span class="hljs-string">"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"50"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"50"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="43"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="52" data-code-blocks-lines-guid-value="c3b798bd91" data-code-blocks-lines-start-gap-line-value="44" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 44 - 52
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="53"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="54"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">li</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="55"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endfor</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="56"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">ul</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="57"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="58"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="455.076">By the way, in a real app, instead of these images being static files in our project, </span><span class="subs-paragraph" data-start-time="460.276">that might be files that users <em>upload</em>. </span><span class="subs-paragraph" data-start-time="463.276">Don't worry: we have an entire tutorial on <a href="https://symfonycasts.com/screencast/symfony-uploads">handling file uploads</a>.</span></p>
            <p><span class="subs-paragraph" data-start-time="463.276"></span><span class="subs-paragraph" data-start-time="468.546">Make sure this works and... </span><span class="subs-paragraph" data-start-time="470.636">it does.</span></p>
            <h2 class="headline" id="styling-the-homepage"><a href="#styling-the-homepage" title="Permalink to this headline">Styling the
                Homepage</a></h2>
            <p><span class="subs-paragraph" data-start-time="470.636">The <em>last</em> page that we haven't styled is the homepage... </span><span class="subs-paragraph" data-start-time="475.386">which right now... </span><span class="subs-paragraph" data-start-time="476.486">prints some text. </span><span class="subs-paragraph" data-start-time="478.966">Open its controller: <code>src/Controller/QuestionController.php</code>. </span><span class="subs-paragraph" data-start-time="483.606">Yep! It's just <code>return new Response()</code> and text. </span><span class="subs-paragraph" data-start-time="487.656">We can do better. </span><span class="subs-paragraph" data-start-time="488.816">Replace this with <code>return $this-&gt;render()</code>. </span><span class="subs-paragraph" data-start-time="492.576">Let's call the template <code>question/homepage.html.twig</code>. </span><span class="subs-paragraph" data-start-time="496.796">And... right now... </span><span class="subs-paragraph" data-start-time="498.416">I don't think we need to pass any variables into the template... </span><span class="subs-paragraph" data-start-time="502.046">so I'll leave the second argument off.</span></p>
            <p></p>
            <div id="codeblock-597721a2c8">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="597721a2c8" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="36" data-controller="code-blocks">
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
                            <a href="#codeblock-597721a2c8" title="src/Controller/QuestionController.php">src/Controller/QuestionController.php</a>
                        </div>
                    </div>
                    <table class="hljs code-block-table">
                        <tbody class="js-tr-container">
                        <tr data-code-blocks-lines-end-gap-line-value="8" data-code-blocks-lines-guid-value="597721a2c8" data-code-blocks-lines-start-gap-line-value="1" data-controller="code-blocks-lines">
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
                        <tr data-code-blocks-lines-end-gap-line-value="13" data-code-blocks-lines-guid-value="597721a2c8" data-code-blocks-lines-start-gap-line-value="11" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 11 - 13
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">homepage</span><span class="hljs-params">()</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    {</span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="hljs-keyword">return</span> <span class="hljs-keyword">$this</span>-&gt;render(<span class="hljs-string">'question/homepage.html.twig'</span>);</span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    }</span></td>
                        </tr>
                        <tr data-code-blocks-lines-end-gap-line-value="34" data-code-blocks-lines-guid-value="597721a2c8" data-code-blocks-lines-start-gap-line-value="18" data-controller="code-blocks-lines">
                            <td class="line-number line-number-expandable js-load-more" data-action="click->code-blocks-lines#loadMoreLines" data-last="0" data-original-title="Show Lines" data-placement="left" data-toggle="tooltip" title="">
                                <i class="fa fa-arrows-v fa-fw js-icon-load-more"></i>
                                <i class="fa fa-spinner fa-spin js-icon-loading"></i>
                            </td>
                            <td class="gap-line">
                                ... lines 18 - 34
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="35"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">}</span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="505.716">Inside <code>templates/question/</code>, create the new file: <code>homepage.html.twig</code>.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="512.476">Most templates start the <em>exact</em> same way. </span><span class="subs-paragraph" data-start-time="515.956">Yay consistency! </span><span class="subs-paragraph" data-start-time="518.046">On top, <code>{% extends 'base.html.twig' %}</code>, <code>{% block body %}</code> and <code>{% endblock %}</code>. </span><span class="subs-paragraph" data-start-time="527.926">In between, add some markup so we can see if this is working.</span>
            </p>
            <p></p>
            <div id="codeblock-34a7e7af54">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="34a7e7af54" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="6" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 6 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-34a7e7af54" title="templates/question/homepage.html.twig">templates/question/homepage.html.twig</a>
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span>&gt;</span>Voilà<span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="533.136">Ok... refresh the page and... </span><span class="subs-paragraph" data-start-time="535.776">excellent! </span><span class="subs-paragraph" data-start-time="536.906">Except for the "this looks totally awful" part.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="540.956">Let's steal some code from the <code>tutorial/</code> directory <em>one</em> last time. </span><span class="subs-paragraph" data-start-time="545.136">Open <code>homepage.html.twig</code>. </span><span class="subs-paragraph" data-start-time="547.806">This is <em>just</em> a bunch of hardcoded markup to make things look nicer. </span><span class="subs-paragraph" data-start-time="552.706">Copy it, close that file... </span><span class="subs-paragraph" data-start-time="556.376">and then paste it over our <code>homepage.html.twig</code> code.</span>
            </p>
            <p></p>
            <div id="codeblock-5a7ba368ed">
                <div class="code-block-wrapper notranslate" data-code-blocks-guid-value="5a7ba368ed" data-code-blocks-target="wrapper" data-code-blocks-total-lines-value="76" data-controller="code-blocks">
                    <div class="meta">
                        <div class="actions">
                            <span class="fa fa-clipboard js-activate-clipboard" data-original-title="Copy&nbsp;Code" data-placement="top" data-toggle="tooltip" title=""></span>
                        </div>
                        <div class="info"> 76 lines
                            <span class="meta-divider"></span>
                            <a href="#codeblock-5a7ba368ed" title="templates/question/homepage.html.twig">templates/question/homepage.html.twig</a>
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
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="4"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"jumbotron-img jumbotron jumbotron-fluid"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="5"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"container"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="6"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">h1</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"display-4"</span>&gt;</span>Your Questions Answered<span class="hljs-tag">&lt;/<span class="hljs-name">h1</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="7"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"lead"</span>&gt;</span>And even answers for those questions you didn't think to ask!<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="8"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="9"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="10"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"container"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="11"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row mb-3"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="12"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="13"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">button</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"btn btn-question"</span>&gt;</span>Ask a Question<span class="hljs-tag">&lt;/<span class="hljs-name">button</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="14"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="15"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="16"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="17"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-12"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="18"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"box-shadow: 2px 3px 9px 4px rgba(0,0,0,0.04);"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="19"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-container p-4"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="20"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="21"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-2 text-center"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="22"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"</span></span></span><span class="hljs-template-variable">{{ asset('images/tisha.png') }}</span><span class="xml"><span class="hljs-tag"><span class="hljs-string">"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"100"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"100"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="23"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-block mt-3 vote-arrows"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="24"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-up"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-up"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="25"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-down"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-down"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="26"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="27"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="28"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="29"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-title"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">h2</span>&gt;</span>Reversing a Spell<span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="30"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-display p-3"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="31"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-quote-left mr-3"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="32"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-inline"</span>&gt;</span>I've been turned into a cat, any thoughts on how to turn back? While I'm adorable, I don't really care for cat food.<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="33"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"pt-4"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">strong</span>&gt;</span>--Tisha<span class="hljs-tag">&lt;/<span class="hljs-name">strong</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="34"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="35"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="36"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="37"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="38"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"answer-link"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: #fff;"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="39"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-display-response text-center p-3"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="40"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-magic magic-wand"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span> 6 answers</span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="41"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="42"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="43"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="44"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="45"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="46"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-12 mt-3"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="47"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-container p-4"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="48"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"row"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="49"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col-2 text-center"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="50"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"</span></span></span><span class="hljs-template-variable">{{ asset('images/magic-photo.png') }}</span><span class="xml"><span class="hljs-tag"><span class="hljs-string">"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"100"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"100"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="51"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-block mt-3 vote-arrows"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="52"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-up"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-up"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="53"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"vote-down"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"far fa-arrow-alt-circle-down"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="54"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="55"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="56"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"col"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="57"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-title"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">h2</span>&gt;</span>Pausing a Spell<span class="hljs-tag">&lt;/<span class="hljs-name">h2</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="58"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-display p-3"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="59"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-quote-left mr-3"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="60"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"d-inline"</span>&gt;</span>I mastered the floating card, but now how do I get it back to the ground?<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="61"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"pt-4"</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">strong</span>&gt;</span>--Jerry<span class="hljs-tag">&lt;/<span class="hljs-name">strong</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="62"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="63"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="64"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="65"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="66"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">a</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"answer-link"</span> <span class="hljs-attr">href</span>=<span class="hljs-string">"#"</span> <span class="hljs-attr">style</span>=<span class="hljs-string">"color: #fff;"</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="67"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"q-display-response text-center p-3"</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="68"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">i</span> <span class="hljs-attr">class</span>=<span class="hljs-string">"fa fa-magic magic-wand"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">i</span>&gt;</span> 15 answers</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="69"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">                <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="70"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">            <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">a</span>&gt;</span></span></span></td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="71"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">        <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="72"></td>
                            <td class="blob-code"><span class="blob-code-wrapper">    <span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="73"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="xml"><span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="74"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"><span class="hljs-template-tag">{% <span class="hljs-name"><span class="hljs-keyword">endblock</span></span> %}</span></span>
                            </td>
                        </tr>
                        <tr>
                            <td class="line-number line-number-displayed" data-line-number-displayed="75"></td>
                            <td class="blob-code"><span class="blob-code-wrapper"></span></td>
                        </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p><span class="subs-paragraph" data-start-time="561.236">And now... </span><span class="subs-paragraph" data-start-time="562.516">it looks <em>much</em> better.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="564.326">So that's the <em>basic</em> CSS and JavaScript integration inside </span><span class="subs-paragraph" data-start-time="569.686">of Symfony: you manage it yourself. </span><span class="subs-paragraph" data-start-time="572.876">Sure, you <em>should</em> use this <code>asset()</code> function, but it's not doing anything too impressive.</span>
            </p>
            <p><span class="subs-paragraph" data-start-time="578.156">If you want more, you're in luck! </span><span class="subs-paragraph" data-start-time="581.396">In the <em>last</em> chapter, we'll take our assets up to the next level. </span><span class="subs-paragraph" data-start-time="585.376">You're going to love it.</span></p>
            <p><span class="subs-paragraph" data-start-time="586.876">Next: our site now has some links on it! </span><span class="subs-paragraph" data-start-time="590.976">And they all go nowhere! </span><span class="subs-paragraph" data-start-time="593.986">Let's learn how to generate URLs to routes.</span>
            </p>
        </div>
    </div>
</div>