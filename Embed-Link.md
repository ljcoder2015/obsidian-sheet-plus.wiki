## Embed link rule

```
![[file-folder/file-name#sheet-name|start-cell:end-cell<sheet-height>{html}]]
```
> `file-folder/file-name`: file path
>
> `sheet-name`: Designate the specific sheet to embed using its sheet name.
>
>`start-cell`: Starting cell of the selected range in sheet. eg: D8
>
>`end-cell`: Ending cell of the selected range in sheet. eg: G14
>
>`{html}`: Indicate the type of link rendering within curly braces, such as sheet, HTML, chart, etc.
>
>`<sheet-height>`: Height of the rendered content area; this setting does not apply to the HTML type.

eg.
```
![[Excel 2024-06-05 13.41.50.univer#Sheet1|D8:G14<1000>{html}]]
```