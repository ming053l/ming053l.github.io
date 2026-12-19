---
permalink: /blog/write/
title: "Write"
author_profile: true
sitemap: false
---

<h1 id="write">Write</h1>

<p class="blog-intro">Writing desk for the blog. Edits are made on GitHub and go live about a minute after you press <b>Commit changes</b>.</p>

<p><a class="blog-btn" id="new-post" href="#">+ New post</a></p>

<h2>Posts</h2>
<ul class="blog-list">
{% for post in site.posts %}
  <li class="blog-item">
    <a class="blog-item__title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p class="blog-meta">{{ post.date | date: "%B %-d, %Y" }} · <a href="https://github.com/{{ site.repository }}/edit/main/{{ post.path }}">Edit</a></p>
  </li>
{% endfor %}
</ul>

<h2>Unpublished</h2>
<ul class="blog-list">
  <li class="blog-item">
    <span class="blog-item__title">論文變便宜之後</span>
    <p class="blog-meta"><a href="https://github.com/{{ site.repository }}/edit/main/_posts/2026-12-19-after-papers-get-cheap.md">Edit</a> · to publish, delete the line <code>published: false</code></p>
  </li>
</ul>

<h2>How to</h2>
<ul>
  <li><b>Write:</b> plain Markdown. <code>## </code> for a heading, <code>**bold**</code>, <code>- </code> for a list, <code>![alt](/images/xxx.png)</code> for an image.</li>
  <li><b>Hide a post:</b> add <code>published: false</code> between the <code>---</code> lines at the top.</li>
  <li><b>Bigger editor:</b> on any GitHub page of the repo, press <kbd>.</kbd> to open it in a full editor (github.dev).</li>
  <li><b>Phone:</b> the Edit links work in a mobile browser while you are signed in to GitHub.</li>
</ul>

<script>
(function () {
  var d = new Date();
  var p = function (n) { return (n < 10 ? '0' : '') + n; };
  var date = d.getFullYear() + '-' + p(d.getMonth() + 1) + '-' + p(d.getDate());
  var tpl = '---\ntitle: "New post"\ndescription: "One sentence shown in the post list."\ntags: [reflection]\n---\n\nStart writing here.\n';
  var url = 'https://github.com/{{ site.repository }}/new/main/_posts?filename=' +
    encodeURIComponent(date + '-new-post.md') + '&value=' + encodeURIComponent(tpl);
  document.getElementById('new-post').href = url;
})();
</script>
