When using the Logseq plugin, you can configure default properties for new pages. Properties with empty values will be ignored. If you need to add properties that are empty by default, you can set the value to a space. Please avoid conflicts with system properties. If you need to set the 'createTime' property, please configure it as 'createdTime':'${getDatetime()}', as the plugin will use this property.

For example:

json
{"createdTime":"${getDatetime()}","icon":"${randomIcon(page)}"}
Supported Variables

getDatetime(page): Returns the current date and time.
randomIcon(page): Returns a random icon based on the page.
Custom Variable Configuration
You can use custom variables in the template. Variable type is CustomVariable=(input?: any) => string.

For example:

```javascript
[
    function test() { return "test" },
    function getDatetime() {
        return Date.now()
    },
    function getDatetimeSkipDaily(page) {
        if (page?.["journal?"]) {
            return ""
        }
        return Date.now()
    }
]
```