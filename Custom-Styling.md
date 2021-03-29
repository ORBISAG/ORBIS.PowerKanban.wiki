Sometimes you might want to apply some custom styling to PowerKanban.
There are styling callbacks where you can use functions for returning style objects, or for static styles you can load custom style sheets.

## Custom Style Sheets
Until now, all fields that are rendered to D365-PowerKanban tiles have three CSS classes set: `d365-powerkanban-field`, `d365-powerkanban-field-ENTITY` and `d365-powerkanban-field-ENTITY-FIELD`. By supplying a CSS url inside your config with the following content, you could for example add a styling on large fields (such as description), which only shows up to 3 lines, while any pending content is hidden while three dots are shown for signalizing that content was clipped.

CSS: 
```CSS
.d365-powerkanban-field-task-description {
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
```

PowerKanban Config:
```JSON
{
    "primaryEntity": {
        "logicalName": "task",
        "swimLaneSource": "statuscode",
        "fitLanesToScreenWidth": true
    },
    "cachingEnabled": true,
    "customStyleUrl": "/WebResources/new_pkanban_style.css"
}
```

This looks like that:

![image](https://user-images.githubusercontent.com/4287938/112849683-96466280-90a9-11eb-93cd-73a5f0a2c640.png)
