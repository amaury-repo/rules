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

## 国内 CDN 状态待核验：64 项

规则顺序能确定它们当前命中自定义 `DIRECT`，但现有规则文件及对话证据不足以证明它们是否有国内 CDN。不能把“当前设为直连”误当成“已确认有国内 CDN”。逐项核实前，不应标为最终直连白名单；按你的目标，确认有国内 CDN/国内可用下载后才保留 `DIRECT`，确认没有则移除自定义 `DIRECT`，由后续规则/最终 `MATCH,PROXY` 走节点：

`amaury.eu.org`, `utorrent.com`, `open-meteo.com`, `notateslaapp.com`, `rockey-repo.org`, `hostloc.net`, `adanxing.com`, `mmstat.com`, `gepush.com`, `igexin.com`, `umsns.com`, `aiclk.com`, `miaozhen.com`, `1rtb.com`, `kskwai.com`, `aliapp.org`, `kuaishouzt.com`, `synocommunity.com`, `voipraider.com`, `listary.com`, `ati.com`, `effirst.com`, `tanx.com`, `mob.com`, `dutils.com`, `homeplus.net.tw`, `ooklaserver.net`, `cdnst.net`, `webtest.net`, `1panel.top`, `nmketang.com`, `dumanwu.com`, `banmaapp.com`, `hack.chat`, `milkywayidlecn.com`, `netron.app`, `zyooo.com`, `siemens.com`, `rumdash.io`, `lockincomp.com`, `playanypage.com`, `tingyun.com`, `ampaeservices.com`, `pop2me.com`, `globalsign.com`, `shiyifacaisalzc.com`, `kongregate.com`, `play2048.co`, `equateplus.com`, `lancens.com`, `wangmoyu.com`, `toto.im`, `bootcdn.net`, `ymmiyun.com`, `xfztgxt.com`, `mcsmanager.com`, `139ylh.com`, `snssdk.com`, `ubixioe.com`, `tanwuya.com`, `qnapdemo.com`, `aizhantj.com`, `sztbkj.com`, `joyso.ai`

## 汇总

91 项当前自定义直连域名：确定可从 DIRECT 移除 20 项；7 项必须保留作更早 PROXY 规则的直连例外；其余 64 项的国内 CDN 状态未知，须逐项核实后决定 DIRECT/PROXY。此处只更新处理清单，未修改 `amauryDIRECT.yaml`。

