---
layout: default
title: Archive
description: Every piece by Abdullah Bin Fahad, organised by date, topic and series.
permalink: /archive.html
---
{% assign cat_count = site.categories | size %}
<section class="page-hero">
    <div class="wrap">
        <span class="eyebrow reveal">Archive</span>
        <h1 class="page-title reveal">Everything I've written, <em class="grad">organised.</em></h1>
        <p class="page-lead reveal">{{ site.posts.size }} pieces across {{ cat_count }} topics — browse by timeline, by topic, or follow a story series from the first chapter.</p>
        <div class="chips chips-scroll jump reveal">
            <a class="chip" href="#timeline">Timeline</a>
            <a class="chip" href="#topics">Topics</a>
            <a class="chip" href="#series">Stories &amp; series</a>
            <a class="chip" href="#poetry">Poetry</a>
        </div>
    </div>
</section>

<div class="wrap archive-grid">
    <section class="archive-col" id="timeline">
        <h2 class="block-title"><span class="bt-ic">◷</span>Timeline</h2>
        {% assign postsByYear = site.posts | group_by_exp:"post", "post.date | date: '%Y'" %}
        {% for year in postsByYear %}
            <h3 class="year" id="{{ year.name }}">{{ year.name }}</h3>
            {% assign postsByMonth = year.items | group_by_exp:"post", "post.date | date: '%B'" %}
            {% for month in postsByMonth %}
            {% assign month_key = month.name | append: ' ' | append: year.name %}
            <div class="acc" data-date="{{ year.name }}-{{ month.items.first.date | date: '%m' }}">
                <button class="acc-head" type="button" id="{{ month_key | slugify }}" aria-expanded="false">
                    <span><b>{{ month.name }}</b> <small>{{ month.items.size }} {% if month.items.size == 1 %}piece{% else %}pieces{% endif %}</small></span>
                    <svg class="i chev" viewBox="0 0 24 24"><path d="m9 6 6 6-6 6"/></svg>
                </button>
                <div class="acc-body">
                    <ul class="post-rows">
                        {% for post in month.items %}
                        {% assign part_label = '' %}
                        {% if post.series %}
                            {% assign sp_list = site.posts | where: "series", post.series | sort: "date" %}
                            {% for sp in sp_list %}{% if sp.url == post.url %}{% assign part_label = forloop.index | prepend: ' · Part ' %}{% endif %}{% endfor %}
                        {% endif %}
                        <li data-title="{{ post.title | escape }}">
                            <span class="row-date">{{ post.date | date: "%b %d" }}</span>
                            <a href="{{ post.url }}">{{ post.title }}{{ part_label }}</a>
                            <span class="row-cat">{{ post.categories | first }}</span>
                        </li>
                        {% endfor %}
                    </ul>
                </div>
            </div>
            {% endfor %}
        {% endfor %}
    </section>

    <div class="archive-side">
        <section class="panel" id="series">
            <h2 class="block-title"><span class="bt-ic">❖</span>Stories &amp; series</h2>
            {% assign series_map = site.posts | group_by_exp:"post", "post.series" %}
            {% assign has_series = false %}
            {% for series in series_map %}
                {% if series.name != "" and series.name != nil %}
                    {% assign has_series = true %}
                    <div class="series-item" id="{{ series.name | slugify }}">
                        <div class="series-head"><b>{{ series.name }}</b><small>{{ series.items.size }} parts</small></div>
                        <ol class="series-parts">
                            {% assign sorted_parts = series.items | sort: "date" %}
                            {% for post in sorted_parts %}
                            <li><a href="{{ post.url }}">{% if post.chapter_name %}{{ post.chapter_name }}{% else %}{{ post.title }}{% endif %}</a></li>
                            {% endfor %}
                        </ol>
                    </div>
                {% endif %}
            {% endfor %}
            {% if has_series == false %}<p class="muted small">No multi-part series yet — novels and serial stories will appear here.</p>{% endif %}
        </section>

        <section class="panel" id="poetry">
            <h2 class="block-title"><span class="bt-ic">✎</span>Poetry</h2>
            {% assign poems = site.categories.Poetry %}{% assign poem_count = poems | size %}
            {% if poem_count > 0 %}
                <ul class="post-rows compact">
                {% for poem in poems %}
                    <li><span class="row-date">{{ poem.date | date: "%b %d" }}</span><a href="{{ poem.url }}">{{ poem.title }}</a></li>
                {% endfor %}
                </ul>
            {% else %}
                <p class="muted small">No poems published yet.</p>
            {% endif %}
        </section>

        <section class="panel" id="topics">
            <h2 class="block-title"><span class="bt-ic">#</span>Topics</h2>
            {% assign categories = site.categories | sort %}
            {% for category in categories %}
            <details class="topic" id="{{ category[0] | slugify }}">
                <summary><span>{{ category[0] }}</span><small>{{ category[1].size }}</small></summary>
                <ul>
                    {% assign displayed_series = "" %}
                    {% for post in category[1] %}
                        {% if post.series %}
                            {% unless displayed_series contains post.series %}
                                {% assign displayed_series = displayed_series | append: "|" | append: post.series %}
                                <li><a href="#{{ post.series | slugify }}">{{ post.series }} <em>(series)</em></a></li>
                            {% endunless %}
                        {% else %}
                            <li><a href="{{ post.url }}">{{ post.title }}</a></li>
                        {% endif %}
                    {% endfor %}
                </ul>
            </details>
            {% endfor %}
        </section>
    </div>
</div>

<script>
(function(){
    var accs=[].slice.call(document.querySelectorAll('.acc'));
    function setOpen(a,o){a.classList.toggle('open',o);a.querySelector('.acc-head').setAttribute('aria-expanded',o)}
    var latest='';accs.forEach(function(a){if(a.dataset.date>latest)latest=a.dataset.date});
    accs.forEach(function(a){if(a.dataset.date===latest)setOpen(a,true);a.querySelector('.acc-head').addEventListener('click',function(){setOpen(a,!a.classList.contains('open'))})});
    function openHash(){var h=decodeURIComponent(location.hash.slice(1));if(!h)return;var t=document.getElementById(h);if(!t)return;
        var acc=t.closest('.acc');if(acc)setOpen(acc,true);if(t.tagName==='DETAILS')t.open=true;
        setTimeout(function(){t.scrollIntoView({behavior:'smooth',block:'start'})},120)}
    openHash();window.addEventListener('hashchange',openHash);
})();
</script>
