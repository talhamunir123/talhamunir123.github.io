## Abstract
{{ site.thesis.abstract }}

## Hardware Stack
{% for item in site.thesis.components.hardware %}
- **{{ item.name }}** (`{{ item.part }}`): {{ item.role }}
{% endfor %}
