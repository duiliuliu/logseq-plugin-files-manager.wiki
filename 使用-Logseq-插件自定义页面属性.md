Chinese/[English](https://github.com/duiliuliu/logseq-plugin-files-manager/wiki/Customizing-Page-Properties-with-Logseq-Plugin)
---

操作使用分享

使用 Logseq 插件时，您可以在创建新页面时配置默认属性。空值属性将被忽略。如果需要添加默认为空的属性，您可以将值设置为空格。请避免与系统属性冲突。如果您需要设置 'createTime' 属性，请按 'createdTime'：'${getDatetime()}' 格式配置，因为插件将使用此属性。

例如：

json
{"createdTime":"${getDatetime()}","icon":"${randomIcon(page)}"}
支持的变量

getDatetime(page): 返回当前日期和时间。
randomIcon(page): 根据页面返回一个随机图标。
自定义变量配置
您可以在模板中使用自定义变量。变量类型为 CustomVariable=(input?: any) => string。

例如：

```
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