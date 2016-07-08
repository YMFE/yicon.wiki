## 通知接口

主要举出用户的通知接口。

### 获取全部通知

获取用户全部通知列表。

    GET /user/notifications

**Response**

```json
{
  "res": true,
  "data": []
}
```

### 批量设置通知为已读

批量标记通知为已读。

    GET /user/notifications/mark

**Response**

```json
{
  "res": true,
  "data": "标记已读成功"
}
```