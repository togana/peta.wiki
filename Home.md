# APIリファレンス

## auth

### Post `auth/token`

- params

```
{
  name: String ユーザー名
  password: String パスワード
}
```

- response

```
{
　　token: String トークンを返します。
}
```

## user

### Post `user/`

- params

```
{
  name: String ユーザー名
  password: String パスワード
  admin: Boolean adminフラグ
}
```

- response

```
{
  message: String メッセージ
}
```

### Get `user/`

- header or query

```
token
```

- response

```
{
  UserObject
}
```
