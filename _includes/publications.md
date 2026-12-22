{% assign total_pubs = site.data.publications.main | size %}
<div class="section-header-row">
  <h2 id="publications" style="margin: 2px 0px 0px;">Publications</h2>
  <div class="pub-filter" role="tablist" aria-label="Filter publications">
    <button type="button" id="filter-selected" class="pub-filter-btn active" onclick="setPubFilter('selected')">Selected</button>
    <span class="pub-filter-sep">/</span>
    <button type="button" id="filter-all" class="pub-filter-btn" onclick="setPubFilter('all')">All ({{ total_pubs }})</button>
  </div>
</div>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications.main %}
{% assign title_url = link.paper | default: link.pdf | default: link.arxiv %}

<li{% unless link.selected %} class="extra-pub"{% endunless %}>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %}
    <a class="teaser-link" href="{{ link.image }}" onclick="return showTeaser(this)" aria-label="Enlarge figure: {{ link.title | escape }}">
      <img src="{{ link.thumb | default: link.image }}" class="teaser img-fluid z-depth-1" alt="{{ link.title | escape }}">
    </a>
    {% if link.conference_short %}
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title">
        {% if title_url %}
        <a href="{{ title_url }}" target="_blank" rel="noopener">{{ link.title }}</a>
        {% else %}
        {{ link.title }}
        {% endif %}
      </div>
      <div class="author">
        {% assign processed_authors = link.authors %}
        {% for author_pair in site.data.authors %}
          {% assign author_name = author_pair[0] %}
          {% assign author_url = author_pair[1] %}
          {% assign linked_author = '<a href="' | append: author_url | append: '" target="_blank" rel="noopener">' | append: author_name | append: '</a>' %}
          {% assign processed_authors = processed_authors | replace: author_name, linked_author %}
        {% endfor %}
        {{ processed_authors }}
      </div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.paper %}
      <a href="{{ link.paper }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">Paper</a>
      {% endif %}
      {% if link.arxiv %}
      <a href="{{ link.arxiv }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">arXiv</a>
      {% endif %}
      {% if link.pdf %}
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.code %}
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %}
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.bibtex %}
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %}
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %}
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
<br>
</li>

{% endfor %}

</ol>

<dialog id="teaser-view" aria-label="Enlarged figure" onclick="this.close()"><img alt=""></dialog>

<script>
// Thumbnails may be cropped; a click shows the whole figure.
function showTeaser(link) {
  var view = document.getElementById('teaser-view');
  if (!view.showModal) return true;
  var img = view.querySelector('img');
  img.src = link.href;
  img.alt = link.querySelector('img').alt;
  view.showModal();
  return false;
}
function setPubFilter(mode) {
  var container = document.querySelector('.publications');
  var selBtn = document.getElementById('filter-selected');
  var allBtn = document.getElementById('filter-all');
  var expanded = (mode === 'all');
  container.classList.toggle('expanded', expanded);
  selBtn.classList.toggle('active', !expanded);
  allBtn.classList.toggle('active', expanded);
}
</script>
</div>
