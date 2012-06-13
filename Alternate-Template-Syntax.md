Things a live-template should be able to do:

 - conditional blocks - if
 - looping
 - live-bind innerHTML, text, attribute values, attributes themselves

Nice to haves:

 - hook up widgets/controls in the template
 - plugins

## Original

```
<% if( showNavigation ) { %>
  <ul class="nav nav-list">
	<li class="nav-header">Categories</li>
	<li>
		<a href="javascript://" data-category="all">All (<%= contacts.count('all') %>)</a>
	</li>
	<% categories.each(function(category){ %>
		<li <%= (el)-> el.widget() %> >
			<a href="javascript://" data-category="<%= category.data %>">
				<%= category.name %> (<%= contacts.count(category.data) %>)
			</a>
		</li>
	<% }) %>
  </ul>
<% } %>
```
## Pipes
```
<ul class="nav nav-list">
	<li class="nav-header">Categories</li>
	<li>
		<a href="javascript://" data-category="all">All (|= contacts.count('all') |)</a>
	</li>
	| categories.each(function(category){ |
		<li |= (el) -> el.widget() |>
			<a href="javascript://" data-category="|= category.data |">
				|= category.name | (|= contacts.count(category.data) |)
			</a>
		</li>
	| }) |
</ul>
```
## Indent sensitive

```
if(showNavigation)
  ul.nav.nav-list
   li.nav-header Categories
   li
     a[href=javascript://][data-category=all] All ({{ contacts.count('all') }})
   [categories category]
     li|li.widget()|
       a[href=javascript://][data-category={{ category.data }}]
         {{ category.name }} ({{ contacts.count('all') }})
```


## Valid HTML (basically knockout)
```
<ul class="nav nav-list" data-bind="if: showNavigation">
	<li class="nav-header">Categories</li>
	<li>
		<a href="javascript://" data-category="all">All (<span data-bind="html: contacts.count('all')"></span>)</a>
	</li>
        <!-- ko foreach: categories -->
		<li data-bind="widget: widget">
			<a href="javascript://" data-bind="attr: {data-category: category.data}">
				<span data-bind="text: name"></span>
                                (<span data-bind="text: data"></span>)
			</a>
		</li>
	<!-- /ko -->
</ul>
```