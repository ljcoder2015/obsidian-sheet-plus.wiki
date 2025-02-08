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

## How to Embed Sheet Link

1. **Select the Range**: Highlight the area of the sheet you want to embed.

2. **Right-click**: Right-click on the selected range to open the context menu.

3. **Generate Sheet Link**: From the context menu, select the option "Generate Sheet Link."

4. **Copy to Clipboard**: After selecting this option, the link will be generated and automatically copied to your clipboard.

<img width="1369" alt="image" src="https://github.com/user-attachments/assets/3fe02ae5-83c1-48c0-8374-3c533a81e4aa" />

You can then paste this link wherever you need it. This allows for easy embedding of specific sheet ranges into your documents.

<img width="1371" alt="image" src="https://github.com/user-attachments/assets/bb08c45b-fec0-41fd-8cfe-0409cc8d02f3" />

## How to Embed HTML Link

Similarly, by selecting the "Generate HTML Link" option from the context menu, you can create an embedded HTML link.

<img width="1715" alt="image" src="https://github.com/user-attachments/assets/ddd89602-8234-46b8-b117-32a2e129d324" />

Simply paste the link into the document, and the selected content will be rendered as an HTML table automatically.

<img width="1723" alt="image" src="https://github.com/user-attachments/assets/48aec3a7-5822-4b94-bece-8b68dc265882" />
