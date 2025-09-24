https://blog.angular-university.io/angular-ng-content/
<section class="post-full-content">
                <div class="post-content">
                    <p>One of the Angular features that help us the most in building reusable components is Content Projection and <code>ng-content</code>.</p>
<p>In this post, we are going to learn how to use this feature to design components that have a very simple but still powerful API - the post is as much about <strong>component design</strong> as it's about content projection!</p>
<p>In order to learn content projection, let's use it build a small component (a <strong>Font Awesome Input Box</strong>). We are going to see how content projection works, when to use it and why, and how it can improve a lot the design of some of our components.</p>
<p>The final component that we are about to build is available <a href="https://github.com/angular-university/au-input?ref=blog.angular-university.io">here</a> in the Angular Package Format.</p>
<h3 id="table-of-contents">Table Of Contents</h3>
<p>In this post we will cover the following topics:</p>
<ul>
<li>What Problem is Content Projection Trying to Solve?</li>
<li>An example of a component that would benefit from content projection</li>
<li>Component Design Problem 1 - Supporting all the HTML Properties of an HTML Input</li>
<li>Component Design Problem 2 - Integration with Angular Forms</li>
<li>Component Design Problem 3 - Capturing plain browser events of elements inside a template</li>
<li>Component Design Problem 4 - Custom third party input properties</li>
<li>The Key Problem With The Initial Design</li>
<li>Designing the Same Component Using Content Projection</li>
<li>How To apply styles to elements projected via <code>ng-content</code></li>
<li>Interacting with Projected Content (inside <code>ng-content</code>)</li>
<li>Multi-Slot Content Projection</li>
<li>Conclusions</li>
</ul>
<p>Notice that the @ContentChild and @ContentChildren decorators now have newer signal-based alternatives: the <code>contentChild()</code> and <code>contentChildren()</code> view queries. You can read all about it here:</p>
<p><a href="https://blog.angular-university.io/angular-viewchild-contentchild/">Angular Signal Queries: viewChild, contentChild, viewChildren, contentChildren (Complete Guide)</a></p>
<h3 id="what-problem-is-content-projection-trying-to-solve">What Problem is Content Projection Trying to Solve?</h3>
<p>Let's start at the beginning: in order to understand content projection, we need to first understand what set of problems is the feature trying to solve.</p>
<p>This is the best way to make sure that we will not misuse the feature as well! So let's implement a small component without using content projection, and see what problems we run into.</p>
<h3 id="what-we-are-about-to-build">What We Are About To Build</h3>
<p>Our Font Awesome Input Box component is designed to look and feel just like a plain HTML Input, except that it has a small Icon inside the text box.</p>
<p>The icon can be any of the icons available in the <a href="http://fontawesome.io/?ref=blog.angular-university.io">Font Awesome</a> open source version, let's have a look at the component!</p>
<h4 id="encapsulating-a-common-html-pattern">Encapsulating a common HTML Pattern</h4>
<p>Adding an icon inside an input box is a very common HTML pattern that makes the input much easier to identify by the user. For example, have a look at the following text boxes:</p>
<p><img src="https://raw.githubusercontent.com/angular-university/au-input/master/images/icons.png" alt="au-input examples" loading="lazy"></p>
<p>Notice that with the presence of both the icon and the text placeholder, we hardly need to have also the field label to the left, which is especially useful on mobile.</p>
<h4 id="how-does-this-component-work">How Does This Component Work?</h4>
<p>As we know, normal HTML inputs cannot display an image. But this component does look like a native input, as it also has a blue focus border and supports Tab/ Shift-Tab.</p>
<p>So how does this work? The component is internally implemented using this very common HTML pattern:</p>
<ul>
<li>Inside the component, there is a plain HTML input and a icon, wrapped in a DIV</li>
<li>we have hidden the borders of the plain HTML input, and we have added some similar looking borders to the wrapping DIV</li>
<li>we have then detected the <code>focus</code> and <code>blur</code> events in the input field, and we have used those events to add and remove a focus border to the wrapping DIV</li>
</ul>
<p>So as you can see, we still had to use a couple of tricks to make this component look and behave as a plain HTML input!</p>
<h4 id="design-goals">Design Goals</h4>
<p>Let's take this very common HTML pattern and make it available as an Angular component. We would like the component to be:</p>
<ul>
<li>easily combinable with other Angular components and directives</li>
<li>have good integration with Angular Forms</li>
</ul>
<p>With this in mind, let's have a look at an initial attempt of implementing this design <em>without content projection</em>, and see what problems we run into.</p>
<p>Let's first see how the component would be used:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=01.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-01-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="01.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="01.ts">
        <tbody><tr>
          <td id="file-01-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-01-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-01-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-01-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-01-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'app-root'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-01-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-01-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-01-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;h1&gt;FA Input&lt;/h1&gt;</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-01-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-01-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;fa-input icon="envelope" (value)="onNewValue($event)"&gt;&lt;/fa-input&gt;</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-01-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    </span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-01-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;fa-input icon="lock" (value)="onNewValue($event)"&gt;&lt;/fa-input&gt;</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-01-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-01-ts-LC12" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-01-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">AppComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-01-ts-LC14" class="blob-code blob-code-inner js-file-line">  <span class="pl-en">onNewValue</span><span class="pl-kos">(</span><span class="pl-s1">val</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-01-ts-LC15" class="blob-code blob-code-inner js-file-line">    <span class="pl-smi">console</span><span class="pl-kos">.</span><span class="pl-en">log</span><span class="pl-kos">(</span><span class="pl-s1">val</span><span class="pl-kos">)</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-01-ts-LC16" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-01-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-01-ts-LC17" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/01.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-01-ts" class="Link--inTextBlock">
          01.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>So as we can see, the component is a custom HTML element named <code>fa-input</code>, that takes as input an icon name, and outputs the values of the text box.</p>
<p>This is a pretty natural choice for implementing this component, and it's likely the design we could come up on a first attempt.</p>
<p>But there are several major problems with this design, let's have a look at how the component was implemented to understand why, and then see how Content Projection will provide a clean solution for those issues.</p>
<h3 id="component-api-designan-initial-attempt">Component API Design - An Initial Attempt</h3>
<p>This is the initial implementation of our component:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=02.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-02-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="02.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="02.ts">
        <tbody><tr>
          <td id="file-02-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-02-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-02-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-02-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-02-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-02-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-02-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;i class="fa" [ngClass]="classes"&gt;&lt;/i&gt;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-02-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;input (focus)="inputFocus = true" (blur)="inputFocus = false"</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-02-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s">           (keyup)="value.emit(input.value)" #input&gt;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-02-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-02-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-c1">styleUrls</span>: <span class="pl-kos">[</span><span class="pl-s">'./fa-input.component.css'</span><span class="pl-kos">]</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-02-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-02-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-02-ts-LC12" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">icon</span>: <span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-02-ts-LC13" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">Output</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">value</span> <span class="pl-c1">=</span> <span class="pl-k">new</span> <span class="pl-v">EventEmitter</span><span class="pl-c1">&lt;</span><span class="pl-smi">string</span><span class="pl-c1">&gt;</span><span class="pl-kos">(</span><span class="pl-kos">)</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-02-ts-LC14" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">inputFocus</span> <span class="pl-c1">=</span> <span class="pl-c1">false</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-02-ts-LC15" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-02-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-02-ts-LC16" class="blob-code blob-code-inner js-file-line">  <span class="pl-k">get</span> <span class="pl-en">classes</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-02-ts-LC17" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">const</span> <span class="pl-s1">cssClasses</span> <span class="pl-c1">=</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L18" class="blob-num js-line-number js-blob-rnum" data-line-number="18"></td>
          <td id="file-02-ts-LC18" class="blob-code blob-code-inner js-file-line">      <span class="pl-c1">fa</span>: <span class="pl-c1">true</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L19" class="blob-num js-line-number js-blob-rnum" data-line-number="19"></td>
          <td id="file-02-ts-LC19" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">}</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L20" class="blob-num js-line-number js-blob-rnum" data-line-number="20"></td>
          <td id="file-02-ts-LC20" class="blob-code blob-code-inner js-file-line">    <span class="pl-s1">cssClasses</span><span class="pl-kos">[</span><span class="pl-s">'fa-'</span> <span class="pl-c1">+</span> <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">icon</span><span class="pl-kos">]</span> <span class="pl-c1">=</span> <span class="pl-c1">true</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L21" class="blob-num js-line-number js-blob-rnum" data-line-number="21"></td>
          <td id="file-02-ts-LC21" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">return</span> <span class="pl-s1">cssClasses</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L22" class="blob-num js-line-number js-blob-rnum" data-line-number="22"></td>
          <td id="file-02-ts-LC22" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L23" class="blob-num js-line-number js-blob-rnum" data-line-number="23"></td>
          <td id="file-02-ts-LC23" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-02-ts-L24" class="blob-num js-line-number js-blob-rnum" data-line-number="24"></td>
          <td id="file-02-ts-LC24" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">HostBinding</span><span class="pl-kos">(</span><span class="pl-s">'class.focus'</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L25" class="blob-num js-line-number js-blob-rnum" data-line-number="25"></td>
          <td id="file-02-ts-LC25" class="blob-code blob-code-inner js-file-line">  <span class="pl-k">get</span> <span class="pl-en">focus</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L26" class="blob-num js-line-number js-blob-rnum" data-line-number="26"></td>
          <td id="file-02-ts-LC26" class="blob-code blob-code-inner js-file-line">    <span class="pl-smi">console</span><span class="pl-kos">.</span><span class="pl-en">log</span><span class="pl-kos">(</span><span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">inputFocus</span><span class="pl-kos">)</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L27" class="blob-num js-line-number js-blob-rnum" data-line-number="27"></td>
          <td id="file-02-ts-LC27" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">return</span> <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">inputFocus</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L28" class="blob-num js-line-number js-blob-rnum" data-line-number="28"></td>
          <td id="file-02-ts-LC28" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L29" class="blob-num js-line-number js-blob-rnum" data-line-number="29"></td>
          <td id="file-02-ts-LC29" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-02-ts-L30" class="blob-num js-line-number js-blob-rnum" data-line-number="30"></td>
          <td id="file-02-ts-LC30" class="blob-code blob-code-inner js-file-line">      </td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/02.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-02-ts" class="Link--inTextBlock">
          02.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<blockquote>
<p>Try to guess what is the biggest problem of this design, while we break down this implementation step-by-step.</p>
</blockquote>
<p>As we can see on the template, the main idea is that the component is made of an icon and a plain HTML input.</p>
<p>Before going over the component class implementation, let's have a look at its styling:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=03.css"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-03-css" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-css  " style="overflow: auto" tabindex="0" role="region" aria-label="03.css content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="03.css">
        <tbody><tr>
          <td id="file-03-css-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-03-css-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-03-css-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-03-css-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">:</span><span class="pl-c1">host</span> {</td>
        </tr>
        <tr>
          <td id="file-03-css-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-03-css-LC3" class="blob-code blob-code-inner js-file-line">  b<span class="pl-c1">or</span>der<span class="pl-kos">:</span> 1px solid grey;</td>
        </tr>
        <tr>
          <td id="file-03-css-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-03-css-LC4" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
        <tr>
          <td id="file-03-css-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-03-css-LC5" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-03-css-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-03-css-LC6" class="blob-code blob-code-inner js-file-line">input {</td>
        </tr>
        <tr>
          <td id="file-03-css-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-03-css-LC7" class="blob-code blob-code-inner js-file-line">  b<span class="pl-c1">or</span>der<span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-03-css-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-03-css-LC8" class="blob-code blob-code-inner js-file-line">  outline<span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-03-css-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-03-css-LC9" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
        <tr>
          <td id="file-03-css-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-03-css-LC10" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-03-css-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-03-css-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">:</span><span class="pl-c1">host</span>(.<span class="pl-c1">focus</span>) {</td>
        </tr>
        <tr>
          <td id="file-03-css-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-03-css-LC12" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">border</span><span class="pl-kos">:</span> <span class="pl-c1">1<span class="pl-smi">px</span></span> solid blue;</td>
        </tr>
        <tr>
          <td id="file-03-css-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-03-css-LC13" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/03.css" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-03-css" class="Link--inTextBlock">
          03.css
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>Based on these styles, we can see that:</p>
<ul>
<li>the HTML input inside the component had its borders and outline removed</li>
<li>but we added a similar border to the host element, creating the illusion that the component is a plain HTML input</li>
<li>the focus of the input is simulated by adding a <code>focus</code> css class to the host element itself</li>
</ul>
<p>Let's go back to the component class and see how all the pieces of the puzzle are glued together:</p>
<ul>
<li>as part of the public API of the component we have a <code>icon</code> string property that defines which icon should be shown (an envelope, a lock, etc.)</li>
<li>the component has a custom output event named <code>value</code>, that emits new values whenever the value of the text input changes</li>
<li>to implement the focus functionality, we are detecting the focus and blur events on the native html input, and based on that we add or remove the <code>focus</code> CSS class on the host element via <code>@HostBinding</code></li>
</ul>
<p>And this implementation does work! But if we start using this component in our application, we will quickly run into a series of problems. We are going to list here 4 of them, starting with:</p>
<h3 id="component-design-problem-1supporting-all-the-html-properties-of-an-html-input">Component Design Problem 1 - Supporting all the HTML Properties of an HTML Input</h3>
<p>Our component is meant to be used in place of a plain HTML input, but it does not support any of its standard properties. For example, this is a plain input of type email with autocompletion turned off and a placeholder:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=04.html"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-04-html" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-html  " style="overflow: auto" tabindex="0" role="region" aria-label="04.html content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="04.html">
        <tbody><tr>
          <td id="file-04-html-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-04-html-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-04-html-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-04-html-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;</span><span class="pl-ent">input</span> <span class="pl-c1">type</span>="<span class="pl-s">email</span>"  <span class="pl-c1">autocomplete</span>="<span class="pl-s">off</span>" <span class="pl-c1">placeholder</span>='<span class="pl-s">Email</span>'<span class="pl-kos">&gt;</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/04.html" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-04-html" class="Link--inTextBlock">
          04.html
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>All these standard browser properties are not supported by our component, and these are only a few of the properties that have this problem.</p>
<p>There are currently 31 HTML properties  <a href="https://www.w3schools.com/tags/tag_input.asp?ref=blog.angular-university.io">listed at W3schools</a> for inputs and this does not include all the HTML ARIA <a href="https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA?ref=blog.angular-university.io">Accessibility attributes</a>.</p>
<p>To support all these attributes we would have to do something like this:</p>
 <script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=05.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-05-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="05.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="05.ts">
        <tbody><tr>
          <td id="file-05-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-05-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-05-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-05-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-05-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-05-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-05-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;i class="fa" [ngClass]="classes"&gt;&lt;/i&gt;</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-05-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;input (focus)="inputFocus = true" (blur)="inputFocus = false"</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-05-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s">           (keyup)="value.emit(input.value)" #input </span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-05-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">           [placeholder]="placeholder"</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-05-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s">           [type]="type",</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-05-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s">           [autocomplete]="autocomplete"&gt;</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-05-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-05-ts-LC12" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-05-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-05-ts-LC14" class="blob-code blob-code-inner js-file-line">...</td>
        </tr>
        <tr>
          <td id="file-05-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-05-ts-LC15" class="blob-code blob-code-inner js-file-line">    @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">placeholder</span>:<span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-05-ts-LC16" class="blob-code blob-code-inner js-file-line">    @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">type</span>:<span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-05-ts-LC17" class="blob-code blob-code-inner js-file-line">    @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">autocomplete</span>:<span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-05-ts-L18" class="blob-num js-line-number js-blob-rnum" data-line-number="18"></td>
          <td id="file-05-ts-LC18" class="blob-code blob-code-inner js-file-line">...</td>
        </tr>
        <tr>
          <td id="file-05-ts-L19" class="blob-num js-line-number js-blob-rnum" data-line-number="19"></td>
          <td id="file-05-ts-LC19" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/05.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-05-ts" class="Link--inTextBlock">
          05.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>So, in summary, we would have to forward all these component input properties to the internal HTML text box used inside the template.</p>
<p>This would be quite cumbersome but still doable. The issue is that there are other related problems with the current design of this component.</p>
<h3 id="component-design-problem-2integration-with-angular-forms">Component Design Problem 2 - Integration with Angular Forms</h3>
<p>Another problem is, what if we would like this input to be part of an Angular Form?<br>
In that case, we would have to also forward all the form properties such as for example <code>formControlName</code> to the plain input as well.</p>
<h3 id="component-design-problem-3detection-of-plain-browser-events">Component Design Problem 3 - Detection of plain browser events</h3>
<p>What if we would like to detect a standard browser DOM event on that input? Such as for example the <code>keydown</code> event?</p>
<p>This could still be solved by bubbling all the events that don't bubble by default from the input up the component tree, and provide a similarly named event at the level of the component.</p>
<p>This would be quite cumbersome but still doable. But now, we get into a situation for which we don't have a good workaround for.</p>
<h3 id="component-design-problem-4custom-third-party-properties">Component Design Problem 4 - Custom third party properties</h3>
<p>While building forms, third party systems might expect certain HTML custom <code>data-</code> properties to be filled in, for scenarios where a full page submission occurs (instead of sending an Ajax request).</p>
<p>This would prove even more troublesome to solve than the situations before, because we don't know upfront the name of those properties.</p>
<p>At this point, we can see that there is a large variety of very common use cases that are not well supported by this design.</p>
<p>So what is the major problem with this component design?</p>
<h3 id="the-key-problem-with-this-design">The Key Problem With This Design</h3>
<p>The key issue is that we are hiding the HTML input inside the component template.</p>
<p>Due to that, we are creating a barrier between the external template that knows the custom properties that need to be applied to the input and the plain HTML input itself.</p>
<blockquote>
<p>and that is the root cause of all the design problems listed above!</p>
</blockquote>
<p>Hiding the input inside the component template causes a whole set of issues, because we need to forward properties and events in and out of the template to support many use cases.</p>
<p>The good news is that using content projection we will be able to <strong>support all these use cases</strong>, and much more.</p>
<h3 id="designing-the-same-component-using-content-projection">Designing the Same Component Using Content Projection</h3>
<p>Let's now redesign the API of this component. Instead of hiding the input element inside the component, let's provide it as a <em>content element</em> of the component itself:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=06.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-06-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="06.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="06.ts">
        <tbody><tr>
          <td id="file-06-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-06-ts-LC1" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-06-ts-LC2" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'app-root'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-06-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-06-ts-LC4" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-06-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;h1&gt;FA Input&lt;/h1&gt;</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-06-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-06-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;fa-input icon="envelope"&gt;   </span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-06-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-06-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s">      &lt;input type="email" placeholder="Email"&gt;</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-06-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-06-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;/fa-input&gt;  </span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-06-ts-LC12" class="blob-code blob-code-inner js-file-line"><span class="pl-s">`</span><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-06-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">AppComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-06-ts-LC14" class="blob-code blob-code-inner js-file-line">  </td>
        </tr>
        <tr>
          <td id="file-06-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-06-ts-LC15" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-06-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-06-ts-LC16" class="blob-code blob-code-inner js-file-line">      </td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/06.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-06-ts" class="Link--inTextBlock">
          06.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>Notice that we did not provide the form text field as a component input property.  Instead, we have added it in the <code>content</code> part of the <code>fa-input</code> custom HTML tag.</p>
<p>This type of API is actually very common in several standard HTML elements, such as for example select boxes or lists:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=07.html"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-07-html" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-html  " style="overflow: auto" tabindex="0" role="region" aria-label="07.html content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="07.html">
        <tbody><tr>
          <td id="file-07-html-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-07-html-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-07-html-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-07-html-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;</span><span class="pl-ent">select</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-07-html-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">option</span> <span class="pl-c1">value</span>="<span class="pl-s">volvo</span>"<span class="pl-kos">&gt;</span>Volvo<span class="pl-kos">&lt;/</span><span class="pl-ent">option</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-07-html-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">option</span> <span class="pl-c1">value</span>="<span class="pl-s">saab</span>"<span class="pl-kos">&gt;</span>Saab<span class="pl-kos">&lt;/</span><span class="pl-ent">option</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-07-html-LC5" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">option</span> <span class="pl-c1">value</span>="<span class="pl-s">mercedes</span>"<span class="pl-kos">&gt;</span>Mercedes<span class="pl-kos">&lt;/</span><span class="pl-ent">option</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-07-html-LC6" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">option</span> <span class="pl-c1">value</span>="<span class="pl-s">audi</span>"<span class="pl-kos">&gt;</span>Audi<span class="pl-kos">&lt;/</span><span class="pl-ent">option</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-07-html-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;/</span><span class="pl-ent">select</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-07-html-LC8" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-07-html-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-07-html-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;</span><span class="pl-ent">ul</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-07-html-LC10" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span>Coffee<span class="pl-kos">&lt;/</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-07-html-LC11" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span>Tea<span class="pl-kos">&lt;/</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-07-html-LC12" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span>Milk<span class="pl-kos">&lt;/</span><span class="pl-ent">li</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-07-html-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-07-html-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;/</span><span class="pl-ent">ul</span><span class="pl-kos">&gt;</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/07.html" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-07-html" class="Link--inTextBlock">
          07.html
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>Angular Core does allow us to do something similar in our components!</p>
<p>We can actually query anything in the content part of the component HTML tag and use it in the internal template as a configuration API, using the <code>@ContentChild</code> and <code>@ContentChildren</code> decorators.</p>
<p>But we can do more than that, we can also if necessary take anything that is inside the content section, and use it <em>directly</em> inside the component.</p>
<p>This means that we can take the HTML input that is inside the <code>fa-input</code> content part, and use it directly inside the Font Awesome template, by projecting it using the <code>ng-content</code> Angular Core Directive:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=08.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-08-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="08.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="08.ts">
        <tbody><tr>
          <td id="file-08-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-08-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-08-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-08-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-08-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-08-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-08-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-08-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;i class="fa" [ngClass]="classes"&gt;&lt;/i&gt;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-08-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-08-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-08-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-08-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-08-ts-LC11" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">styleUrls</span>: <span class="pl-kos">[</span><span class="pl-s">'./fa-input.component.css'</span><span class="pl-kos">]</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-08-ts-LC12" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-08-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-08-ts-LC14" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-08-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-08-ts-LC15" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">icon</span>: <span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-08-ts-LC16" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-08-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-08-ts-LC17" class="blob-code blob-code-inner js-file-line">  <span class="pl-k">get</span> <span class="pl-en">classes</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L18" class="blob-num js-line-number js-blob-rnum" data-line-number="18"></td>
          <td id="file-08-ts-LC18" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">const</span> <span class="pl-s1">cssClasses</span> <span class="pl-c1">=</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L19" class="blob-num js-line-number js-blob-rnum" data-line-number="19"></td>
          <td id="file-08-ts-LC19" class="blob-code blob-code-inner js-file-line">      <span class="pl-c1">fa</span>: <span class="pl-c1">true</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L20" class="blob-num js-line-number js-blob-rnum" data-line-number="20"></td>
          <td id="file-08-ts-LC20" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">}</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L21" class="blob-num js-line-number js-blob-rnum" data-line-number="21"></td>
          <td id="file-08-ts-LC21" class="blob-code blob-code-inner js-file-line">    <span class="pl-s1">cssClasses</span><span class="pl-kos">[</span><span class="pl-s">'fa-'</span> <span class="pl-c1">+</span> <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">icon</span><span class="pl-kos">]</span> <span class="pl-c1">=</span> <span class="pl-c1">true</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L22" class="blob-num js-line-number js-blob-rnum" data-line-number="22"></td>
          <td id="file-08-ts-LC22" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">return</span> <span class="pl-s1">cssClasses</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L23" class="blob-num js-line-number js-blob-rnum" data-line-number="23"></td>
          <td id="file-08-ts-LC23" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-08-ts-L24" class="blob-num js-line-number js-blob-rnum" data-line-number="24"></td>
          <td id="file-08-ts-LC24" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/08.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-08-ts" class="Link--inTextBlock">
          08.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>This new version of the component is still incomplete: it does not support yet the focus simulation functionality.</p>
<p>But it solves all the problems listed above, because we have direct access to the HTML input!</p>
<p>Also, this new version has accidentally created a new problem - have a look at the input box now:</p>
<p><img src="https://s3-us-west-1.amazonaws.com/angular-university/blog-images/input-double-border.png" alt="Fonte Awesome double inputs" loading="lazy"></p>
<p>Do you notice the duplicate border? It looks the styling that we had put in place to remove the border from the HTML input is not working anymore!</p>
<p>Also, the focus functionality is missing.</p>
<p>It looks like despite the several problems that we have solved by using <code>ng-content</code>, we still have at this point two major questions about it:</p>
<ul>
<li>how to style projected content?</li>
<li>how to interact with projected content?</li>
</ul>
<h3 id="how-to-apply-styles-to-elements-projected-via-ng-content">How To Apply styles to elements projected via ng-content</h3>
<p>Let's start by understanding why the styles we had in place no longer work with <code>ng-content</code>. The current input styles look like this, and we can find them inside the <code>fa-input.component.css</code> file:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=10.css"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-10-css" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-css  " style="overflow: auto" tabindex="0" role="region" aria-label="10.css content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="10.css">
        <tbody><tr>
          <td id="file-10-css-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-10-css-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-10-css-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-10-css-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">input</span> {</td>
        </tr>
        <tr>
          <td id="file-10-css-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-10-css-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">border</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-10-css-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-10-css-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">outline</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-10-css-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-10-css-LC5" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/10.css" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-10-css" class="Link--inTextBlock">
          10.css
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>Here is why this does not work anymore: because these styles sit inside a file linked to the component, they will have applied at startup time an attribute that is unique to all the HTML elements inside that particular component template:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=11.css"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-11-css" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-css  " style="overflow: auto" tabindex="0" role="region" aria-label="11.css content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="11.css">
        <tbody><tr>
          <td id="file-11-css-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-11-css-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-11-css-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-11-css-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-ent">input</span>[<span class="pl-c1">_ngcontent-c0</span>] {</td>
        </tr>
        <tr>
          <td id="file-11-css-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-11-css-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">border</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-11-css-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-11-css-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">outline</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-11-css-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-11-css-LC5" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/11.css" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-11-css" class="Link--inTextBlock">
          11.css
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>So what is this strange identifier? Let's have a look at the runtime HTML on the page for our component:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=12.html"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-12-html" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-html  " style="overflow: auto" tabindex="0" role="region" aria-label="12.html content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="12.html">
        <tbody><tr>
          <td id="file-12-html-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-12-html-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-12-html-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-12-html-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;</span><span class="pl-ent">fa-input</span> <span class="pl-c1">icon</span>="<span class="pl-s">envelope</span>" <span class="pl-c1">_nghost-c0</span>=""<span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-12-html-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-12-html-LC3" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-12-html-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-12-html-LC4" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">&lt;</span><span class="pl-ent">i</span> <span class="pl-c1">_ngcontent-c0</span>="" <span class="pl-c1">class</span>="<span class="pl-s">fa fa-envelope</span>"<span class="pl-kos">&gt;</span><span class="pl-kos">&lt;/</span><span class="pl-ent">i</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-12-html-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-12-html-LC5" class="blob-code blob-code-inner js-file-line">  </td>
        </tr>
        <tr>
          <td id="file-12-html-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-12-html-LC6" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">&lt;</span><span class="pl-ent">input</span> <span class="pl-c1">placeholder</span>="<span class="pl-s">Email</span>" <span class="pl-c1">type</span>="<span class="pl-s">email</span>"<span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-12-html-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-12-html-LC7" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-12-html-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-12-html-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;/</span><span class="pl-ent">fa-input</span><span class="pl-kos">&gt;</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/12.html" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-12-html" class="Link--inTextBlock">
          12.html
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>This is a simplified version of the HTML, that helps better understand what is going on:</p>
<ul>
<li>we can see that each element of <code>fa-input</code> template, in this case, the icon tag gets applied a <code>_ngcontent-c0</code> attribute, which is unique to this component</li>
<li>all the styles of the component are then scoped to only elements containing this attribute</li>
<li>which means that the styles of the component will <strong>NOT</strong> affect the projected input, because if you notice it does not have the special attribute <code>_ngcontent-c0</code></li>
<li>this is normal because the input comes from another template other than the <code>fa-input</code> template</li>
</ul>
<h4 id="styling-projected-content">Styling projected content</h4>
<p>In order to style the projected input and remove the double border, we need to change the styles to something like this:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=09.css"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-09-css" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-css  " style="overflow: auto" tabindex="0" role="region" aria-label="09.css content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="09.css">
        <tbody><tr>
          <td id="file-09-css-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-09-css-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-09-css-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-09-css-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">:</span><span class="pl-c1">host</span> ::<span class="pl-c1">ng-deep</span> <span class="pl-ent">input</span> {</td>
        </tr>
        <tr>
          <td id="file-09-css-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-09-css-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">border</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-09-css-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-09-css-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">outline</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-09-css-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-09-css-LC5" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/09.css" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-09-css" class="Link--inTextBlock">
          09.css
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>So how do these new styles work? Let's break this down:</p>
<ul>
<li>we are prefixing the style with the <code>:host</code> selector, meaning that the styles will be applied only inside this component</li>
<li>we are then applying the <code>::ng-deep</code> modifier, which means that the style will no longer be scoped only to HTML elements of this particular component, but it will also affect any descendant elements</li>
</ul>
<p>To see how this works in practice, this is the actual CSS at runtime:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=14.css"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-14-css" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-css  " style="overflow: auto" tabindex="0" role="region" aria-label="14.css content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="14.css">
        <tbody><tr>
          <td id="file-14-css-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-14-css-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-14-css-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-14-css-LC2" class="blob-code blob-code-inner js-file-line">[<span class="pl-c1">_nghost-c0</span>] <span class="pl-ent">input</span> {</td>
        </tr>
        <tr>
          <td id="file-14-css-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-14-css-LC3" class="blob-code blob-code-inner js-file-line">    <span class="pl-c1">border</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-14-css-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-14-css-LC4" class="blob-code blob-code-inner js-file-line">    <span class="pl-c1">outline</span><span class="pl-kos">:</span> none;</td>
        </tr>
        <tr>
          <td id="file-14-css-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-14-css-LC5" class="blob-code blob-code-inner js-file-line">}</td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/14.css" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-14-css" class="Link--inTextBlock">
          14.css
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>So as we can see, the styles are still scoped to the component only, but they will leak through to any inputs inside the component at runtime: including the projected HTML input!</p>
<p>So this shows how to style projected content if necessary. Now let's fix the second part of the puzzle: how to interact with projected content, and simulate the focus functionality?</p>
<h3 id="interacting-with-projected-content-inside-ng-content">Interacting with Projected Content inside ng-content</h3>
<p>To be able to simulate the focus functionality, we need the <code>fa-input</code> input component to know that the projected input focus was either activated or blurred.</p>
<p>We cannot interact with the <code>ng-content</code> tag, and for example define event listeners on top of it.</p>
<p>Instead, the best way to interact with the projected input is to start by applying a new separate directive to the input.</p>
<p>Let's then create a directive named <code>inputRef</code>, and apply it to the HTML Input:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=16.html"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-16-html" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-html  " style="overflow: auto" tabindex="0" role="region" aria-label="16.html content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="16.html">
        <tbody><tr>
          <td id="file-16-html-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-16-html-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-16-html-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-16-html-LC2" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">&lt;</span><span class="pl-ent">h1</span><span class="pl-kos">&gt;</span>FA Input<span class="pl-kos">&lt;/</span><span class="pl-ent">h1</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-16-html-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-16-html-LC3" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-16-html-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-16-html-LC4" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">&lt;</span><span class="pl-ent">fa-input</span> <span class="pl-c1">icon</span>="<span class="pl-s">envelope</span>"<span class="pl-kos">&gt;</span>   </td>
        </tr>
        <tr>
          <td id="file-16-html-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-16-html-LC5" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-16-html-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-16-html-LC6" class="blob-code blob-code-inner js-file-line">      <span class="pl-kos">&lt;</span><span class="pl-ent">input</span> <span class="pl-c1">inputRef</span> <span class="pl-c1">type</span>="<span class="pl-s">email</span>" <span class="pl-c1">placeholder</span>="<span class="pl-s">Email</span>"<span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-16-html-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-16-html-LC7" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-16-html-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-16-html-LC8" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">&lt;/</span><span class="pl-ent">fa-input</span><span class="pl-kos">&gt;</span> </td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/16.html" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-16-html" class="Link--inTextBlock">
          16.html
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>We will take the opportunity to use that same directive to track if the input has the focus or not:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=15.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-15-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="15.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="15.ts">
        <tbody><tr>
          <td id="file-15-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-15-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-15-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-15-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Directive</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-15-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'[inputRef]'</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-15-ts-LC4" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-15-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">InputRefDirective</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-15-ts-LC6" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">focus</span> <span class="pl-c1">=</span> <span class="pl-c1">false</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-15-ts-LC7" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-15-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-15-ts-LC8" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">HostListener</span><span class="pl-kos">(</span><span class="pl-s">"focus"</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-15-ts-LC9" class="blob-code blob-code-inner js-file-line">  <span class="pl-en">onFocus</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-15-ts-LC10" class="blob-code blob-code-inner js-file-line">    <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">focus</span> <span class="pl-c1">=</span> <span class="pl-c1">true</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-15-ts-LC11" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-15-ts-LC12" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-15-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-15-ts-LC13" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">HostListener</span><span class="pl-kos">(</span><span class="pl-s">"blur"</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-15-ts-LC14" class="blob-code blob-code-inner js-file-line">  <span class="pl-en">onBlur</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-15-ts-LC15" class="blob-code blob-code-inner js-file-line">    <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">focus</span> <span class="pl-c1">=</span> <span class="pl-c1">false</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-15-ts-LC16" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-15-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-15-ts-LC17" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/15.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-15-ts" class="Link--inTextBlock">
          15.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>Here is what is going on in this directive:</p>
<ul>
<li>we have defined a focus property, that will be true or false depending if the native Input to which the directive was applied has the focus or not</li>
<li>the native focus and blur DOM events are being detected using the <code>@HostListener</code> decorator</li>
</ul>
<p>We can now use this directive and have it injected inside the Font Awesome Input component, effectively allowing us to interact with projected content!</p>
<p>Let's see what that would look like:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=17.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-17-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="17.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="17.ts">
        <tbody><tr>
          <td id="file-17-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-17-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-17-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-17-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-17-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-17-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-17-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;i class="fa" [ngClass]="classes"&gt;&lt;/i&gt;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-17-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-17-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-17-ts-LC8" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">styleUrls</span>: <span class="pl-kos">[</span><span class="pl-s">'./fa-input.component.css'</span><span class="pl-kos">]</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-17-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-17-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-17-ts-LC11" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-17-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-17-ts-LC12" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">Input</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-c1">icon</span>: <span class="pl-smi">string</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-17-ts-LC13" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-17-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-17-ts-LC14" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">ContentChild</span><span class="pl-kos">(</span><span class="pl-v">InputRefDirective</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-17-ts-LC15" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">input</span>: <span class="pl-smi">InputRefDirective</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L16" class="blob-num js-line-number js-blob-rnum" data-line-number="16"></td>
          <td id="file-17-ts-LC16" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-17-ts-L17" class="blob-num js-line-number js-blob-rnum" data-line-number="17"></td>
          <td id="file-17-ts-LC17" class="blob-code blob-code-inner js-file-line">  @<span class="pl-v">HostBinding</span><span class="pl-kos">(</span><span class="pl-s">"class.focus"</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L18" class="blob-num js-line-number js-blob-rnum" data-line-number="18"></td>
          <td id="file-17-ts-LC18" class="blob-code blob-code-inner js-file-line">  <span class="pl-k">get</span> <span class="pl-en">focus</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L19" class="blob-num js-line-number js-blob-rnum" data-line-number="19"></td>
          <td id="file-17-ts-LC19" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">return</span> <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">input</span> ? <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">input</span><span class="pl-kos">.</span><span class="pl-c1">focus</span> : <span class="pl-c1">false</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L20" class="blob-num js-line-number js-blob-rnum" data-line-number="20"></td>
          <td id="file-17-ts-LC20" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L21" class="blob-num js-line-number js-blob-rnum" data-line-number="21"></td>
          <td id="file-17-ts-LC21" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-17-ts-L22" class="blob-num js-line-number js-blob-rnum" data-line-number="22"></td>
          <td id="file-17-ts-LC22" class="blob-code blob-code-inner js-file-line">  <span class="pl-k">get</span>  <span class="pl-en">classes</span><span class="pl-kos">(</span><span class="pl-kos">)</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L23" class="blob-num js-line-number js-blob-rnum" data-line-number="23"></td>
          <td id="file-17-ts-LC23" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">const</span> <span class="pl-s1">cssClasses</span> <span class="pl-c1">=</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L24" class="blob-num js-line-number js-blob-rnum" data-line-number="24"></td>
          <td id="file-17-ts-LC24" class="blob-code blob-code-inner js-file-line">      <span class="pl-c1">fa</span>: <span class="pl-c1">true</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L25" class="blob-num js-line-number js-blob-rnum" data-line-number="25"></td>
          <td id="file-17-ts-LC25" class="blob-code blob-code-inner js-file-line">    <span class="pl-kos">}</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L26" class="blob-num js-line-number js-blob-rnum" data-line-number="26"></td>
          <td id="file-17-ts-LC26" class="blob-code blob-code-inner js-file-line">    <span class="pl-s1">cssClasses</span><span class="pl-kos">[</span><span class="pl-s">'fa-'</span> <span class="pl-c1">+</span> <span class="pl-smi">this</span><span class="pl-kos">.</span><span class="pl-c1">icon</span><span class="pl-kos">]</span> <span class="pl-c1">=</span> <span class="pl-c1">true</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L27" class="blob-num js-line-number js-blob-rnum" data-line-number="27"></td>
          <td id="file-17-ts-LC27" class="blob-code blob-code-inner js-file-line">    <span class="pl-k">return</span> <span class="pl-s1">cssClasses</span><span class="pl-kos">;</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L28" class="blob-num js-line-number js-blob-rnum" data-line-number="28"></td>
          <td id="file-17-ts-LC28" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-17-ts-L29" class="blob-num js-line-number js-blob-rnum" data-line-number="29"></td>
          <td id="file-17-ts-LC29" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/17.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-17-ts" class="Link--inTextBlock">
          17.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>As we can see, we have simply used the <code>@ContentChild</code> decorator to inject the <code>inputRef</code> directive inside the Font Awesome Input component.</p>
<p>Then using this directive and the boolean <code>focus</code> property, we have then set the CSS class named <code>focus</code> on the host elements using the <code>@HostBinding</code> decorator.</p>
<p>With this new implementation in place, we have now a fully functioning component, that is super-simple to use and supports implicitly all the HTML input properties, accessibility, third party properties and Angular Forms - all of that made possible by the use of content projection.</p>
<p>In the current implementation, we have so far been projecting the whole content of <code>fa-input</code>. But what if we would like to project only part of it?</p>
<h3 id="multi-slot-content-projection">Multi-Slot Content Projection</h3>
<p>Let's now say that we would like to project not only the HTML input itself, but also the icon inside the input. This is also possible using content projection.</p>
<p>In the content part of the the <code>fa-input</code> tag we can put multiple types of content, for example:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=18.html"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-18-html" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-html  " style="overflow: auto" tabindex="0" role="region" aria-label="18.html content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="18.html">
        <tbody><tr>
          <td id="file-18-html-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-18-html-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-18-html-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-18-html-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;</span><span class="pl-ent">fa-input</span> <span class="pl-c1">icon</span>="<span class="pl-s">envelope</span>"<span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-18-html-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-18-html-LC3" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-18-html-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-18-html-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">i</span> <span class="pl-c1">class</span>="<span class="pl-s">fa fa-envelope</span>"<span class="pl-kos">&gt;</span><span class="pl-kos">&lt;/</span><span class="pl-ent">i</span><span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-18-html-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-18-html-LC5" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-18-html-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-18-html-LC6" class="blob-code blob-code-inner js-file-line">  <span class="pl-kos">&lt;</span><span class="pl-ent">input</span> <span class="pl-c1">inputRef</span> <span class="pl-c1">type</span>="<span class="pl-s">email</span>" <span class="pl-c1">placeholder</span>="<span class="pl-s">Email</span>"<span class="pl-kos">&gt;</span></td>
        </tr>
        <tr>
          <td id="file-18-html-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-18-html-LC7" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-18-html-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-18-html-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">&lt;/</span><span class="pl-ent">fa-input</span><span class="pl-kos">&gt;</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/18.html" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-18-html" class="Link--inTextBlock">
          18.html
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>We can then consume the different types of content available inside the <code>fa-input</code> tag, by using the <code>select</code> property of <code>ng-content</code>:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=19.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-19-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="19.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="19.ts">
        <tbody><tr>
          <td id="file-19-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-19-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-19-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-19-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-19-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-19-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-19-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-19-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content select="i"&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-19-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-19-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content select="input"&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-19-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-19-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-19-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-19-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-19-ts-LC12" class="blob-code blob-code-inner js-file-line">   ...</td>
        </tr>
        <tr>
          <td id="file-19-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-19-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/19.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-19-ts" class="Link--inTextBlock">
          19.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>These two selectors are looking for a particular element type (an input or an icon tag), but we could also look for an element with a given CSS class, and combine multiple selectors.</p>
<p>For example, this selector would look for inputs with a given CSS class named <code>test-class</code>:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=20.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-20-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="20.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="20.ts">
        <tbody><tr>
          <td id="file-20-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-20-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-20-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-20-ts-LC2" class="blob-code blob-code-inner js-file-line"><span class="pl-c1">&lt;</span><span class="pl-smi">ng</span><span class="pl-c1"></span><span class="pl-c1">-</span><span class="pl-s1">content</span> <span class="pl-s1">select</span><span class="pl-c1">=</span><span class="pl-s">"input.test-class"</span><span class="pl-c1">&gt;</span><span class="pl-c1">&lt;</span><span class="pl-c1">/</span><span class="pl-s1">ng</span><span class="pl-c1">-</span><span class="pl-smi">content</span><span class="pl-c1">&gt;</span></td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
</div>

      </div>
      <div class="gist-meta">
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef/raw/b2310a9a6a8f80591513c8078c52a1fe8af7e44f/20.ts" style="float:right" class="Link--inTextBlock">view raw</a>
        <a href="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-20-ts" class="Link--inTextBlock">
          20.ts
        </a>
        hosted with ❤ by <a class="Link--inTextBlock" href="https://github.com">GitHub</a>
      </div>
    </div>
</div>

<p>It's also possible to capture content that does not match any selector. For example, this would also inject the input element into the template:</p>
<script src="https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef.js?file=21.ts"></script><link rel="stylesheet" href="https://github.githubassets.com/assets/gist-embed-59543e005c9c.css"><div id="gist47835784" class="gist">
    <div class="gist-file" translate="no" data-color-mode="light" data-light-theme="light">
      <div class="gist-data">
        <div class="js-gist-file-update-container js-task-list-container">
  <div id="file-21-ts" class="file my-2">
    
    <div itemprop="text" class="Box-body p-0 blob-wrapper data type-typescript  " style="overflow: auto" tabindex="0" role="region" aria-label="21.ts content, created by jhades on 12:16PM on May 19, 2017.">

        
<div class="js-check-hidden-unicode js-blob-code-container blob-code-content">

  <template class="js-file-alert-template">
  <div data-view-component="true" class="flash flash-warn flash-full d-flex flex-items-center">
  <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
    <span>
      This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
      <a class="Link--inTextBlock" href="https://github.co/hiddenchars" target="_blank">Learn more about bidirectional Unicode characters</a>
    </span>


  <div data-view-component="true" class="flash-action">        <a href="{{ revealButtonHref }}" data-view-component="true" class="btn-sm btn">    Show hidden characters
</a>
</div>
</div></template>
<template class="js-line-alert-template">
  <span aria-label="This line has hidden Unicode characters" data-view-component="true" class="line-alert tooltipped tooltipped-e">
    <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-alert">
    <path d="M6.457 1.047c.659-1.234 2.427-1.234 3.086 0l6.082 11.378A1.75 1.75 0 0 1 14.082 15H1.918a1.75 1.75 0 0 1-1.543-2.575Zm1.763.707a.25.25 0 0 0-.44 0L1.698 13.132a.25.25 0 0 0 .22.368h12.164a.25.25 0 0 0 .22-.368Zm.53 3.996v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 1.5 0ZM9 11a1 1 0 1 1-2 0 1 1 0 0 1 2 0Z"></path>
</svg>
</span></template>

  <table data-hpc="" class="highlight tab-size js-file-line-container" data-tab-size="4" data-paste-markdown-skip="" data-tagsearch-path="21.ts">
        <tbody><tr>
          <td id="file-21-ts-L1" class="blob-num js-line-number js-blob-rnum" data-line-number="1"></td>
          <td id="file-21-ts-LC1" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-21-ts-L2" class="blob-num js-line-number js-blob-rnum" data-line-number="2"></td>
          <td id="file-21-ts-LC2" class="blob-code blob-code-inner js-file-line">@<span class="pl-v">Component</span><span class="pl-kos">(</span><span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L3" class="blob-num js-line-number js-blob-rnum" data-line-number="3"></td>
          <td id="file-21-ts-LC3" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">selector</span>: <span class="pl-s">'fa-input'</span><span class="pl-kos">,</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L4" class="blob-num js-line-number js-blob-rnum" data-line-number="4"></td>
          <td id="file-21-ts-LC4" class="blob-code blob-code-inner js-file-line">  <span class="pl-c1">template</span>: <span class="pl-s">`</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L5" class="blob-num js-line-number js-blob-rnum" data-line-number="5"></td>
          <td id="file-21-ts-LC5" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L6" class="blob-num js-line-number js-blob-rnum" data-line-number="6"></td>
          <td id="file-21-ts-LC6" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content select="i"&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L7" class="blob-num js-line-number js-blob-rnum" data-line-number="7"></td>
          <td id="file-21-ts-LC7" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L8" class="blob-num js-line-number js-blob-rnum" data-line-number="8"></td>
          <td id="file-21-ts-LC8" class="blob-code blob-code-inner js-file-line"><span class="pl-s">    &lt;ng-content&gt;&lt;/ng-content&gt;</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L9" class="blob-num js-line-number js-blob-rnum" data-line-number="9"></td>
          <td id="file-21-ts-LC9" class="blob-code blob-code-inner js-file-line"><span class="pl-s"></span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L10" class="blob-num js-line-number js-blob-rnum" data-line-number="10"></td>
          <td id="file-21-ts-LC10" class="blob-code blob-code-inner js-file-line"><span class="pl-s">  `</span><span class="pl-kos">}</span><span class="pl-kos">)</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L11" class="blob-num js-line-number js-blob-rnum" data-line-number="11"></td>
          <td id="file-21-ts-LC11" class="blob-code blob-code-inner js-file-line"><span class="pl-k">export</span> <span class="pl-k">class</span> <span class="pl-smi">FaInputComponent</span> <span class="pl-kos">{</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L12" class="blob-num js-line-number js-blob-rnum" data-line-number="12"></td>
          <td id="file-21-ts-LC12" class="blob-code blob-code-inner js-file-line">   ...</td>
        </tr>
        <tr>
          <td id="file-21-ts-L13" class="blob-num js-line-number js-blob-rnum" data-line-number="13"></td>
          <td id="file-21-ts-LC13" class="blob-code blob-code-inner js-file-line"><span class="pl-kos">}</span></td>
        </tr>
        <tr>
          <td id="file-21-ts-L14" class="blob-num js-line-number js-blob-rnum" data-line-number="14"></td>
          <td id="file-21-ts-LC14" class="blob-code blob-code-inner js-file-line">
</td>
        </tr>
        <tr>
          <td id="file-21-ts-L15" class="blob-num js-line-number js-blob-rnum" data-line-number="15"></td>
          <td id="file-21-ts-LC15" class="blob-code blob-code-inner js-file-line">   </td>
        </tr>
  </tbody></table>
</div>


    </div>

  </div>
[x]https://gist.github.com/jhades/9e58cd0c8f3f777b215d9bd1841540ef#file-15-ts



</section>