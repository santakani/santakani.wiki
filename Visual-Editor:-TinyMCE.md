## Choose TinyMCE

### Why we do not use Markdown

Our users might not want to remember a new markup.

### Why use TinyMCE rather than others

TinyMCE is what we know that has features we need. We do not have time to compare all these WYSIWYG editors.

## Configuration

### Toolbar and Menubar

We only need basic editing functions. So menubar is removed.

Toolbar icons:

![Imgur](http://i.imgur.com/4kr5dnR.png)

### Image Manager

We use our own image manager to upload and select images.

![Imgur](http://i.imgur.com/dQZLM1J.png)

### Copy Paste

Copy as plain text, remove all styles, tags, images, and other media elements. This makes content easy to clean when users copied them from webpage, Google Docs, Microsoft Word...

### Source Edit

Users cannot select source edit mode. This can avoid most of markup mistakes and injection.

## API

All HTML content will be checked by "safetext" middleware. It will remove all JavaScripts and other non-safe things.
