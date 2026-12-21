---
title: "Team members"
permalink: /team/members/
layout: page
---

{% assign pi = site.data.pi[0] %}

<div class="pi-card" markdown="0">
{% if pi.photo %}<img src="{{ pi.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ pi.name }}" width="160" height="160">{% endif %}
<div>
<h2 class="pi-name">{{ pi.name }} — {{ pi.role }}</h2>
<p>{{ pi.bio }}</p>
<p class="team-links">
<a href="{{ pi.orcid }}">ORCID</a><span class="sep">&middot;</span><a href="{{ pi.website }}">Sanger profile</a><span class="sep">&middot;</span><a href="{{ pi.linkedin }}">LinkedIn</a>
</p>
</div>
</div>

## The team

<div class="team-grid" markdown="0">
{% for member in site.data.team_members %}
<div class="team-card">
{% if member.photo %}<img src="{{ member.photo | prepend: '/images/' | relative_url }}" class="team-photo" alt="{{ member.name }}" width="112" height="112" loading="lazy">{% endif %}
<h3 class="team-name">{{ member.name }}</h3>
<p class="team-role">{{ member.role }}</p>
<p class="team-info">{{ member.info }}</p>
<p class="team-links">
{% if member.orcid %}<a href="{{ member.orcid }}" class="icon-link" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
{% if member.website %}<a href="{{ member.website }}" class="icon-link" title="Website" aria-label="Website">{% include icon.html name="house" %}</a>{% endif %}
{% if member.linkedin %}<a href="{{ member.linkedin }}" class="icon-link" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
{% if member.github %}<a href="{{ member.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
</p>
</div>
{% endfor %}
</div>

## Former members

We're grateful to the colleagues who have contributed to the team's work:

<div class="team-grid" markdown="0">
{% for member in site.data.alumni %}
<div class="team-card">
{% if member.photo %}<img src="{{ member.photo | prepend: '/images/' | relative_url }}" class="team-photo" alt="{{ member.name }}" width="112" height="112" loading="lazy">{% endif %}
<h3 class="team-name">{{ member.name }}</h3>
<p class="team-role">{{ member.role }}</p>
<p class="team-info">{{ member.info }}</p>
<p class="team-links">
{% if member.orcid %}<a href="{{ member.orcid }}" class="icon-link" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
{% if member.linkedin %}<a href="{{ member.linkedin }}" class="icon-link" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
</p>
</div>
{% endfor %}
</div>
