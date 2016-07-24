
<h1>Creating a blog in Symfony2<a class="headerlink" href="#creating-a-blog-in-symfony2" title="Permalink to this headline">¶</a></h1>
<div class="section" id="introduction">
<h2>Introduction<a class="headerlink" href="#introduction" title="Permalink to this headline">¶</a></h2>
<p>This tutorial will guide you through the process of creating a full featured
blogging website using <a class="reference external" href="http://symfony.com/">Symfony2</a>. The Standard
Distribution of the Symfony2 framework will be used, which includes the main
components you will need when building your own websites. The tutorial is split
into a number of parts, each part covering different aspects of Symfony2 and its
components. This tutorial is aimed to be worked through similar to the
symfony 1 <a class="reference external" href="http://www.symfony-project.org/jobeet/1_4/Doctrine/en/">Jobeet</a>
tutorial.</p>
<div class="section" id="tutorial-parts">
<h3>Tutorial Parts<a class="headerlink" href="#tutorial-parts" title="Permalink to this headline">¶</a></h3>
<div class="toctree-wrapper compound">
<ul>
<li class="toctree-l1"><a class="reference internal" href="docs/configuration-and-templating.html">[Part 1] - Symfony2 Configuration and Templating</a></li>
<li class="toctree-l1"><a class="reference internal" href="docs/validators-and-forms.html">[Part 2] - Contact Page: Validators, Forms and Emailing</a></li>
<li class="toctree-l1"><a class="reference internal" href="docs/doctrine-2-the-blog-model.html">[Part 3] - The Blog Model: Using Doctrine 2 and Data Fixtures</a></li>
<li class="toctree-l1"><a class="reference internal" href="docs/extending-the-model-blog-comments.html">[Part 4] - The Comments Model: Adding comments,  Doctrine Repositories and Migrations</a></li>
<li class="toctree-l1"><a class="reference internal" href="docs/customising-the-view-more-with-twig.html">[Part 5] - Customising the view: Twig extensions, The sidebar and Assetic</a></li>
<li class="toctree-l1"><a class="reference internal" href="docs/testing-unit-and-functional-phpunit.html">[Part 6] - Testing: Unit and Functional with PHPUnit</a></li>
</ul>
</div>
</div>
</div>
<div class="section" id="demo-website">
<h2>Demo Website<a class="headerlink" href="#demo-website" title="Permalink to this headline">¶</a></h2>
<p>The symblog website can be viewed at
<a class="reference external" href="http://symblog.co.uk/">http://symblog.co.uk</a>. The source code is
available via <a class="reference external" href="https://github.com/dsyph3r/symblog">Github</a>. It follows
along with each part of the tutorial</p>
</div>
<div class="section" id="coverage">
<h2>Coverage<a class="headerlink" href="#coverage" title="Permalink to this headline">¶</a></h2>
<p>This tutorial aims to cover the common tasks you are faced with when creating
websites using Symfony2.</p>
<blockquote>
<div><ol class="arabic simple">
<li>Bundles</li>
<li>Controllers</li>
<li>Templating (Using TWIG)</li>
<li>Model - Doctrine 2</li>
<li>Migrations</li>
<li>Data Fixtures</li>
<li>Validators</li>
<li>Forms</li>
<li>Routing</li>
<li>Asset Management</li>
<li>Emailing</li>
<li>Environments</li>
<li>Customising Error pages</li>
<li>Security</li>
<li>The User &amp; Sessions</li>
<li>CRUD Generation</li>
<li>Caching</li>
<li>Testing</li>
<li>Deployment</li>
</ol>
</div></blockquote>
<p>Symfony2 is highly customisable and provides a number of different ways to
perform the same task. Some examples of this include writing configuration
options in YAML, XML, PHP, or Annotation, and creating templates using Twig or
PHP. To keep this tutorial simple we will use YAML and Annotations for
configuration and Twig for templating. The
<a class="reference external" href="http://symfony.com/doc/current/book/index.html">Symfony book</a>
provides a great resource for examples of how to use the other methods.
If other people would like to contribute to the completion of alternative methods
simply fork the repository on <a class="reference external" href="https://github.com/dsyph3r/symblog-docs">Github</a>
and send over the pull requests :)</p>
</div>
<div class="section" id="translations">
<h2>Translations<a class="headerlink" href="#translations" title="Permalink to this headline">¶</a></h2>
<div class="section" id="spanish">
<h3>Spanish<a class="headerlink" href="#spanish" title="Permalink to this headline">¶</a></h3>
<p>Symblog has been translated into <a class="reference external" href="http://symblog.site90.net/">Spanish</a> thanks to the contribution by
<a class="reference external" href="https://twitter.com/#!/esymfony">Lisper</a>.</p>
</div>
<div class="section" id="french">
<h3>French<a class="headerlink" href="#french" title="Permalink to this headline">¶</a></h3>
<p>Symblog has been translated into <a class="reference external" href="http://keiruaprod.fr/symblog-fr/">French</a> thanks to the contribution by
<a class="reference external" href="https://twitter.com/clemkeirua">Clement Keirua</a>.</p>
</div>
<div class="section" id="portuguese">
<h3>Portuguese<a class="headerlink" href="#portuguese" title="Permalink to this headline">¶</a></h3>
<p>Symblog has been translated into <a class="reference external" href="http://symfony2blog.totlab.com.br/">Brazilian Portuguese</a>  thanks to the contribution by
<a class="reference external" href="http://totlab.com.br">TotLab - Pesquisa e Desenvolvimento Web</a>.</p>
</div>
</div>
<div class="section" id="author">
<h2>Author<a class="headerlink" href="#author" title="Permalink to this headline">¶</a></h2>
<p>This tutorial is being created by <a class="reference external" href="http://twitter.com/#!/dsyph3r">dsyph3r</a>.</p>
</div>
<div class="section" id="contributing">
<h2>Contributing<a class="headerlink" href="#contributing" title="Permalink to this headline">¶</a></h2>
<p>The <a class="reference external" href="https://github.com/dsyph3r/symblog-docs">source</a> for this tutorial is available on
Github. If you would like to improve and extend this tutorial simply fork the
project and send over the pull requests. You can also raise issues using the
<a class="reference external" href="https://github.com/dsyph3r/symblog-docs/issues">GitHub Issue Tracker</a>. If any
one is interested in creating a much more visually pleasing design please get in
<a class="reference external" href="http://twitter.com/#!/dsyph3r">touch</a>!</p>
</div>
<div class="section" id="credits">
<h2>Credits<a class="headerlink" href="#credits" title="Permalink to this headline">¶</a></h2>
<p>Special thanks to all the contributors of the
<a class="reference external" href="http://symfony.com/doc/current/">Official Symfony2 documentation</a>. This
provided an invaluable resource of information.</p>
<p>Flag Icons sourced from <a class="reference external" href="http://www.famfamfam.com/lab/icons/flags/">famfamfam</a>.</p>
</div>
<div class="section" id="searching">
<h2>Searching<a class="headerlink" href="#searching" title="Permalink to this headline">¶</a></h2>
<p>Looking for a specific topic? Use the <a class="reference internal" href="search.html"><em>Search Page</em></a>.</p>
</div>
