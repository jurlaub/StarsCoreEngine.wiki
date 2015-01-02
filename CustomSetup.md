# Purpose
Custom setup allows the user to modify the data elements of the StarsCoreEngine in the form of custom data files. 

# Customize
Some files can be customized from a command line dialog. Some (like the tech tree) are better suited to editing via a text editor.

## Custom Universe Setup

## Tech Tree

>             'customComponents' -> done after standard tech tree
>             If the Custom File contains the following entry "OnlyUseCustomTechTree"] == "True"
>             then the tech tree will only use the custom file.
>
>             The merge approach assumes a structure like:
>             {armor: {componentName1: {attributes: value, attributes: value },
>                     componentName2: {attributes: value, attributes: value }},
>             weapon: {componentName3: {attributes: value, attributes: value },
>                     componentName4: {attributes: value, attributes: value }},
>             customComponents : {componentName1: {attributes: modValue, attributes: value },
>                                 NewComponent: {attributes: value, attributes: value }}}
>             
>
>             Rational:
>             Changes to the tech tree should be in CustomComponents, however,
>             If the user captured the tech tree to file, made changes to a few 
>             of the components, those edits will be captured in the tech tree. 
>             
>             Priority for merging is: 
>             1) entries in CustomComponents
>             2) changes made to anything in the Tech Tree file
>             3) Standard tech tree