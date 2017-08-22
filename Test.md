# 怎样为shopify部署测试环境？

## 一、利用主题分为已发布和未发布两种类型
我们可以把未发布的主题当成测试环境，测试通过后再上传覆盖掉已发布主题

## 二、掌握theme的基本命令

https://shopify.github.io/themekit/

由上面网址可知：重点在于配置好config.yml

```
development:
  password: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
  theme_id: "unpublished theme_id"
  store: *.myshopify.com
production:
  password: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  theme_id: "published theme_id"
  store: *.myshopify.com
```

我们修改只对指定的unpublished theme_id进行修改，不会影响到已发布的线上主题。

每次运营人员增加商品后修改的仅仅是config目录下settings_data.json文件，当我们增加新功能后同步线上的新商品。可以：
```
theme download config/settings_data.json --env=production
```

最后测试通过发布到线上主题：
```
theme upload --env=production
```

