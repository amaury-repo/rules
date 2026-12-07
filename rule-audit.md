# 自定义直连规则最终处理清单

核查日期：2026-12-07  
目标：国内 CDN / 国内直连资源走 `DIRECT`，未归入国内直连的域名走节点 `PROXY`。依据用户提供的规则顺序：自定义 `PROXY` → 自定义 `DIRECT` → 广告集 `DIRECT` → 代理站点集 → 直连站点集（含 `cn`）→ `category-scholar-!cn`、`geolocation-!cn` 的 `PROXY` → IP 规则 → `MATCH,PROXY`。这是按规则集分类得出的策略建议，并非逐个域名做 DNS、CDN 或实际出口测试。

## 从 `amauryDIRECT.yaml` 删除：20 项

```yaml
# 后续 cn DIRECT 已覆盖；删除不改变最终直连
- '+.tripcdn.com'
- '+.wskwai.com'
- '+.yangcongxueyuan.com'
- '+.amd.com'              # cn DIRECT 在 geolocation-!cn PROXY 前
- '+.oracle.com'           # cn DIRECT 在 geolocation-!cn PROXY 前

# 后续 geolocation-!cn 为 PROXY；删除后按目标改走节点
- '+.tesla.com'
- '+.deepl.com'
- '+.synology.com'
- '+.asus.com'
- '+.verisign.com'
- '+.akadns.net'           # Apple/Microsoft 规则集明确列出的子域仍由后续 DIRECT 接管
- '+.lencr.org'
- '+.sectigo.com'
- '+.ocsp-certum.com'
- '+.msi.com'
- '+.digicert.com'
- '+.ubuntu.com'
- '+.unity3d.com'          # category-ads-all 中列出的子域仍先走 DIRECT
- '+.bluestacks.com'
- '+.grafana.com'
```

前 5 项是冗余直连；后 15 项是当前自定义 `DIRECT` 覆盖了后续非中国代理规则，若按“非国内走节点”应删除。`akadns.net` 的 Apple、Apple CN、Microsoft 规则集中列明的子域仍会按其具体规则直连；`unity3d.com` 的广告集子域仍会按广告集直连，其余匹配项再按后续规则处理。

## 保留自定义 `DIRECT`：7 项（覆盖更早的 PROXY）

```yaml
- '+.dl.playstation.net'  # 覆盖前面的 playstation PROXY
- '+.dl.playstation.com'  # 覆盖前面的 playstation PROXY
- '+.cloudflareperf.com'  # 覆盖前面的 cloudflare PROXY
- '+.cloudflare-cn.com'   # 覆盖前面的 cloudflare PROXY
- '+.cf-ns.com'           # 覆盖前面的 cloudflare PROXY
- '+.cf-ns.net'           # 覆盖前面的 cloudflare PROXY
- '+.cf-ns.tech'          # 覆盖前面的 cloudflare PROXY
```

这 7 项若从自定义直连表删除，会先命中前面的代理站点集，后面的 `cn` DIRECT 来不及生效。

## 其余保留为自定义 `DIRECT`：64 项

这些条目在已提供并核对的后续规则中，没有覆盖其完整域名范围的 DIRECT 替代规则，也未列入 `geolocation-!cn` 重叠项；先按当前自定义配置保留直连。清单本身不能证明每个域名实际部署国内 CDN：

`amaury.eu.org`, `utorrent.com`, `open-meteo.com`, `notateslaapp.com`, `rockey-repo.org`, `hostloc.net`, `adanxing.com`, `mmstat.com`, `gepush.com`, `igexin.com`, `umsns.com`, `aiclk.com`, `miaozhen.com`, `1rtb.com`, `kskwai.com`, `aliapp.org`, `kuaishouzt.com`, `synocommunity.com`, `voipraider.com`, `listary.com`, `ati.com`, `effirst.com`, `tanx.com`, `mob.com`, `dutils.com`, `homeplus.net.tw`, `ooklaserver.net`, `cdnst.net`, `webtest.net`, `1panel.top`, `nmketang.com`, `dumanwu.com`, `banmaapp.com`, `hack.chat`, `milkywayidlecn.com`, `netron.app`, `zyooo.com`, `siemens.com`, `rumdash.io`, `lockincomp.com`, `playanypage.com`, `tingyun.com`, `ampaeservices.com`, `pop2me.com`, `globalsign.com`, `shiyifacaisalzc.com`, `kongregate.com`, `play2048.co`, `equateplus.com`, `lancens.com`, `wangmoyu.com`, `toto.im`, `bootcdn.net`, `ymmiyun.com`, `xfztgxt.com`, `mcsmanager.com`, `139ylh.com`, `snssdk.com`, `ubixioe.com`, `tanwuya.com`, `qnapdemo.com`, `aizhantj.com`, `sztbkj.com`, `joyso.ai`

## 汇总

91 项现有自定义直连域名：删除 20 项、保留 71 项（7 项用于压过更早的代理规则，另 64 项维持现有直连意图）。此处只更新处理清单，未修改 `amauryDIRECT.yaml`；如需真正按建议调整，需另行修改该 YAML。
