# ThinkPHP

ThinkPHP是一个快速、兼容而且简单的轻量级国产PHP开发框架，遵循Apache 2开源协议发布，使用面向对象的开发结构和MVC模式，融合了Struts的思想和TagLib标签库，RoR的ORM映射和ActiveRecord模式

ThinkPHP可以支持windows/Unix/Linux等服务器环境，正式版需要PHP5.0以上版本，支持Mysql、PgSQL、Sqlite等多种数据库以及PDO扩展

## 2.x/3.0 Getshell

在ThinkPHP 2.x以及3.0版本中，使用preg_replace正则替换方法的可执行模式来匹配路由，PHP会将preg_replace替换后的内容作为PHP代码执行

```php
function preg_replace(
    string|array $pattern,
    string|array $replacement,
    string|array $subject,
    int $limit = -1,
    int &$count = null
): string|array|null
```

搜索 `subject` 中匹配 `pattern` 的部分，以 `replacement` 进行替换

- `pattern`：要搜索的模式。可以是一个字符串或字符串数组
- `replacement`：用于替换的字符串或字符串数组
- `subject`：要进行搜索和替换的字符串或字符串数组
- `limit`：每个模式在每个 `subject` 上进行替换的最大次数。默认是 `-1`(无限)

- `count`：如果指定，将会被填充为完成的替换次数

**示例**

将`Hello, World!`中的`World`替换为`PHP`

```php
<?php
// World -> PHP
$pattern = 'World';
$replacement = 'PHP';
$subject = 'Hello World!';
$result = preg_replace($pattern, $replacement, $subject);
echo $result;
```

> ![](img/1.png)

其中pattern可以是正则表达式，用于匹配特定格式的内容，例如忽略大小写`\i`

```java
<?php
// World -> PHP
$pattern = '/world/i';
$replacement = 'PHP';
$subject = 'Hello WORLD!';
echo preg_replace($pattern, $replacement, $subject);
```

而preg_replace有一个`/e`可执行模式，会将replacement中的内容作为PHP代码执行

```java
<?php
// World -> PHP
$pattern = '/world/ei';
$replacement = 'print_r(1);';
$subject = 'Hello WORLD!';
echo preg_replace($pattern, $replacement, $subject);
```

> ![](img/2.png)

在ThinkPHP源码中存在这样一段

```php
$depr = '\/';
$paths = explode($depr, trim($_SERVER['PATH_INFO'], '/'));
$res = preg_replace('/(\w+)' . $depr . '([^' . $depr . '\/]+)/e', '$var[\'\\1\']="\\2";', implode($depr, $paths));
```

先来分析这个复杂的正则表达式

```php
'/(\w+)' . $depr . '([^' . $depr . '\/]+)/e'
```

