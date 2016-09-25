### Accordion
*flowblocks/accordion.ini | templates/blocks/accordion.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/accordion.html)*

The accordion has two fields:
- all_closed: *boolean* - If true, all accordion panes will be closed.
- items: *flow* - The list of accordion item blocks

##### Accordion Items

Each item has three fields:
- title: *string* - What appears on the accordion preview tab
- open: *boolean* - If true, the item's pane will be open on load.
- content: *markdown* - The actual accordion content inside

### Callout
*flowblocks/callout.ini | templates/blocks/callout.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/callout.html)*

This is a simple callout with three fields:
- content: *markdown* - What goes inside of the callout
- class: *string* - For any CSS classes you want to add
- closable: *boolean* - If true, callout will be closable.

### Modal/Reveal
*flowblocks/modal.ini | templates/blocks/modal.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/reveal.html)*

The modal flow block has three fields:
- link: *string* - The text of the link (i.e. "Click this button to reveal a modal!")
- class: *string* - For any CSS classes you want to add
- content: *flow* - Content inside the actual modal

### Progress Bar
*flowblocks/progress-bar.ini | templates/blocks/progress-bar.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/progress-bar.html)*

The progress bar has three fields:
- percent: *integer* - How full the progress bar is (i.e. 50 = 50% full)
- class: *string* - For any CSS classes you want to add
- text_appear: *boolean* - If true, text will appear on the progress bar indicating the percentage.

### Slider
*flowblocks/slider.ini | templates/blocks/slider.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/slider.html)*

This slider has three fields:
- start: *integer* - The start point of the slider
- end: *integer* - The end point of the slider
- vertical: *boolean* - If true, slider will be vertical.

### Table
*flowblocks/table.ini | templates/blocks/table.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/table.html)*

This component has six fields:
- hover: *boolean* - If true, rows will be darkened on hover.
- stack: *boolean* - If true, the table will be stacked on small screens.
- scroll: *boolean* - If true, the table will have horizontal scrolling to accommodate more content.
- class: *string* - For any CSS classes you want to add
- headings: *flow* - For your table headings - the # of headings should match the # of items in each row
- rows: *flow* - For your rows below the headings - the flow block field inside of rows is table-item (flowblocks/table-item.ini). The only field in table-item is a content markdown field. 

### Tabs
*flowblocks/tabs.ini | templates/blocks/tabs.html | [Foundation Docs Page](http://foundation.zurb.com/sites/docs/tabs.html)*

The tabs block has one field:
- tabs: *flow* - a block to hold all your tab items

##### Tab Items
*flowblocks/tabs-item.ini*

Tab items have three fields:
- title: *string* - The title of the tab (i.e. "Tab 1")
- active: *boolean* - If true, tab will open on load
- content: *markdown* - Content inside the tab

### MD Section
*flowblocks/md-section.ini | templates/blocks/md-section.html*

This is a section for markdown text with an optional CSS class field. 

### Image
*flowblocks/select-image.ini | templates/blocks/select-image.html*

This an image block that allows you to select an image from your attachments to display. It also includes a field for adding CSS classes (i.e. "center-image").