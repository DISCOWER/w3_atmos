---
title: Changelog
author: Elias Krantz
date: 2026-11-24
order_no: 0
category: Jekyll
layout: post
---

{% assign changelog_entries = site.data.changelog | sort: "date" | reverse %}
<ul>
{% for entry in changelog_entries %}
{% include changelog-entry.html entry=entry %}
{% endfor %}
</ul>
