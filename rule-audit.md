# 自定义分流规则重叠核查

核查日期：2026-12-07

本次更新：2026-12-07

## 范围与判读

本次对照仓库中的 `amauryPROXY.yaml`（19 条自定义域名）和 `amauryDIRECT.yaml`（91 条自定义域名）与配置所引用的外部规则集。下文记录核查摘要中列出的全部重叠项，并将不同策略与相同策略分别列明。域名规则可能按后缀匹配，因此某条外部规则中的子域名也可能被自定义父域名覆盖。

按当时提供的配置顺序，自定义规则排在外部规则集之前；若客户端确实按该配置加载并采用先匹配规则，较早的自定义规则会优先决定策略。配置文件本身不能证明 Shadowrocket 对这些 Mihomo YAML 规则集的解析、加载及实际命中行为，需在客户端验证。

## 可从自定义直连列表移除的候选项

依据本次已核查的后续 `cn` DIRECT 规则，以下三项在外部规则集中已有**同域、同为 DIRECT** 的规则；若该规则集保持启用且确实排在自定义规则之后，可从 `amauryDIRECT.yaml` 移除，行为不变：

```yaml
- '+.tripcdn.com'          # cn 规则集已有同域 DIRECT
- '+.wskwai.com'           # cn 规则集已有同域 DIRECT
- '+.yangcongxueyuan.com'  # cn 规则集已有同域 DIRECT
```

### 暂不建议移除

以下看似有后续 DIRECT 重复，但也与代理规则集重叠；当前策略是代理优先，保留自定义直连项可作为明确例外，避免后续代理规则改变走向：`cloudflareperf.com`、`cloudflare-cn.com`、`cf-ns.com`、`cf-ns.net`、`cf-ns.tech`、`dl.playstation.net`、`dl.playstation.com`、`amd.com`、`oracle.com`。`unity3d.com` 也与 `category-ads-all` DIRECT 重复，但同时与 `geolocation-!cn` PROXY 重叠，故不列为可移除项。

`snssdk.com` 的自定义父域规则只与 `category-ads-all` 中列出的若干子域重叠；这些子域清单并不能证明规则集覆盖整个 `snssdk.com` 域名范围，因此不建议仅凭重复记录删除父域规则。若你只需覆盖那些明确列出的子域，可考虑按实际需要精简为规则集未覆盖的范围。

以上是基于已核查规则内容的清理建议，不会自动修改 YAML。删除前请确认 `cn` 规则集仍启用、仍为 DIRECT，且规则顺序符合当前代理优先配置；外部规则集版本变化可能改变结论。

## 策略不同的重叠

| 自定义规则 | 外部规则集规则 | 自定义策略 | 规则集策略 | 说明 |
|---|---|---|---|---|
| `appsflyersdk.com` | `category-ads-all`：`appsflyersdk.com` | `PROXY` | `DIRECT` | 策略冲突；按上述顺序假设，自定义代理优先。 |
| `today.ai` | `cn`：`today.ai` | `PROXY` | `DIRECT` | 策略冲突；按上述顺序假设，自定义代理优先。 |
| `steamcommunity.com` | `steam`：`steamcommunity.com` | `PROXY` | `DIRECT` | 策略冲突；`geolocation-!cn` 也含同域且为 `PROXY`。 |
| `steampowered.com` | `steam`：`steampowered.com` | `PROXY` | `DIRECT` | 策略冲突；`geolocation-!cn` 也含同域且为 `PROXY`。 |
| `dl.playstation.net` | `playstation`：`playstation.net` | `DIRECT` | `PROXY` | 自定义直连与外部代理规则重叠。 |
| `dl.playstation.com` | `playstation`：`playstation.com` | `DIRECT` | `PROXY` | 自定义直连与外部代理规则重叠。 |
| `dl.playstation.net` | `geolocation-!cn`：`playstation.net` | `DIRECT` | `PROXY` | 子域/后缀匹配重叠。 |
| `dl.playstation.com` | `geolocation-!cn`：`playstation.com` | `DIRECT` | `PROXY` | 子域/后缀匹配重叠。 |
| `cloudflareperf.com`、`cloudflare-cn.com`、`cf-ns.com`、`cf-ns.net`、`cf-ns.tech` | `cloudflare`：同名域名 | `DIRECT` | `PROXY` | 五个域名均有策略冲突；它们也出现在 `cn` 直连集。 |

### 自定义直连与 `geolocation-!cn` 代理集的其他策略冲突

以下自定义域名在该代理集中有对应同域规则，故策略不同：

- `tesla.com`
- `deepl.com`
- `synology.com`
- `asus.com`
- `amd.com`
- `verisign.com`
- `akadns.net`
- `lencr.org`
- `sectigo.com`
- `ocsp-certum.com`
- `msi.com`
- `oracle.com`
- `digicert.com`
- `ubuntu.com`
- `unity3d.com`
- `bluestacks.com`
- `grafana.com`

按配置顺序假设，自定义 `DIRECT` 规则优先；是否应如此取决于用户希望采用的实际分流策略。

## 自定义直连与后续直连规则集的完整重复清单

以下仅列出自定义 `amauryDIRECT.yaml` 与配置中排在其后的 **DIRECT** 规则集之间的重叠。左侧为自定义父域名，右侧列出后续规则集内实际匹配的域名条目；后缀匹配意味着这些后续条目会落入同一自定义直连域名范围。规则集数据版本未随本次上下文提供，清单依据本次已核查结果整理。

### `category-ads-all`（DIRECT）

- `unity3d.com`：`analytics.cloud.unity3d.com`、`cdp.cloud.unity3d.com`、`config.uca.cloud.unity3d.com`、`iads.unity3d.com`、`perf-events.cloud.unity3d.com`、`perf.cloud.unity3d.com`、`prd-lender.cdp.internal.unity3d.com`、`unityads.unity3d.com`。
- `snssdk.com`：`bds.snssdk.com`、`extlog.snssdk.com`、`i.snssdk.com`、`mcs.snssdk.com`、`pangolin-hl.snssdk.com`、`pangolin-lf.snssdk.com`、`pangolin-lq.snssdk.com`、`pangolin.snssdk.com`。

### `cn`（DIRECT）

- `cloudflareperf.com`、`cloudflare-cn.com`、`cf-ns.com`、`cf-ns.net`、`cf-ns.tech`（各自同域匹配）。
- `dl.playstation.net`：`gs2.ww.prod.dl.playstation.net`、`gst.prod.dl.playstation.net`、`sgst.prod.dl.playstation.net`、`vulcan.dl.playstation.net`。
- `tripcdn.com`、`wskwai.com`、`amd.com`、`yangcongxueyuan.com`、`oracle.com`（各自同域匹配）。

### `apple`（DIRECT）

自定义 `akadns.net` 命中：`apple-support.akadns.net`、`apple.com.akadns.net`、`cdn-apple.com.akadns.net`、`courier-push-apple.com.akadns.net`、`icloud.com.akadns.net`、`itunes-apple.com.akadns.net`、`ls-apple.com.akadns.net`、`origin-apple.com.akadns.net`、`push-apple.com.akadns.net`。

### `apple-cn`（DIRECT）

自定义 `akadns.net` 命中：`adcdownload.apple.com.akadns.net`、`bag-cdn.itunes-apple.com.akadns.net`、`cds.apple.com.akadns.net`、`cl1-cdn.origin-apple.com.akadns.net`、`cl2.apple.com.edgekey.net.globalredir.akadns.net`、`cl3-cdn.origin-apple.com.akadns.net`、`cl4-cdn.origin-apple.com.akadns.net`、`cl5-cdn.origin-apple.com.akadns.net`、`clientflow.apple.com.akadns.net`、`configuration.apple.com.akadns.net`、`dd-cdn.origin-apple.com.akadns.net`、`gsp4-cn.ls.apple.com.edgekey.net.globalredir.akadns.net`、`gspe19-2-cn-ssl.ls-apple.com.akadns.net`、`gspe19-cn.ls-apple.com.akadns.net`、`images.apple.com.edgekey.net.globalredir.akadns.net`、`init-p01md-lb.push-apple.com.akadns.net`、`init-p01st-lb.push-apple.com.akadns.net`、`init-s01st-lb.push-apple.com.akadns.net`、`iphone-ld.origin-apple.com.akadns.net`、`is-ssl.mzstatic.com-cn-lb.itunes-apple.com.akadns.net`、`itunes-apple.com.akadns.net`、`mesu-cdn.apple.com.akadns.net`、`mesu-china.apple.com.akadns.net`、`oscdn.origin-apple.com.akadns.net`、`prod-support.apple-support.akadns.net`、`stocks-sparkline-lb.apple.com.akadns.net`、`store.apple.com.edgekey.net.globalredir.akadns.net`、`store.storeimages.apple.com.akadns.net`、`support-china.apple-support.akadns.net`、`swcatalog-cdn.apple.com.akadns.net`、`swdist.apple.com.akadns.net`、`swscan-cdn.apple.com.akadns.net`、`updates-http.cdn-apple.com.akadns.net`、`valid.origin-apple.com.akadns.net`、`weather-data.apple.com.akadns.net`、`www.apple.com.edgekey.net.globalredir.akadns.net`。

### `microsoft`（DIRECT）

自定义 `akadns.net` 命中：`skype-edf.akadns.net`、`skypedata.akadns.net`。

## 策略相同的重复项

### 自定义 `DIRECT` 与 `category-ads-all`（均为直连）

- 自定义 `unity3d.com` 命中：`analytics.cloud.unity3d.com`、`cdp.cloud.unity3d.com`、`config.uca.cloud.unity3d.com`、`iads.unity3d.com`、`perf-events.cloud.unity3d.com`、`perf.cloud.unity3d.com`、`prd-lender.cdp.internal.unity3d.com`、`unityads.unity3d.com`。
- 自定义 `snssdk.com` 命中：`bds.snssdk.com`、`extlog.snssdk.com`、`i.snssdk.com`、`mcs.snssdk.com`、`pangolin-hl.snssdk.com`、`pangolin-lf.snssdk.com`、`pangolin-lq.snssdk.com`、`pangolin.snssdk.com`。

### 自定义 `DIRECT` 与 `cn`（均为直连）

- `cloudflareperf.com`、`cloudflare-cn.com`、`cf-ns.com`、`cf-ns.net`、`cf-ns.tech`。
- `gs2.ww.prod.dl.playstation.net`、`gst.prod.dl.playstation.net`、`sgst.prod.dl.playstation.net`、`vulcan.dl.playstation.net`。
- `tripcdn.com`、`wskwai.com`、`amd.com`、`yangcongxueyuan.com`、`oracle.com`。

### 自定义 `PROXY` 与 `geolocation-!cn`（均为代理）

同域重复：`steamcommunity.com`、`steampowered.com`、`openstreetmap.org`、`cnbeta.com.tw`、`docker.io`。此外：

- 自定义 `skk.moe` 命中规则集子域 `lab.skk.moe`。
- 自定义 `appsflyersdk.com` 命中：`9oju31.launches.appsflyersdk.com`、`roovza-launches.appsflyersdk.com`、`roovza.inapps.appsflyersdk.com`、`roovza.launches.appsflyersdk.com`、`roovza.skadsdk.appsflyersdk.com`、`sgqt0j.launches.appsflyersdk.com`、`xhpjc6-cdn-settings.appsflyersdk.com`、`zftksc.cdn-settings.appsflyersdk.com`、`zftksc.launches.appsflyersdk.com`。

### 自定义 `DIRECT` 与 Apple 相关规则集（均为直连）

自定义 `akadns.net` 命中 `apple` 集中的：

`apple-support.akadns.net`、`apple.com.akadns.net`、`cdn-apple.com.akadns.net`、`courier-push-apple.com.akadns.net`、`icloud.com.akadns.net`、`itunes-apple.com.akadns.net`、`ls-apple.com.akadns.net`、`origin-apple.com.akadns.net`、`push-apple.com.akadns.net`。

同一自定义域名还命中 `apple-cn` 集中的：

`adcdownload.apple.com.akadns.net`、`bag-cdn.itunes-apple.com.akadns.net`、`cds.apple.com.akadns.net`、`cl1-cdn.origin-apple.com.akadns.net`、`cl2.apple.com.edgekey.net.globalredir.akadns.net`、`cl3-cdn.origin-apple.com.akadns.net`、`cl4-cdn.origin-apple.com.akadns.net`、`cl5-cdn.origin-apple.com.akadns.net`、`clientflow.apple.com.akadns.net`、`configuration.apple.com.akadns.net`、`dd-cdn.origin-apple.com.akadns.net`、`gsp4-cn.ls.apple.com.edgekey.net.globalredir.akadns.net`、`gspe19-2-cn-ssl.ls-apple.com.akadns.net`、`gspe19-cn.ls-apple.com.akadns.net`、`images.apple.com.edgekey.net.globalredir.akadns.net`、`init-p01md-lb.push-apple.com.akadns.net`、`init-p01st-lb.push-apple.com.akadns.net`、`init-s01st-lb.push-apple.com.akadns.net`、`iphone-ld.origin-apple.com.akadns.net`、`is-ssl.mzstatic.com-cn-lb.itunes-apple.com.akadns.net`、`itunes-apple.com.akadns.net`、`mesu-cdn.apple.com.akadns.net`、`mesu-china.apple.com.akadns.net`、`oscdn.origin-apple.com.akadns.net`、`prod-support.apple-support.akadns.net`、`stocks-sparkline-lb.apple.com.akadns.net`、`store.apple.com.edgekey.net.globalredir.akadns.net`、`store.storeimages.apple.com.akadns.net`、`support-china.apple-support.akadns.net`、`swcatalog-cdn.apple.com.akadns.net`、`swdist.apple.com.akadns.net`、`swscan-cdn.apple.com.akadns.net`、`updates-http.cdn-apple.com.akadns.net`、`valid.origin-apple.com.akadns.net`、`weather-data.apple.com.akadns.net`、`www.apple.com.edgekey.net.globalredir.akadns.net`。

### 自定义 `DIRECT` 与 `microsoft`（均为直连）

自定义 `akadns.net` 命中：`skype-edf.akadns.net`、`skypedata.akadns.net`。

## 结论与限制

上述完整核查清单来自本次对话中的规则比对结果；当前可见的核查记录未提供所有外部规则集文件的固定版本或下载快照，因此该清单不应被理解为对外部规则集未来版本的永久结论。规则重叠本身不能证明域名有中国节点、国内可访问或下载一定应直连；这些需依据实际节点、网络与下载地址另行验证。Shadowrocket 对 Mihomo YAML 的兼容与实际生效状态也未验证。



