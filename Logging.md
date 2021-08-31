The logging function allows you to create nicely formatted messages with level based display.
# Setup
## The storage
1) Merge the data into storage
```mcfunction
data merge storage smd:crafter {message:'<json>',level:<minLevel>,type:'INFO'|'WARNING'|'ERROR'}
```
2) Call the function
```mcfunction
function smithed:core/technical/tools/log
```

# Additional Help
## Code Snippets
You can find code snippets for VSCode [here](https://github.com/TheNuclearNexus/SmithedLibDocs/blob/main/smithed.code-snippets). If you need help installing code snippets go to [this page](https://code.visualstudio.com/docs/editor/userdefinedsnippets#_create-your-own-snippets)