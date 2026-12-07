# 自定义直连规则处理清单

核查日期：2026-12-07  
依据仓库当前 91 条 `amauryDIRECT.yaml`，按提供的规则顺序判断：`amauryPROXY` → `amauryDIRECT` → `category-ads-all` → 代理站点集 → 直连站点集（含 `cn`）→ `category-scholar-!cn` → `geolocation-!cn` → IP 规则 → `MATCH,PROXY`。本清单只解决可否从自定义直连表去重，不把规则集重叠误当成国内 CDN 的证明。

## 从自定义直连表移除：5 项

以下后续 `DIRECT` 规则已覆盖相同域名，按当前顺序删除自定义项不改变直连结果：

```yaml
- '+.tripcdn.com'          # 后续 cn 规则集已有同域 DIRECT
- '+.wskwai.com'           # 后续 cn 规则集已有同域 DIRECT
- '+.yangcongxueyuan.com'  # 后续 cn 规则集已有同域 DIRECT
- '+.amd.com'              # cn DIRECT 在 geolocation-!cn PROXY 之前
- '+.oracle.com'           # cn DIRECT 在 geolocation-!cn PROXY 之前
```

## 保留：22 项（自定义 DIRECT 用来覆盖后续 PROXY）

```text
`dl.playstation.net`, `dl.playstation.com`, `cloudflareperf.com`, `cloudflare-cn.com`, `cf-ns.com`, `cf-ns.net`, `cf-ns.tech`, `tesla.com`, `deepl.com`, `synology.com`, `asus.com`, `verisign.com`, `akadns.net`, `lencr.org`, `sectigo.com`, `ocsp-certum.com`, `msi.com`, `digicert.com`, `ubuntu.com`, `unity3d.com`, `bluestacks.com`, `grafana.com`
```

PS 下载两域需压过前面的 `playstation` PROXY；五个 Cloudflare 域需压过前面的 `cloudflare` PROXY；其余 15 项会命中后续 `geolocation-!cn` PROXY。删除会使这些匹配流量转为代理。

## 其余保留：64 项（核查到的后续规则中没有完整同域 DIRECT 替代项）

`amaury.eu.org`, `utorrent.com`, `open-meteo.com`, `notateslaapp.com`, `rockey-repo.org`, `hostloc.net`, `adanxing.com`, `mmstat.com`, `gepush.com`, `igexin.com`, `umsns.com`, `aiclk.com`, `miaozhen.com`, `1rtb.com`, `kskwai.com`, `aliapp.org`, `kuaishouzt.com`, `synocommunity.com`, `voipraider.com`, `listary.com`, `ati.com`, `effirst.com`, `tanx.com`, `mob.com`, `dutils.com`, `homeplus.net.tw`, `ooklaserver.net`, `cdnst.net`, `webtest.net`, `1panel.top`, `nmketang.com`, `dumanwu.com`, `banmaapp.com`, `hack.chat`, `milkywayidlecn.com`, `netron.app`, `zyooo.com`, `siemens.com`, `rumdash.io`, `lockincomp.com`, `playanypage.com`, `tingyun.com`, `ampaeservices.com`, `pop2me.com`, `globalsign.com`, `shiyifacaisalzc.com`, `kongregate.com`, `play2048.co`, `equateplus.com`, `lancens.com`, `wangmoyu.com`, `toto.im`, `bootcdn.net`, `ymmiyun.com`, `xfztgxt.com`, `mcsmanager.com`, `139ylh.com`, `snssdk.com`, `ubixioe.com`, `tanwuya.com`, `qnapdemo.com`, `aizhantj.com`, `sztbkj.com`, `joyso.ai`

以上 64 项保留在自定义 DIRECT，可按既定意图直连。仅凭 YAML 中重复或规则顺序，不能证明某域名是否有中国 CDN；本次不据此把它们改判为代理。自定义直连列表去重完成后，实际“有国内 CDN 直连、无国内 CDN 代理”的逐域判断仍须结合各域名的 CDN/节点证据。
