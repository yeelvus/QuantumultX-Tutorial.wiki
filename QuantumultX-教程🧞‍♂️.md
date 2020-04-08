Welcome to the QuantumultX-Tutorial wiki!

# 思维导图-预览链接🔗

- 预览链接 

  https://github.com/WyattIsaac/QuantumultX-Tutorial/blob/master/Quantumult%20X-思维导图.mindnode/QuickLook/Preview.jpg

# sugar官方教程

- 有助于理解一些问题

  https://manual.nssurge.com/rule.html

## 组成

每个规则由3部分组成：规则类型，流量匹配器（FINAL规则除外）和代理策略：TYPE，VALUE，POLICY示例：DOMAIN-SUFFIX，apple.com，DIRECT IP-CIDR，192.168.0.0 / 16，代理A

Surge支持6种不同类型的规则：DOMAIN，DOMAIN-SUFFIX，DOMAIN-KEYWORD，GEOIP，IP-CIDR或FINAL。代理策略必须以一种策略名称命名，包括“代理”，“策略组”，“直接”或“拒绝”。规则必须以FINAL规则结尾以定义默认行为。

例：
```
[Rule]
DOMAIN-SUFFIX,company.com,ProxyA
DOMAIN-KEYWORD,google,DIRECT
GEOIP,US,DIRECT
IP-CIDR,192.168.0.0/16,DIRECT
FINAL,ProxyB

```

DOMAIN，DOMAIN-SUFFIX和DOMAIN-KEYWORD是基于域的规则。IP-CIDR和GEOIP是基于IP的规则。

## 基于域的规则

有3种基于域的规则类型。

### 域

`
DOMAIN,www.apple.com,Proxy
`

如果请求的域完全匹配，则规则匹配。

### 域后缀

`
DOMAIN-SUFFIX,apple.com,Proxy
`

如果请求的域匹配后缀，则规则匹配。例如： 'google.com'匹配'www.google.com'， 'mail.google.com'和'google.com'，但并没有匹配'content-google.com'。

### 域关键字

`
DOMAIN-KEYWORD,google,Proxy
`

如果请求的域包含关键字，则规则匹配。
