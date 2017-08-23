# shopify 组件库

参考url：https://help.shopify.com/themes/development/theme-editor/settings-schema#input-setting-types

## 底层

### text

单行输入框

```json
{
  "type": "text",
  "id": "id",
  "label":
  "default":
  "info":
  "placeholder":
}
```



### textarea

多行输入框

```json
{
  "type": "textarea",
  "id":
  "label":
  "default":
  "info":
  "placeholder":
}
```



### image_picker

图片上传处

```json
{
  "type": "image_picker"
  "id":
  "label":
}
```



### radio

🔘🔘

```json
{
  "type": "radio",
  "id":
  "label":
  "options": [
    { "value": , "label": },
	{ "value": , "label": }
  ],
  "default": "[ options[0].value ]"
  "info":
}
```



### select

下拉选项栏

```json
{
  "type": "select",
  "id":
  "label":
  "options": [
    {
    	"group": "value",
  		"value":
  		"label":
	},
	{
        "group":
      	"value":
      	"label":
    }
  ],
  "default": "[ options[0].value ]"
  "info":
}
```



### checkbox

复选框

```json
{
  "type": "checkbox",
  "id":
  "label":
  "default": false,
  "info":
}
```



### range

slidebar

最少 3 steps，最多 101 steps

`default`，`min`，`max`，`step` 是 number，可以是整数或者浮点数

`unit` 单位是最多 3 个字符

```json
{
  "type": "range",
  "id":
  "min": Number,
  "max":
  "step":
  "unit":
  "label":
  "default":
}
```



## 特殊

 ### color

Color picker

```json
{
  "type": "color",
  "id":
  "label"
  "default"
  "info"
}
```



### font

font 下拉选项框

```json
{
  "type": "font"
  "id"
  "label"
  "info"
}
```



### collection

下拉选项框，由 `collection` 的 settings 自动填充

```json
{
  "type": "collection"
  "id"
  "label"
  "info"
}
```



### product

下拉选项框，由 `product` 自动填充

```json
{
  "type": "product"
  "id"
  "label"
  "info"
}
```



### blog

下拉选项框

```json
{
  "type": "blog",
  "id"
  "label"
  "info"
}
```



### page

下拉选项框

```json
{
  "type": "page"
  "id"
  "label"
  "info"
}
```



### link_list

下拉选项框，由menu填充

`default` 可以设置为 `main-menu` 或者 `footer`

```json
{
  "type": "link_list",
  "id"
  "label"
  "info"
}
```



### snippet

下拉选项框，由 snippets 填充

```json
{
  "type": "snippet",
  "id"
  "label"
  "info"
}
```



### url

使用 `url` setting 引用 blogs，articles，collections，pages，products，以及 searches。

会自动进行更新。

```json
{
  "type": "url",
  "id"
  "label"
  "default"
}

eg:
{
  "type": "url",
  "id": "top_product",
  "label": "....."
}
{
  "top_product": "shopify://products/leather-bag"
}
```

```liquid
<a href="{{ settings.top_product }}">View our most popular product</a>
```

以下是一些 shopify url：

```
// Blogs and articles
shopify://blogs/<blog-handle>
shopify://blogs/<blog-handle>/<article-handle>

// Collections
shopify://collections
shopify://collections/all
shopify://collections/<collection-handle>

# Using parameters
shopify://collections/all?foo=bar
shopify://collections/all#foo

// Pages
shopify://pages/<page-handle>

// Products
shopify://products/<product-handle>

// Searches
shopify://search?q=<search>

# Using parameters
shopify://search?q=shoes&type=product%2Carticle%2Cpage

// External URLs
// `http`, `https`, `mailto`, 和 `tel`
http://example.com?foo=bar#qux
https://example.com?foo=bar#qux
mailto:user@example.com?subject=Hello%20worldtel:1234567890
```



### video_url

插入 video

```json
{
  "type": "video_url",
  "id"
  "label"
  "accept": ["youtube", "vimeo"],
  "default": "[默认video url]"
}
```

`accept` 可以是 `youtube` 或者 `vimeo` 或者二者。



### richtext

支持 bold，italic，underline，links，paragraphs

```json
{
  "type": "richtext",
  "id"
  "label"
  "default"
}

eg:
{
   "type": "richtext",
   "id": "column_richtext",
   "label": "Text",
   "default": "<p>Default <em>richtext</em> <a href=\"https://example.com/\">content</a></p>"
}
{
   "column_richtext": "<p>Content for <strong>richtext</strong> <a href=\"https://example.com/\">setting</a></p>"
}
```

```liquid
<div class="rte">{{ settings.column_text }}</div>
```

output:

```html
<div class="rte"><p>Content for <em>richtext</em> <a href="https://example.com/">setting</a></p></div>
```

**支持的内容：**

支持的 HTML tags：p, br, strong, b, em, i, u, span, a

最高层的节点必须包含在 `<p>` 标签内。



### html

自定义的 HTML 代码

```json
{
  "type": "html",
  "id":
  "label"
  "default"
}

eg:
{
   "type": "html",
   "id": "html_area",
   "label": "Custom HTML",
   "default": "<div><p>Some HTML content</p></div>"
}
{
   "html_area": "<h1>A heading</h1><p>A paragraph</p>"
}
```

```liquid
<div class="html-text">{{ settings.html_area }}</div>
```

output:

```html
<div class="html-text"><h1>A heading</h1><p>A paragraph</p></div>
```

`<html>`，`<head>`，`<body>` 会被自动移除



### article

```json
eg:
{
   "type": "article",
   "id": "featured_article",
   "label": "Article to feature on the home page"
}
{
   "featured_article": "news/building-shopify-themes"
}
```

```liquid
{% assign article = articles[settings.featured_article] %}
{% if article %}
  <a href="{{ article.url }}">{{ article.title }}</a>
{% endif %}
```

output

```html
<a href="/news/building-shopify-themes">Building Shopify Themes</a>
```



## Sidebar settings

这些内容不是由商家来配置，可以用这些内容来组织

sidebar settings 的属性定义如下：

```json
{
  "type": "header" / "paragraph", // 必须
  "content": "[文本内容]", // 必须
  "info": "" // 可选
}
```




