## Vantage Express
A free version

[Download index](https://downloads.teradata.com/download/database/teradata-express/vmware)
### [For VirtualBox](https://quickstarts.teradata.com/getting.started.vbox.html)
- Default OS user `root` with password `root`
- The default DB user `dbc` with password `dbc`
- The database is configured to autostart with the VM. You can connect to DB immediate after VM up.
- This OVA cannot be loaded into VMWare
- First citizen: for Vantage Express, even for those cloud hosting such as aws, az, gcp, VirtualBox is required as yet-another-layer of Virtualization.
- Minimum hardware requirement  
  - 4 vCPUs and 8GB of RAM, 70GB disk

Download cUrl
```
curl "https://d289lrf5tw1zls.cloudfront.net/database/teradata-express/VantageExpress17.20_Sles12_20220819081111.7z?Expires=1669175424&Signature=EF3u0zt2euhg9i2PL~nigpAH9t~2~63--LI1HxX2fnLE5FPvz~AUvrJsuxz0zrbGiMnMn6Q~e7utYbIuT5tlxYfNOiH4hIpObbzAVdSuh51ZTsxc87hOfc1DIJzWosQLG-KeSQCXsw77zp9rprxvogNDtQ9KrfUfUCsh-mk8xiB27BTUphR0ovYWmIkwrusY2YNsek0JM-JoYpu2WCwyIPH-retJ9fqwTFirxcBwDicthNyKgv5B8-MWLvpL9TM5rYDp81ZJCCgCQxs6fH9~Jpc2aVyzsYxMsMzTrWIB9BGsOp5mNeicAaoc~Vxk~7jig3wXhdoI7fdaT6N2n3DOkg__&Key-Pair-Id=APKAJ3SWQUPWKYVMO2WQ" ^
  -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9" ^
  -H "Accept-Language: en,zh-CN;q=0.9,zh;q=0.8,en-GB;q=0.7,en-US;q=0.6" ^
  -H "Cache-Control: max-age=0" ^
  -H "Connection: keep-alive" ^
  -H "Referer: https://downloads.teradata.com/" ^
  -H "Sec-Fetch-Dest: document" ^
  -H "Sec-Fetch-Mode: navigate" ^
  -H "Sec-Fetch-Site: cross-site" ^
  -H "Sec-Fetch-User: ?1" ^
  -H "Upgrade-Insecure-Requests: 1" ^
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/107.0.0.0 Safari/537.36 Edg/107.0.1418.52" ^
  -H "sec-ch-ua: ^\^"Microsoft Edge^\^";v=^\^"107^\^", ^\^"Chromium^\^";v=^\^"107^\^", ^\^"Not=A?Brand^\^";v=^\^"24^\^"" ^
  -H "sec-ch-ua-mobile: ?0" ^
  -H "sec-ch-ua-platform: ^\^"Windows^\^"" ^
  --compressed
  -o ve.7z
```


