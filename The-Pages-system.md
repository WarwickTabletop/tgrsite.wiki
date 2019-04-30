The latest update will add a Pages system, allowing pages such as the homepage to be edited without needing a code update. Here's how it works:

- Pages can be added and edited in the admin site, under Pages. They may contain either Markdown or HTML for structure (though the two don't always play nice together).
- It is now used for all pages that arn't based on any database information.

The leftbar/rightbar fields are used to add content to the sidebars of that page. To use a nice panel, use this template.

```html
<div class="panel panel-default">
	<div class="panel-heading">
		Panel heading content (Optional)
	</div>
	<div class="panel-body">
		Panel main body content
	</div>
</div>
```

If you want the panel to be collapsible, use this instead:
```html
<div class="panel panel-default">
	<div class="panel-heading">
		Panel heading content (Optional)
	</div>
	<div class = "panel-collapse collapse in">
		<div class="panel-body">
			Panel main body content
		</div>
	</div>
</div>
```