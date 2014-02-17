If the page contains JavaScript that modifies DOM the modified HTML will get saved when you save the page in Pinegrow.

For example, if you have Bootstrap tooltips on the page and you save the page while a tooltip is active, the saved HTML will contain the open tooltip.

A way around this is to disable any scripts that modify DOM when editing the page in Pinegrow.

Use the code:
```
var isEdit = document.location.search.indexOf('pgedit=1') >= 0;

if(!isEdit) {
    //run the script because we're not in Pinegrow editor
}
```