### 第一部分 General

- 代码部分

```
[general]

;server_check_url=http://www.google.com/generate_204

;geo_location_checker=http://www.example.com/json/, https://www.example.com/script.js

dns_exclusion_list=*.cmpassport.com, *.jegotrip.com.cn, *.icitymobile.mobi, id6.me

;ssid_suspended_list=LINK_22E174, LINK_22E175

;udp_whitelist=53, 123, 1900, 80-443

;excluded_routes= 192.168.0.0/16, 172.16.0.0/12, 100.64.0.0/10, 10.0.0.0/8

;icmp_auto_reply=true
```

geo_location_checker 中第一个链接🔗是检测网络的服务

第二个链接是一个JS脚本文件,可以有可无,添加后效果如下

<div align=center><img width="500" src="https://tva1.sinaimg.cn/large/00831rSTgy1gdm6kjhtbrj30uz0u0tms.jpg"/></div>

<div align=center><img width="500" src="https://tva1.sinaimg.cn/large/00831rSTgy1gdm7qwu2hfj30uz0u079q.jpg"/></div>