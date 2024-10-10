Chinese/[English](https://github.com/duiliuliu/logseq-plugin-files-manager/wiki/Customizing-Page-Properties-with-Logseq-Plugin)
---

操作使用分享

使用 Logseq 插件时，您可以在创建新页面时配置默认属性。空值属性将被忽略。如果需要添加默认为空的属性，您可以将值设置为空格。请避免与系统属性冲突。如果您需要设置 'createTime' 属性，请按 'createdTime'：'${getDatetime()}' 格式配置，因为插件将使用此属性。

例如：

```json
{
  "createdTime": "${getDatetime()}", // Timestamp creation time; alternatively, use "${getDatetimeSkipJournal(page)}" to exclude journal pages
  "icon": "${randomIcon(page)}", // Generates a random icon; skips journal pages if 'page' is specified, otherwise applies to all pages
  "process": "{{renderer :todomaster}}", // Requires the todoMaster plugin for rendering
  "heatMap": "{{renderer :days-year, [[${page.originalName}]]}}", // Requires the days plugin for rendering the heatmap based on the page's original name
  "temperature": "${getTemperature(page)}" // Retrieves the temperature metric for the specified page
}
```

支持的变量

getDatetime(page): 返回当前日期和时间。
randomIcon(page): 根据页面返回一个随机图标。
自定义变量配置
您可以在模板中使用自定义变量。变量类型为 CustomVariable=(input?: any) => string。

例如：

```javascript
[
    function test() {
        return "test";
    },
    async function getTemperature(page) {
        if (page?.["journal?"]) {
            return '';
        }
        try {
            const response = await timeoutPromise(fetch("https://wttr.in/?format=%t"), 1000); 
            if (!response.ok) {
                throw new Error('Network response was not ok');
            }
            const data = await response.text();
            return "温度-" + data;
        } catch (error) { 
            return "";
        }
    },
    function getDatetime() {  
        return Date.now();
    }
    function getDatetimeSkipJournal(page) { 
        if (page?.["journal?"]) {
            return '';
        }
        return Date.now();
    }
]
```