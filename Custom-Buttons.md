## General
You can add custom buttons to both primary and secondary entity.
This can be achieved by defining a custom script.
For primary entity, you can also define "normal" CRM ribbon buttons which will be shown at the top, but the secondary entity can only receive buttons using custom scripts inside PowerKanban.


Custom Buttons are displayed in the dropdown selector at the upper right of each tile.
On click of one of your custom buttons you receive a context that contains the whole data for the record that the user clicked on, as well as some support data (reference to xrm-webapi-client instance and so on).

[Example Script](https://github.com/XRM-OSS/D365-PowerKanban/blob/master/src/web/data/exampleExternalScript.js#L64)

[Example config](https://github.com/XRM-OSS/D365-PowerKanban/blob/652601d3f8c18bca4d52a9a629ce095ce701799a/src/web/domain/BoardViewConfig.ts#L18)