Things a live-template should be able to do:

 - conditional blocks - if
 - looping
 - live-bind innerHTML, text, attribute values, attributes themselves

Nice to haves:

 - hook up widgets/controls in the template
 - plugins

## EJS / ERB style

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

Positives:
 - lightweight (not much parsing)
 - flexible (works with almost any JS)

Negatives:
 - easy to make a syntax error

## Pipes (alternative to ERB/EJS)
```
| if( showNavigation ) { |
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
| } |
```
## CSS + Indent

```
if showNavigation
  ul.nav.nav-list
   li.nav-header Categories
   li
     a[href=javascript://][data-category=all] All ({{ contacts.count('all') }})
   [categories category]
     li|li.widget()|
       a[href=javascript://][data-category={{ category.data }}]
         {{ category.name }} ({{ contacts.count('all') }})
```

Positives
 - very terse syntax
 - less likely to make mistakes?

Negatives
 - harder to parse, making template engine likely bigger
 - less flexible syntax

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

Positives
 - valid html

Negatives
 - likely bigger (because everything else is bigger than EJS that has live-binding)
 - less flexible syntax? 

## JAML Style
```javascript
if( showNavigation ){
  ul( {className: "nav nav-list"},
    li( {className: "nav-header"} ),
    li(
      a( { href: "javascript://", "data-category": "all"},
         "(", span( contacts.count('all') ), ")"
      )
    ),
    categories.map(function(category){
      return li(
        function(el){ new widget(el) },
        a({href: "javascript://", attr: category.data},
          span( category.name ),
          "(",category.data,")"
        )
      )
    }) 
    })
  )
}
```

Positives
 - can probably be done very lightweight if it can be done w/o parsing
 - valid JS
 - easy on the eyes

Negatives
 - I'm not sure how to make this do live-binding without parsing.