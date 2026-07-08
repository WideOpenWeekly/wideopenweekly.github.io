---

layout: base.njk

title: Home

description: Independent NASCAR fan blog covering Cup, O’Reilly Auto Parts Series, Craftsman Trucks, and ARCA.

---



<section class="hero">

&#x20; <span class="badge">Independent NASCAR Coverage</span>

&#x20; <h1>Wide Open Weekly</h1>

&#x20; <p>

&#x20;   Weekly NASCAR coverage across Cup, O’Reilly Auto Parts Series, Craftsman Trucks, and ARCA.

&#x20;   Race previews, recaps, history, points leaders, TV info, and enough dry humor to keep the thing from sounding like it was written in a sponsor hauler.

&#x20; </p>

</section>



<h2 class="section-title">Weekly Coverage</h2>



<div class="card-grid">

&#x20; <section class="card">

&#x20;   <span class="badge">Preview</span>

&#x20;   <h3>Weekend Race Preview</h3>

&#x20;   <p>Upcoming races, dates, times, tracks, where to watch, points leaders, and the storylines worth paying attention to.</p>

&#x20; </section>



&#x20; <section class="card">

&#x20;   <span class="badge">Recap</span>

&#x20;   <h3>Post-Race Weekend Recap</h3>

&#x20;   <p>Winners, big moments, points movement, surprises, and whatever aged poorly by lap 12.</p>

&#x20; </section>



&#x20; <section class="card">

&#x20;   <span class="badge">History</span>

&#x20;   <h3>This Week in NASCAR History</h3>

&#x20;   <p>A weekly look back at notable NASCAR moments, old-school weirdness, and why it still matters today.</p>

&#x20; </section>

</div>



<h2 class="section-title">Latest Posts</h2>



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

&#x20;   <p class="post-meta">The garage is open, but the first article has not rolled through inspection yet.</p>

&#x20; </article>

{% endfor %}

</div>



