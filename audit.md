## 审核接口

主要举出审核相关的数据接口，包含按库获取审核列表以及审核图标入库。

### 获取审核列表

获取库管全部待审核图标列表。

    GET /owner/icons

**Response**

```json
{
    "ret": true,
    "data": [{
        "id": 1,
        "name": "3w",
        "alias": "www",
        "admin": 1,
        "icons": []
    }]
}
```

### 审核图标入库

本接口也是集合性接口，提供的操作有：标记审核失败的图标，将审核成功的图标传入大库并生成 `name` `tags` `font_class` 和 `code`。审核入库成功后回返回全部大库已通过审核的图标。

    POST /owner/repository/:repoId/icons

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`icons`     |`array` |审核图标数组，需要包含大库 id 和是否审核通过

**Input Example**

```json
{
    "icons": [
        {
            "id": 7,
            "style": "-o",
            "name": "酒杯",
            "tags": "酒杯,酒杯,呵呵",
            "passed": true
        },
        {
            "id": 8,
            "style": "-o",
            "name": "嘿嘿",
            "tags": "酒杯,酒杯,呵呵",
            "passed": false
        }
    ]
}
```

**Response**

```json
{
    "ret": true,
    "data": "审核成功"
}
```