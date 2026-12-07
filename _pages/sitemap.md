---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

[Machine-readable sitemap (XML)]({{ '/sitemap.xml' | relative_url }})

## Pages

- [Home]({{ '/' | relative_url }})
{% for item in site.data.navigation.main %}- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}- [Site privacy]({{ '/terms/' | relative_url }})

## Publications

{% for item in site.publications reversed %}- [{{ item.title | strip_html }}]({{ item.url | relative_url }})
{% endfor %}
## Talks

{% for item in site.talks reversed %}- [{{ item.title | strip_html }}]({{ item.url | relative_url }})
{% endfor %}
