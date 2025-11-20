# PHP Readability 代码深度分析报告

## 项目概况
- **项目名称**: php-readability
- **最后更新**: 2014年2月8日（已超过10年未维护）
- **版本**: v0.21
- **原始来源**: Arc90 Readability.js 的 PHP 移植版

---

## 一、过期代码问题分析

### 1.1 PHP 版本要求过时
**位置**: `README.md:10`
```
Requirements: PHP Version >= 5
```

**问题**:
- PHP 5.x 系列已全部停止官方支持（PHP 5.6 于 2018年12月31日停止支持）
- 当前 PHP 主流版本是 PHP 8.1/8.2/8.3/8.4
- 缺少类型声明、命名空间等现代 PHP 特性

### 1.2 过时的 Magic Quotes 处理
**位置**: `common.inc.php:22`
```php
$magic_quotes = ini_get("magic_quotes_gpc") ? true : false;
```

**问题**:
- `magic_quotes_gpc` 在 PHP 5.4.0 中已被移除
- 这个安全特性本身就是错误的设计，早已废弃
- 现代代码应使用预处理语句（PDO）或过滤函数

### 1.3 旧式的类构造方式
**位置**: `lib/Readability.inc.php:59-88`

**问题**:
- 缺少命名空间（Namespaces）
- 没有使用类型声明（Type Declarations）
- 没有使用返回类型声明（Return Type Declarations）
- 缺少严格模式 `declare(strict_types=1);`

### 1.4 过时的错误抑制符使用
**位置**: `lib/Readability.inc.php:73`
```php
if (!@$this->DOM->loadHTML('<?xml encoding="'.Readability::DOM_DEFAULT_CHARSET.'">'.$source))
```

**问题**:
- 使用 `@` 错误抑制符是不良实践
- 应该使用 `libxml_use_internal_errors(true)` 来正确处理错误
- 代码中第71行注释掉了正确的做法

### 1.5 不安全的 cURL 配置
**位置**: `index.php:36-44`

**问题**:
- 缺少 SSL 证书验证选项
- 没有设置 `CURLOPT_SSL_VERIFYPEER` 和 `CURLOPT_SSL_VERIFYHOST`
- 可能导致中间人攻击（MITM）

---

## 二、安全问题

### 2.1 URL 验证不足 (SSRF 风险)
**位置**: `index.php:19-20`
```php
if (!preg_match('/^http:\/\//i', $request_url) ||
    !filter_var($request_url, FILTER_VALIDATE_URL, FILTER_FLAG_SCHEME_REQUIRED))
```

**问题**:
- 只允许 `http://` 协议，不支持 `https://`（现代网站必须）
- 没有防止访问内网地址（127.0.0.1, 192.168.x.x, 10.x.x.x 等）
- 存在 SSRF（服务器端请求伪造）攻击风险

### 2.2 XSS 跨站脚本攻击风险
**位置**: `index.php:75-76`
```php
$title   = $Data['title'];
$content = $Data['content'];
include 'template/reader.html';
```

**问题**:
- 直接输出未转义的 HTML 内容
- 如果恶意网站在 title 或 content 中注入脚本，可能导致 XSS 攻击
- 应该使用 `htmlspecialchars()` 或现代模板引擎

### 2.3 不安全的文件操作
**位置**: `index.php:50`
```php
@file_put_contents($request_url_cache_file, $source);
```

**问题**:
- 使用 `@` 抑制错误，可能隐藏文件系统问题
- 没有检查缓存目录的写入权限
- 缓存文件名基于 MD5，但没有路径遍历保护

### 2.4 过时的 User Agent
**位置**: `config.inc.php:17`
```php
define('USER_AGENT', "Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.2; Trident/4.0)");
```

**问题**:
- 模拟 IE 8 浏览器（2009年的浏览器）
- 许多现代网站可能拒绝或返回降级内容

---

## 三、代码质量问题

### 3.1 编码转换问题
**位置**: `lib/Readability.inc.php:63`
```php
$source = mb_convert_encoding($source, 'HTML-ENTITIES', $input_char);
```

**问题**:
- `HTML-ENTITIES` 编码已过时
- 应使用更现代的 UTF-8 处理方式
- 可能导致特殊字符丢失或乱码

### 3.2 正则表达式效率低下
**位置**: `lib/Readability.inc.php:109`
```php
$string = preg_replace("#<script(.*?)>(.*?)</script>#is", "", $string);
```

**问题**:
- 使用正则解析 HTML 是不可靠的
- 无法处理嵌套或复杂的 script 标签
- 应该使用 DOM 操作来移除 script 标签

### 3.3 缺少依赖管理
**问题**:
- 没有 `composer.json` 文件
- 不支持现代 PHP 包管理
- 无法通过 Composer 安装和自动加载

### 3.4 硬编码配置
**位置**: `config.inc.php:12`
```php
define("URL_ROOT", "http://lab.gracecode.com/readability/");
```

**问题**:
- 硬编码作者的个人域名
- 配置应该使用环境变量或配置文件

---

## 四、架构问题

### 4.1 缺少现代架构模式
- 没有使用 MVC 或其他设计模式
- 缺少接口和抽象类
- 没有依赖注入
- 缺少单元测试

### 4.2 缺少错误处理
**位置**: `lib/Readability.inc.php:85-87`
```php
} catch (Exception $e) {
    // ...
}
```

**问题**:
- 空的 catch 块，吞掉所有异常
- 没有日志记录
- 用户无法知道发生了什么错误

### 4.3 性能问题
**位置**: `lib/Readability.inc.php:202-210`
```php
for ($i = 0, $len = sizeof($this->parentNodes); $i < $len; $i++) {
```

**问题**:
- O(n²) 时间复杂度的算法
- 可以优化为单次遍历

---

## 五、推荐的现代替代方案

### 5.1 官方推荐：fivefilters/readability.php

**GitHub**: https://github.com/fivefilters/readability.php
**Packagist**: https://packagist.org/packages/fivefilters/readability.php

**特点**:
- ✅ 基于 Mozilla Readability.js（Mozilla Firefox 阅读模式使用的库）
- ✅ 要求 PHP 8.1+ （支持最新 PHP 版本）
- ✅ 完整的 Composer 支持
- ✅ 使用命名空间和现代 PHP 特性
- ✅ 活跃维护（最新版本 v3.3.3，2025年4月26日）
- ✅ 完整的类型声明和严格模式
- ✅ 支持 PHP 8.4 的原生 HTML5 解析器（Lexbor）

**安装**:
```bash
composer require "fivefilters/readability.php:>=3.0"
```

**使用示例**:
```php
<?php
use fivefilters\Readability\Readability;
use fivefilters\Readability\Configuration;

$html = file_get_contents('https://example.com/article');

$readability = new Readability(new Configuration());
$result = $readability->parse($html);

echo $result->getTitle();
echo $result->getContent();
echo $result->getExcerpt();
```

### 5.2 其他替代方案

#### andreskrey/readability.php（已废弃）
- **状态**: 已废弃，作者推荐使用 fivefilters/readability.php
- **最后更新**: 2019年

#### scotteh/php-goose
- **GitHub**: https://github.com/scotteh/php-goose
- **特点**: 更强大的文章提取库，支持图片、视频、元数据提取
- **适用**: 需要更多元数据提取的场景

#### crscheid/php-article-extractor
- **GitHub**: https://github.com/crscheid/php-article-extractor
- **特点**: 简单轻量的文章提取库
- **适用**: 只需要基本文章提取功能

---

## 六、升级建议

### 6.1 短期方案（保持兼容）
如果必须使用现有代码，建议至少：
1. 升级到 PHP 7.4+ （PHP 8.0+ 更佳）
2. 移除 `magic_quotes` 相关代码
3. 添加 HTTPS 支持
4. 修复 SSRF 和 XSS 安全问题
5. 使用 `libxml_use_internal_errors()` 替代 `@` 错误抑制

### 6.2 长期方案（推荐）
**强烈建议迁移到 fivefilters/readability.php**

**迁移步骤**:

1. **安装新库**:
```bash
composer require "fivefilters/readability.php:>=3.0"
```

2. **代码对比**:

**旧代码**:
```php
require 'lib/Readability.inc.php';
$Readability = new Readability($html, $charset);
$Data = $Readability->getContent();
echo $Data['title'];
echo $Data['content'];
```

**新代码**:
```php
use fivefilters\Readability\Readability;
use fivefilters\Readability\Configuration;

$readability = new Readability(new Configuration());
$result = $readability->parse($html);

echo $result->getTitle();
echo $result->getContent();
```

3. **主要区别**:
- 使用命名空间
- 配置对象化
- 更好的错误处理
- 支持更多选项（最大元素数量、字符阈值等）

---

## 七、总结

### 当前代码的主要问题：
1. ❌ PHP 版本过时（10年未更新）
2. ❌ 存在严重安全漏洞（SSRF、XSS）
3. ❌ 使用废弃的 PHP 特性
4. ❌ 缺少现代 PHP 标准（PSR、Composer）
5. ❌ 代码质量和性能问题
6. ❌ 无测试、无文档、无维护

### 推荐行动：
**🎯 立即迁移到 fivefilters/readability.php**

**原因**:
- ✅ 官方维护，基于 Mozilla 标准
- ✅ 支持 PHP 8.1-8.4
- ✅ 更好的性能和安全性
- ✅ 完整的现代 PHP 生态支持
- ✅ 活跃的社区和文档

**迁移成本**: 低（API 相似，大约1-2小时工作量）
**收益**: 安全性、性能、可维护性全面提升

---

## 八、详细对比表

| 特性 | 当前代码 (php-readability) | fivefilters/readability.php |
|------|---------------------------|----------------------------|
| PHP 版本 | PHP 5.x (已停止支持) | PHP 8.1+ (现代) |
| 最后更新 | 2014年 (11年前) | 2025年4月 (活跃) |
| Composer | ❌ 不支持 | ✅ 完整支持 |
| 命名空间 | ❌ 无 | ✅ 有 |
| 类型声明 | ❌ 无 | ✅ 完整 |
| 错误处理 | ❌ 简陋 | ✅ 完善 |
| 单元测试 | ❌ 无 | ✅ 有 |
| 文档 | ❌ 简单 | ✅ 详细 |
| 安全性 | ⚠️ 多处漏洞 | ✅ 现代标准 |
| HTML5 支持 | ❌ 有限 | ✅ 完整 (PHP 8.4+) |
| 社区支持 | ❌ 无 | ✅ 活跃 |

---

## 参考资料
- [fivefilters/readability.php GitHub](https://github.com/fivefilters/readability.php)
- [Mozilla Readability.js](https://github.com/mozilla/readability)
- [PHP 8.4 HTML5 Parser](https://www.php.net/manual/en/class.dom-html5-domparser.php)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
