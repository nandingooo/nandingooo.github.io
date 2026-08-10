| Skill | Level |
| ---- | ---- |
{% assign skills = site.data.skills.tehcnical | sort: "title" -%}
{% for skill in skills -%}
| {{skill.title}} | {{skill.level}} | 
{% endfor %}