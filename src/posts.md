---

layout: base.njk

title: Posts

description: Latest Wide Open Weekly NASCAR posts, including race previews, recaps, history articles, and one-off NASCAR topics.

permalink: /posts/

---



# Latest Posts



<div class="post-list">

{% for post in collections.post | reverse %}

&#x20; <article>

&#x20;   <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>

&#x20;   <p class="post-meta">{{ post.date | readableDate }}</p>

&#x20;   <p>{{ post.data.summary }}</p>

&#x20; </article>

{% else %}

&#x20; <article>

&#x20;   <h2>No posts yet</h2>

&#x20;   <p class="post-meta">No articles have been published yet. Somehow, NASCAR discourse survived another day.</p>

&#x20; </article>

{% endfor %}

</div>



