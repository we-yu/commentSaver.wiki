画像の `config.inc.php` の内容から、現在の認証方式は `config` に設定されているようです。`config` 認証方式では、ユーザ名とパスワードが `config.inc.php` にハードコードされており、ログイン画面は表示されません。

ログイン時にパスワードを求められるようにするためには、`cookie` 認証方式を使用する必要があります。以下の手順で設定を変更できます：

1. `config.inc.php` の中で、以下の行を見つけます：

```php
$cfg['Servers'][$i]['auth_type'] = 'config';
```

2. この行を以下のように変更します：

```php
$cfg['Servers'][$i]['auth_type'] = 'cookie';
```

3. また、以下の行をコメントアウトまたは削除します：

```php
$cfg['Servers'][$i]['user'] = getenv('PMA_USER');
$cfg['Servers'][$i]['password'] = getenv('PMA_PASSWORD') ? getenv('PMA_PASSWORD') : '';
```

これにより、phpMyAdminはログイン画面を表示し、ユーザーにユーザ名とパスワードの入力を求めるようになります。

4. ファイルの変更を保存した後、phpMyAdminコンテナをリスタートします：

```bash
docker restart phpmyadmin
```

これで、http://54.255.145.116:18081/ にアクセスすると、phpMyAdminのログイン画面が表示され、ユーザー名とパスワードの入力を求められるはずです。