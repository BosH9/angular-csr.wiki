<section class="post-full-content">
                <div class="post-content">
                    <p>With the advent of Signals in Angular, we now have available a brand new way of authoring components in Angular using signal-based APIs, and <em>without</em> decorators.</p>
<p>A big part of this new way of writing components is the introduction of <strong>signal-based template queries</strong>:</p>
<ul>
<li>viewChild()</li>
<li>contentChild()</li>
<li>viewChildren()</li>
<li>contentChildren()</li>
</ul>
<p>These APIs are a new signal-based alternative to the traditional decorator-based template queries like <code>@ViewChild</code>, <code>@ContentChild</code>, <code>@ViewChildren</code>, and<br>
<code>@ContentChildren</code>.</p>
<p>They work in the exact same way, except that:</p>
<ul>
<li>they are signal-based</li>
<li>they are easier to understand and use</li>
<li>they are easy to integrate with other signals</li>
<li>and they usually don't require the need for lifecycle hooks</li>
</ul>
<p>In this comprehensive guide, we'll delve into the intricacies of these signal queries, exploring their syntax, usage patterns, and advantages over traditional decorator-based queries.</p>
<p>Whether you're a seasoned Angular developer or a newcomer, there is something for everybody in this guide.</p>
<p>So without further ado, let's dive right in!</p>
<h2 id="table-of-contents">Table of Contents</h2>
<ul>
<li>What is viewChild()?</li>
<li>Querying plain HTML elements with viewChild()</li>
<li>What happens if the value of a template variable occurs more than once</li>
<li>viewChild() and Component Queries</li>
<li>How does the viewChild() signal query work?</li>
<li>Setting "read" on viewChild()</li>
<li>Making viewChild() to be required</li>
<li>What is viewChildren()?</li>
<li>Query components with <code>viewChildren()</code></li>
<li>Query-based on template references with <code>viewChildren()</code></li>
<li>viewChildren() arguments</li>
<li>Read different types of elements with <code>viewChildren()</code></li>
<li>Differences between <code>viewChildren()</code> and <code>viewChild()</code> signal queries</li>
<li>What is contentChild()?</li>
<li>contentChild and template reference variables</li>
<li>contentChild() and Component Queries</li>
<li>Deriving values from contentChild() signal</li>
<li>Responding to contentChild() changes</li>
<li>Using "read" on contentChild()</li>
<li>Making contentChild() to be required</li>
<li>What is contentChildren()?</li>
<li>Querying multiple elements with <code>contentChildren()</code></li>
<li>Querying multiple components with <code>contentChildren()</code></li>
<li>Read different types of elements with <code>contentChildren()</code> using the <code>read</code> option</li>
<li>Traverse into projected content descendants with <code>contentChildren()</code></li>
<li>Can I get undefined in my viewChild and contentChild queries?</li>
<li>Can we call viewChild, contentChild outside of component and directive property initializers?</li>
<li>Advantages of signal queries over decorator-based queries</li>
<li>Summary</li>
</ul>
<h2 id="related-posts">Related posts</h2>
<p>Notice that this post covers only the new signal-based alternatives for template querying. If you are looking to learn about the previous @ViewChild, @ViewChildren, you can read all about them here:</p>
<p><a href="https://blog.angular-university.io/angular-viewchild/">Angular @ViewChild: In-Depth Explanation (All Features Covered)</a></p>
<p>And if you are looking to learn about the previous @ContentChild, @ContentChildren you can read all about it here:</p>
<p><a href="https://blog.angular-university.io/angular-ng-content/">Angular ng-content and Content Projection: Complete Guide</a></p>
<h2 id="what-is-viewchild">What is viewChild()?</h2>
<p><code>viewChild</code> is a signal-based query used to retrieve elements from the component's template.</p>
<p>These elements can be either instances of other Angular components or just plain HTML elements.</p>
<p>The <code>viewChild</code> signal query does the same thing as the @ViewChild decorator.</p>
<p>Let's start by learning how to query plain HTML elements, and later we will learn how to query components.</p>
<h2 id="querying-plain-html-elements-with-viewchild">Querying plain HTML elements with viewChild()</h2>
<p>To query an element from the template, we need to assign it a template reference, using the # syntax.</p>
<p>Here is how it works:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
    selector<span class="token operator">:</span> <span class="token string">"book"</span><span class="token punctuation">,</span>
    template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div&gt;
      &lt;b #title&gt;Title&lt;/b&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookComponent</span> <span class="token punctuation">{</span>

    title <span class="token operator">=</span> <span class="token generic-function"><span class="token function">viewChild</span><span class="token generic class-name"><span class="token operator">&lt;</span>ElementRef<span class="token operator">&gt;</span></span></span><span class="token punctuation">(</span><span class="token string">"title"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
            <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Title: "</span><span class="token punctuation">,</span> 
            <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">title</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token operator">?.</span>nativeElement<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>As you can see, we have assigned the #title template reference to the  <strong>native HTML element</strong>.</p>
<p>Then we used the <code>viewChild</code> signal query to query the HTML element with the template reference named #title.</p>
<p>The <code>viewChild</code> signal query returns a signal whose emitted value <em>is</em> the queried element itself, although wrapped in an <code>ElementRef</code>.</p>
<p>So if we want access to the result of the query, all we have to do is to subscribe to the <code>title</code> query signal using any of the signal-based APIs like <code>effect()</code> or<br>
<code>computed()</code>.</p>
<h2 id="what-is-the-value-returned-by-this-signal">What is the value returned by this signal?</h2>
<p>Notice that to access the actual native HTML element, we still have to access the nativeElement property of the signal value.</p>
<p>This is because <code>ElementRef</code> is a wrapper to the actual DOM element, and not the element itself.</p>
<h2 id="why-did-we-use-a-generic-parameter-elementref">Why did we use a generic parameter ElementRef?</h2>
<p>Notice also that we used generic parameter <code>&lt;ElementRef&gt;</code> on viewChild, to indicate the type of values emitted by the query signal.</p>
<p>If we haven't done so, the signal would be considered to emit values ot type<br>
<code>unknown</code>, which is <em>not</em> what we want.</p>
<p>And this is how you query native HTML elements using the <code>viewChild()</code> signal query, it's that simple!</p>
<h2 id="what-about-afterviewinit">What about AfterViewInit?</h2>
<p>Notice that we didn't have to use the typical <code>AfterViewInit</code> lifecycle hook like we used to do when using the @ViewChild decorator.</p>
<p>Instead, we just used a plain signal effect() to get notified when the title element is ready.</p>
<p>We could also have used computed() to derive values from the title signal.</p>
<p>The title signal is just a plain read-only signal, so it's very easy to work with and integrates seamlessly with the other signal-based constructs of the framework.</p>
<p>This means that in principle we shouldn't need AfterViewInit anymore when using query signals instead of their decorator equivalent.</p>
<h2 id="what-happens-if-the-value-of-a-template-variable-occurs-more-than-once">What happens if the value of a template variable occurs more than once?</h2>
<pre class="language-html" tabindex="0"><code class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>div</span><span class="token punctuation">&gt;</span></span>
  <span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>b</span> <span class="token attr-name">#title</span><span class="token punctuation">&gt;</span></span>First Title<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>b</span><span class="token punctuation">&gt;</span></span>
  <span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>b</span> <span class="token attr-name">#title</span><span class="token punctuation">&gt;</span></span>Second Title<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>b</span><span class="token punctuation">&gt;</span></span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>div</span><span class="token punctuation">&gt;</span></span>

<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>p</span> <span class="token attr-name">#title</span><span class="token punctuation">&gt;</span></span>Paragraph Title<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>b</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<p>In this case, <code>viewChild</code> will pick the first occurrence of the <code>title</code> variable, and no error will be thrown.</p>
<h2 id="viewchild-and-component-queries">viewChild() and Component Queries</h2>
<p>Besides plain HTML elements, we can also query <strong>component instances</strong> using the <code>viewChild</code> feature.</p>
<p>We can query components either by using template references like before, or by using the component class itself.</p>
<p>Let's start with querying components using template references:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div&gt;
      &lt;book #book&gt;&lt;/book&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>
  bookComponent <span class="token operator">=</span> 
  <span class="token generic-function"><span class="token function">viewChild</span><span class="token generic class-name"><span class="token operator">&lt;</span>BookComponent<span class="token operator">&gt;</span></span></span><span class="token punctuation">(</span><span class="token string">"book"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>As you can see, we are using here a <code>&lt;book/&gt;</code> component in our template, and it has a template reference variable, <code>book</code>.</p>
<p>If we pass this <code>book</code> reference to <code>viewChild</code>, the query signal will return the instance of the <code>BookComponent</code>, and <em>not</em> the corresponding HTML element.</p>
<p>This means that we can interact with the component instance directly, like so:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">bookComponent</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span>title<span class="token punctuation">;</span>
<span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">bookComponent</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">hello</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>Notice the use of the generic parameter <code>&lt;BookComponent&gt;</code>. This parameter is essential to tell viewChild what type of component is expected to match this query.</p>
<p>And this is how you use <code>viewChild</code> to directly query component instances, it's that simple!</p>
<h2 id="how-does-viewchild-work-if-the-template-changes">How does viewChild() work if the template changes?</h2>
<p>The <code>viewChild</code> signal query initially performs the query when the view is initialized.</p>
<p>If at any point the queried element is destroyed, re-rendered, or updated from the component tree, then the signal query will perform the query again to update itself to the current state of the element.</p>
<p>If the element is destroyed then the value of the signal query will be undefined.</p>
<p>But when created again, the signal query will get the element from the template view again.</p>
<p>So as you can see, the signal query refreshes itself at every change detection run.</p>
<h2 id="setting-read-on-viewchild">Setting "read" on viewChild()</h2>
<p>By default, the <code>viewChild()</code> query will emit as value:</p>
<ul>
<li>an <code>ElementRef</code> instance if the queried element is a plain HTML element</li>
<li>a component instance if the queried element is a component</li>
</ul>
<p>But this is just the default behavior, we can change it if necessary!</p>
<p>And there are valid cases when we would like to do so.</p>
<p>For example, even if the queried element is a component, we might still want to access its HTML element for some reason.</p>
<p>So here is how we would do it:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div&gt;
      &lt;book #book&gt;&lt;/book&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>
  bookComponent <span class="token operator">=</span> <span class="token function">viewChild</span><span class="token punctuation">(</span><span class="token string">"book"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
    read<span class="token operator">:</span> ElementRef
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>This "read" configuration tells <code>viewChild()</code> to emit as value the <code>ElementRef</code> of the queried element, and <em>not</em> the component that is linked to it.</p>
<p>Besides this, there are other user cases where we would want to use the "read" option.</p>
<p>For example, the queried element might have several directives applied to it, and we might want to query them separately.</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
    template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div&gt;
      &lt;book #book 
       matTooltip="I'm a tooltip!"&gt; 
      &lt;/book&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
    imports<span class="token operator">:</span> <span class="token punctuation">[</span>
        MatTooltip
    <span class="token punctuation">]</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>
    bookComponent <span class="token operator">=</span> <span class="token function">viewChild</span><span class="token punctuation">(</span><span class="token string">"book"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
        read<span class="token operator">:</span> MatTooltip
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
            <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Tooltip: "</span><span class="token punctuation">,</span> 
            <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">bookComponent</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token operator">?.</span>message<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p>In this case, the emitted value of the <code>viewChild()</code> query will be the <code>MatTooltip</code> directive instance, and <em>not</em> the <code>BookComponent</code> instance.</p>
<p>So if an element has several different directives applied to it, we can use the "read" option to query them separately one by one, if necessary.</p>
<h2 id="making-viewchild-to-be-required">Making viewChild() to be required</h2>
<p>By default, viewChild() will return undefined if the queried element is not found in the template view.</p>
<p>But we can make <code>viewChild()</code> make queries that should <em>always</em> match something in the template view.</p>
<p>If there is no match for the query, then an error will be thrown:</p>
<pre class="language-html" tabindex="0"><code class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>div</span><span class="token punctuation">&gt;</span></span>
  <span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>b</span> <span class="token attr-name">#title</span><span class="token punctuation">&gt;</span></span>Title<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>b</span><span class="token punctuation">&gt;</span></span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>div</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<pre class="language-ts" tabindex="0"><code class="language-ts">titleRef <span class="token operator">=</span> viewChild<span class="token punctuation">.</span><span class="token function">required</span><span class="token punctuation">(</span><span class="token string">"bold"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>As the above query has no match, the following error will be thrown:</p>
<blockquote>
<p>ERROR Error: NG0951: Child query result is required but no value is available.</p>
</blockquote>
<p>And with this, we have finished our coverage of the <code>viewChild()</code> signal query.</p>
<p>But notice that most of what we have learned here <strong>can also be applied to <em>all</em> other signal queries</strong>.</p>
<p>They all work in a very similar way.</p>
<p>Let's now move on to other types of queries.</p>
<h2 id="what-is-viewchildren">What is viewChildren()?</h2>
<p><code>viewChildren()</code> is a signal-based query used to retrieve multiple elements from the component's template, instead of just a single one like it's the case with<br>
<code>viewChild()</code>.</p>
<p>These elements can either be, like in the case of <code>viewChild</code>:</p>
<ul>
<li>ElementRef instances (plain HTML elements)</li>
<li>Angular component instances</li>
<li>directives linked to a component</li>
</ul>
<p>There are quite some neat use cases for <code>viewChildren()</code>, as we will see!</p>
<p>Let's start by learning the most common case, which involves querying a list of components from the template.</p>
<h2 id="query-components-with-viewchildren">Query components with <code>viewChildren()</code></h2>
<p>Here is a template with a list of <code>book</code> components:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
        &lt;div&gt;
            &lt;book/&gt;
            &lt;book/&gt;
            &lt;book/&gt;
            &lt;book/&gt;
        &lt;/div&gt;
    </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>

  bookComponents <span class="token operator">=</span>
          <span class="token function">viewChildren</span><span class="token punctuation">(</span>BookComponent<span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
      <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
          <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">bookComponents</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
      <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>The viewChildren query will find all matching <code>&lt;book /&gt;</code> components in the template.</p>
<p>This code will print out to the console an array of 4 <code>BookComponent</code> instances, in the order that they are found in the template.</p>
<p>But what about querying based on template references, how does that work?</p>
<h2 id="using-viewchildren-to-find-multiple-matches-of-the-same-template-reference">Using viewChildren() to find multiple matches of the same template reference</h2>
<p>A little-known property of <code>viewChildren()</code> is that we can apply the <em>same template reference</em> in multiple elements, and <code>viewChildren()</code> will still work as expected.</p>
<p>For example:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
    template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
        &lt;div&gt;
            &lt;book #book&gt;First Book&lt;/book&gt;
            &lt;book #book&gt;Second Book&lt;/book&gt;
            &lt;book #book&gt;Third Book&lt;/book&gt;
        &lt;/div&gt;
    </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>

    books <span class="token operator">=</span> <span class="token generic-function"><span class="token function">viewChildren</span><span class="token generic class-name"><span class="token operator">&lt;</span>BookComponent<span class="token operator">&gt;</span></span></span><span class="token punctuation">(</span><span class="token string">"book"</span><span class="token punctuation">)</span><span class="token punctuation">;</span> 

<span class="token punctuation">}</span> 
</code></pre>
<p>In this case, <code>viewChildren()</code> will return an array of 3 <code>&lt;book /&gt;</code> instances!</p>
<p>Notice that just because we are querying based on a template reference, we will still get back components, and <em>not</em> just plain HTML elements.</p>
<p><code>viewChildren()</code> will notice that the query based on a template reference matches components, so it will return components automatically instead of plain HTML elements.</p>
<p>So in that sense, this default behavior is slightly different than the default behavior of <code>viewChild()</code>.</p>
<h2 id="querying-plain-html-elements-with-viewchildren">Querying plain HTML elements with <code>viewChildren()</code></h2>
<p>Let's now see what happens if we apply instead the same template reference to several plain HTML elements, instead of components:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
    template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
        &lt;div&gt;
            &lt;div #book&gt;First Book&lt;/div&gt;
            &lt;div #book&gt;Second Book&lt;/div&gt;
            &lt;div #book&gt;Third Book&lt;/div&gt;
        &lt;/div&gt;
    </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>

    books <span class="token operator">=</span> <span class="token function">viewChildren</span><span class="token punctuation">(</span><span class="token string">"book"</span><span class="token punctuation">)</span><span class="token punctuation">;</span> 

<span class="token punctuation">}</span> 
</code></pre>
<p>In this case, <code>viewChildren()</code> will return a signal that emits an array of <code>ElementRef</code> instances, matching the plain HTML elements.</p>
<p>So this all works exactly as expected.</p>
<p>But what if we want to query the HTML elements of a list of components, instead of the components themselves?</p>
<p>We can still do so in the following way:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
    template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
        &lt;div&gt;
            &lt;book #book&gt;First Book&lt;/book&gt;
            &lt;div #book&gt;Second Book&lt;/book&gt;
            &lt;div #book&gt;Third Book&lt;/book&gt;
        &lt;/div&gt;
    </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookListComponent</span> <span class="token punctuation">{</span>

    books <span class="token operator">=</span> <span class="token generic-function"><span class="token function">viewChildren</span><span class="token generic class-name"><span class="token operator">&lt;</span>BookComponent<span class="token operator">&gt;</span></span></span><span class="token punctuation">(</span>
    <span class="token string">"book"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
        read<span class="token operator">:</span> ElementRef
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span> 

<span class="token punctuation">}</span> 
</code></pre>
<p>By using the "read" parameter, we can specify what we want to query in the matching elements, instead of relying on defaults.</p>
<p>We can query by ElementRef, component, or any directive applied to the matching elements.</p>
<p>And with this, we have completed our coverage of regular template queries via <code>viewChild()</code> and  <code>viewChildren()</code>.</p>
<p>Let's now move on to template queries related to content projection:<br>
<code>contentChild()</code> and <code>contentChildren()</code>.</p>
<h2 id="what-is-contentchild">What is contentChild()?</h2>
<p>Most of the template queries that you need to do will use <code>viewChild()</code> or<br>
<code>viewChildren()</code>.</p>
<p>But there are cases related to content projection that require something else.</p>
<p>If you are not familiar yet with content projection, you can read about it in detail in this guide: <a href="https://blog.angular-university.io/angular-ng-content/">Angular Content Projection: Complete Guide</a>.</p>
<p>But in case you are not familiar with it, let me give you a quick summary here.</p>
<p>Content projection is a powerful feature of the Angular framework that enables building highly configurable and reusable components.</p>
<p>Imagine that we would like to customize the <code>BookComponent</code> component by passing it a feature to be displayed in a book page, like so:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"app-root"</span><span class="token punctuation">,</span>
  imports<span class="token operator">:</span> <span class="token punctuation">[</span>BookComponent<span class="token punctuation">]</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;book&gt;
      &lt;div #feature&gt;
      In depth guide to Angular
      &lt;/div&gt;
    &lt;/book&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">AppComponent</span> <span class="token punctuation">{</span>

<span class="token punctuation">}</span>
</code></pre>
<p>Notice that we could potentially pass <em>any</em> HTML for the title, with icons, links, etc., and that would still work.</p>
<p>We can pass any HTML that we want and that will be used for the title.</p>
<p>And here is what the book component would look like:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"book"</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div class="book"&gt;
      &lt;div class="features-container"&gt;
        &lt;ng-content&gt;&lt;/ng-content&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookComponent</span> <span class="token punctuation">{</span>

  feature <span class="token operator">=</span> <span class="token function">viewChild</span><span class="token punctuation">(</span><span class="token string">"feature"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Feature: "</span><span class="token punctuation">,</span> 
      <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">feature</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>The book component is simply taking <em>all</em> the content passed to it and projecting it into the <code>ng-content</code> tag.</p>
<p>Again, for more details on how this works, have a look at this <a href="https://blog.angular-university.io/angular-ng-content/">guide</a>.</p>
<p>Now imagine that for some reason, the <code>&lt;book/&gt;</code> component needs to be able to query the content projected into it.</p>
<p>It's actually already trying to do so using the <code>viewChild()</code> signal query to access the feature element passed to it.</p>
<p>Will this work?...</p>
<p>You guessed it, it won't!</p>
<p>This is because the <code>viewChild()</code> signal query only works for elements that are <em>direct children</em> of the <book> componen, meaning elements of it's own template.</book></p>
<p><code>viewChild()</code> will simply <em>not</em> work for elements that are projected into the component via <code>ng-content</code>.</p>
<p>But that is exactly where <code>contentChild()</code> comes in!</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"book"</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div class="book"&gt;
      &lt;div class="features-container"&gt;
        &lt;ng-content&gt;&lt;/ng-content&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookComponent</span> <span class="token punctuation">{</span>

  feature <span class="token operator">=</span> <span class="token function">contentChild</span><span class="token punctuation">(</span><span class="token string">"feature"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Feature: "</span><span class="token punctuation">,</span> 
      <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">feature</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>This will now work as intended!</p>
<p>Also notice that to access the project elements, we didn't have to use the<br>
<code>AfterContentInit</code> lifecycle hook, like we used to do with the <code>@ContentChild</code> decorator.</p>
<p>Instead, a plain signal effect() was enough to get notified when the projected element was ready.</p>
<h2 id="what-is-the-difference-between-viewchild-and-contentchild">What is the difference between viewChild and contentChild?</h2>
<p>And so now we understand the difference between <code>viewChild()</code> and<br>
<code>contentChild()</code>:</p>
<ul>
<li><code>viewChild()</code> is used to query elements that are <em>direct children</em> of the component, and exist on the component's own private template</li>
<li><code>contentChild()</code> is used to query elements that are <em>projected into</em> the component via <code>ng-content</code>. Those project elements exist outside the template of the component using contentChild, in their parent component's templates.</li>
</ul>
<p>Other than that, they work exactly in the same way.</p>
<p>You can use <code>contentChild()</code> to query components, plain HTML elements, or directives in all the content projected via <code>ng-content</code>.</p>
<p>But just to drive this point home, here are a few more examples of how to use <code>contentChild()</code>.</p>
<h2 id="contentchild-and-component-queries">contentChild() and Component Queries</h2>
<p>Imagine that the parent component is trying to project a <code>&lt;feature /&gt;</code> component into the <code>BookComponent</code>:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"app-root"</span><span class="token punctuation">,</span>
  imports<span class="token operator">:</span> <span class="token punctuation">[</span>BookComponent<span class="token punctuation">,</span> FeatureComponent<span class="token punctuation">]</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;book&gt;
      &lt;feature&gt;
      In depth guide to Angular
      &lt;/feature&gt;
    &lt;/book&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">AppComponent</span> <span class="token punctuation">{</span>

<span class="token punctuation">}</span>
</code></pre>
<p>You can also query components in the projected content like so:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"book"</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div class="book"&gt;
      &lt;div class="features-container"&gt;
        &lt;ng-content&gt;&lt;/ng-content&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookComponent</span> <span class="token punctuation">{</span>

  feature <span class="token operator">=</span> <span class="token function">contentChild</span><span class="token punctuation">(</span>FeatureComponent<span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Feature: "</span><span class="token punctuation">,</span> 
      <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">feature</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>As you can see, this works exactly in the same way as <code>viewChild()</code>, all the same rules, features, and defaults apply.</p>
<h2 id="using-read-on-contentchild">Using "read" on contentChild()</h2>
<p>We have even a "read" option for <code>contentChild()</code>, just like we had for <code>viewChild()</code>, that works in the exact same way:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"book"</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;div class="book"&gt;
      &lt;div class="features-container"&gt;
        &lt;ng-content&gt;&lt;/ng-content&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">BookComponent</span> <span class="token punctuation">{</span>

  feature <span class="token operator">=</span> <span class="token function">contentChild</span><span class="token punctuation">(</span><span class="token string">"feature"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
    read<span class="token operator">:</span> ElementRef
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token function">constructor</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">effect</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token builtin">console</span><span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Feature: "</span><span class="token punctuation">,</span> 
      <span class="token keyword">this</span><span class="token punctuation">.</span><span class="token function">feature</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>

<span class="token punctuation">}</span>
</code></pre>
<p>This will return as the ElementRef of the queried element, instead of the component instance, in case that the matching element is a component.</p>
<h2 id="making-contentchild-to-be-required">Making contentChild() to be required</h2>
<p>And finally, we can also make <code>contentChild()</code> to be required, just like we did with <code>viewChild()</code>:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts">  feature <span class="token operator">=</span> contentChild<span class="token punctuation">.</span><span class="token function">required</span><span class="token punctuation">(</span><span class="token string">"feature"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>As you can see, the API and the way of using <code>contentChild()</code> is 100% identical and consistent with <code>viewChild()</code>.</p>
<p>If you know one, you know the other.</p>
<h2 id="what-is-contentchildren">What is contentChildren()?</h2>
<p><code>contentChildren()</code> is the content projection equivalent of <code>viewChildren()</code>.</p>
<p>It allows us to query multiple elements projected into the component via<br>
<code>ng-content</code>, instead of just one like it's the case of <code>viewChildren()</code>.</p>
<p>As an example, let's consider this parent component, projecting multiple elements into the <code>BookComponent</code>:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"app-root"</span><span class="token punctuation">,</span>
  imports<span class="token operator">:</span> <span class="token punctuation">[</span>BookComponent<span class="token punctuation">]</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;book&gt;
      &lt;div #title&gt;Title 1&lt;/div&gt;
      &lt;div #title&gt;Title 2&lt;/div&gt;
      &lt;div #title&gt;Title 3&lt;/div&gt;
    &lt;/book&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">AppComponent</span> <span class="token punctuation">{</span>

<span class="token punctuation">}</span>
</code></pre>
<p>As we can see, we are projecting plain HTML title elements into the<br>
<code>BookComponent</code> via <code>ng-content</code>.</p>
<p>We can query these elements  from inside <code>BookComponent</code> using<br>
<code>contentChildren()</code> like so:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts">bookTitles <span class="token operator">=</span> <span class="token function">contentChildren</span><span class="token punctuation">(</span><span class="token string">"title"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>This will return a signal which emits as values a list of ElementRef instances of the queried elements.</p>
<p>But what if we were projecting components instead of plain HTML elements?</p>
<p>Here is an example:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts"><span class="token decorator"><span class="token at operator">@</span><span class="token function">Component</span></span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  selector<span class="token operator">:</span> <span class="token string">"app-root"</span><span class="token punctuation">,</span>
  imports<span class="token operator">:</span> <span class="token punctuation">[</span>BookComponent<span class="token punctuation">,</span> TitleComponent<span class="token punctuation">]</span><span class="token punctuation">,</span>
  template<span class="token operator">:</span> <span class="token template-string"><span class="token template-punctuation string">`</span><span class="token string">
    &lt;book&gt;
      &lt;title&gt;Title 1&lt;/title&gt;
      &lt;title&gt;Title 2&lt;/title&gt;
      &lt;title&gt;Title 3&lt;/title&gt;
    &lt;/book&gt;
  </span><span class="token template-punctuation string">`</span></span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token keyword">class</span> <span class="token class-name">AppComponent</span> <span class="token punctuation">{</span>

<span class="token punctuation">}</span>
</code></pre>
<p>To retrieve the project <code>&lt;title /&gt;</code> components, we would do:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts">bookTitles <span class="token operator">=</span> <span class="token function">contentChildren</span><span class="token punctuation">(</span>TitleComponent<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>And of course, we could also query for directives applied to those elements by using the "read" option.</p>
<p>Here is how we would query for the ElementRef of the projected <code>&lt;title /&gt;</code> components:</p>
<pre class="language-ts" tabindex="0"><code class="language-ts">bookTitles <span class="token operator">=</span> <span class="token function">contentChildren</span><span class="token punctuation">(</span><span class="token string">"title"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
  read<span class="token operator">:</span> ElementRef
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>This would work as usual with any other directive applied to the projected elements.</p>
<p>And with this, we have completed our full coverage of the signal queries available to us in Angular.</p>
<p>Let's then quickly summarize everything that we have learned, and wrap things up.</p>
<h2 id="summary">Summary</h2>
<p>In this extensive guide, we explored in depth <em>all</em> the signal queries available to us: <code>viewChild()</code>, <code>viewChildren()</code>, <code>contentChild()</code> and <code>contentChildren()</code>.</p>
<p>We saw the advantages that they bring us over their decorator-based counterparts:</p>
<ul>
<li>easier to understand and use</li>
<li>easy to integrate with other signals</li>
<li>usually don't require the need for lifecycle hooks</li>
</ul>
<p>These queries are a major step forward for the framework, and together with the rest of the signal-based APIs, they make Angular a breeze to work with.</p>
<p>The default behavior and configuration options of these queries is perfectly consistent, so if you know viewChild / viewChildren, you will automatically know contentChild / contentChildren.</p>
<p>And if you aren't familiar yet with the other <code>input()</code>, <code>output()</code>, and <code>model()</code> signal-based APIs, I would recommend you to check them out as well:</p>
<p><a href="https://blog.angular-university.io/angular-signal-components/">Angular Signal Components: input, output, model (Complete Guide)</a></p>
<p>Go ahead and try the new signal-based component authoring APIs out in your applications, and let me know in the comments below any questions you might have.</p>
<p>I would be happy to help!</p>

                </div>
            </section>