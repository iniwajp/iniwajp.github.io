---
title: ブログ一覧
---

<h1 class="post-list-heading">ブログ記事一覧</h1>

<ul class="post-list">
  {% for post in site.posts %}
    <li class="post-list-item">
      <a class="post-list-link" href="{{ post.url | relative_url }}">
        <div class="post-list-meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y年%m月%d日" }}</time>
          {% if post.categories and post.categories.size > 0 %}
            {% for cat in post.categories %}
              <span class="post-badge category">{{ cat }}</span>
            {% endfor %}
          {% endif %}
        </div>
        <span class="post-list-title">{{ post.title }}</span>
      </a>
    </li>
  {% endfor %}
</ul>
