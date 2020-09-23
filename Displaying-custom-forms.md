## General
When moving from one lane to another, you can attach custom scripts.
With this feature you can implement your own logic for updating the item that was moved, do some additional checks and abort the operation, or display custom forms for asking for further input.

When opening custom forms, you can define all fields, help texts and required states for the form.

Inside these custom transition forms, you can use labels, subtexts (display help information for each field) and gather different types of information.
You can use string, multiple lines of text, date, number and lookups as field types.

[Example](https://github.com/XRM-OSS/D365-PowerKanban/blob/master/src/web/data/exampleExternalScript.js#L8)

![image](https://user-images.githubusercontent.com/4287938/90894247-96b6a680-e3c0-11ea-8f52-a5c12b402aa5.png)