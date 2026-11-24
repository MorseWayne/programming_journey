# Clash Verge Rev：为 OpenAI 和 Gemini 分别自动选节点

在同一个订阅里，到 OpenAI 最快的节点和到 Gemini 最快的节点可能不同。这里用两个 `url-test` 策略组共享候选节点，分别测各自的服务端点。全局扩展脚本会在加载订阅时重建两个组，适合经常切换订阅的场景。本文配置在 Linux 的 Clash Verge Rev 2.5.10、Mihomo 1.19.33 上验证过。

| 流量匹配 | 策略组 | 探测地址 | 预期 HTTP 状态 |
| --- | --- | --- | --- |
| `GEOSITE,openai`（含 ChatGPT） | OpenAI 自动优选 | `https://api.openai.com/v1/models` | `401`，未提供 API 密钥时的预期响应 |
| `GEOSITE,google-gemini` | Gemini 自动优选 | `https://gemini.google.com/app` | `200`，Gemini 网页入口可达 |

两个组每 300 秒探测一次，切换容差为 30 毫秒，减少小幅延迟波动引起的频繁换线。Mihomo 用 HEAD 请求检查端点。测速反映从节点到该端点的连通性和延迟，账号登录、地区资格和模型调用需用实际业务验证。

## 安装全局脚本

1. 进入 Clash Verge Rev 的「订阅」，打开「全局扩展脚本」编辑器。默认脚本只有一个返回配置的 `main` 函数，可以直接替换为下方代码。若已有自定义逻辑，保留原脚本，把下方入口改名为 `applyAiGroups`，并在原入口返回最终配置时调用 `return applyAiGroups(config);`。
2. 保存脚本，重新选中当前订阅。出站模式选「规则」，并让需要分流的应用通过系统代理、TUN 或显式配置的 Clash 代理端口访问网络。
3. 需要重启后自动使用时，在设置中启用「开机自启」。桌面登录后，Clash Verge 会按保存的代理设置启动并加载全局脚本。

脚本按节点名称中的旗帜、地区名和缩写筛选，排除标记为中国大陆、香港以及流量、到期、公告等提示项。名称无法识别时也会跳过。订阅命名与实际出口可能不同，遇到自定义叫法，可在核对出口后补充脚本中的地区匹配词。

```js
// Global extension: test each service through the current subscription's nodes.
function main(config) {
  const blocked = "🇨🇳|🇭🇰|香港|港島|港岛|港九|港服|港区|港區|九龍|九龙|新界|中国大陆|中國大陸|大陆|大陸|内地|內地|回国|回國|北京|上海|广州|廣州|深圳|杭州|hong[ ._-]*kong|china|(?:^|[^a-z])(?:hk(?:g|t|bn)?|cn|chn)(?:[^a-z]|$)|剩[余餘]|流量|到期|重置|套餐|续费|續費|导航|導航|公告|官网|官網|回家页|回家頁|🚫|https?://";
  const regionNames = "台湾|台灣|臺灣|澳门|澳門|日本|新加坡|狮城|獅城|美国|美國|韩国|韓國|加拿大|英国|英國|德国|德國|法国|法國|澳大利亚|澳大利亞|澳洲|马来西亚|馬來西亞|菲律宾|菲律賓|印度|印尼|土耳其|俄[罗羅]斯|泰国|泰國|越南|尼日利亚|奈及利亞|巴西|荷兰|荷蘭|瑞士|瑞典|阿根廷|南非|墨西哥|意大利|義大利|西班牙|新西兰|紐西蘭";
  const english = "taiwan|taipei|maca[ou]|japan|tokyo|osaka|singapore|united[ -]states|america|los angeles|seattle|korea|seoul|canada|united kingdom|london|germany|frankfurt|france|paris|australia|malaysia|philippines|indonesia|india|turkey|russia|thailand|vietnam|nigeria|brazil|netherlands|switzerland|sweden|italy|spain|new zealand";
  const codes = "(?:^|[^a-z])(?:tw|twn|mo|jp|jpn|sg|sgp|us|usa|kr|kor|ca|can|uk|gb|de|fr|au|my|ph|id|in|tr|ru|th|vn|ng|br|nl|ch|se|it|es|nz)(?:[^a-z]|$)";
  // Use a Unicode code point range for regional-indicator flag pairs.
  const flags = "[🇦-🇿]{2}";
  const allowed = [flags, regionNames, english, codes].join("|");
  const accept = new RegExp(allowed, "iu");
  const deny = new RegExp(blocked, "i");
  const nodes = config.proxies || [];
  const groups = config["proxy-groups"] || [];
  const candidates = nodes.filter(node => node.name && accept.test(node.name) &&
    !deny.test(node.name) && !/^(direct|reject|reject-drop|dns|pass)$/i.test(node.type));
  const providers = Object.keys(config["proxy-providers"] || {});
  const taken = new Set(nodes.concat(groups).map(item => item.name));
  function addGroup(name, url, expectedStatus) {
    if (!candidates.length && !providers.length) return "REJECT";
    let target = name;
    while (taken.has(target)) target += "·";
    taken.add(target);
    const group = {
      name: target, type: "url-test", url: url, "expected-status": expectedStatus,
      interval: 300, tolerance: 30, lazy: false, "empty-fallback": "REJECT"
    };
    if (candidates.length) group.proxies = candidates.map(node => node.name);
    if (providers.length) {
      group.use = providers;
      group.filter = "(?i)" + allowed;
      group["exclude-filter"] = "(?i)" + blocked;
      group["exclude-type"] = "Direct|Reject|RejectDrop|Dns|Pass";
    }
    groups.push(group);
    config["proxy-groups"] = groups;
    return target;
  }
  const openai = addGroup("OpenAI 自动优选", "https://api.openai.com/v1/models", "401");
  const gemini = addGroup("Gemini 自动优选", "https://gemini.google.com/app", "200");
  config.rules = ["GEOSITE,openai," + openai, "GEOSITE,google-gemini," + gemini]
    .concat(config.rules || []);
  return config;
}
```

## 验证与排查

- 在「代理」中查看两个自动优选组，分别检查节点和延迟。两组可能同时选中同一个节点。切换到另一份有效订阅后，组内节点应来自新订阅。
- 在「规则」中确认 `GEOSITE,openai` 和 `GEOSITE,google-gemini` 分别指向对应组，并位于会抢先匹配它们的规则之前。在「连接」中查看实际请求的策略链，可验证应用流量确实经过该组。
- 在终端执行下方命令检查探测地址。把 `10808` 改成本机的混合代理端口。OpenAI 预期返回 `401`，Gemini 预期返回 `200`。

```sh
proxy=http://127.0.0.1:10808
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://api.openai.com/v1/models
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://gemini.google.com/app
```

如果订阅只剩套餐提示，脚本会把两条规则指向 `REJECT`。对于通过 `proxy-providers` 提供节点的订阅，脚本会在组内应用名称过滤，并将空组回退设为 `REJECT`。若加载时报找不到 `openai` 或 `google-gemini`，检查当前 GeoSite 数据文件是否包含这两个分类。若规则顺序与预期不同，检查该订阅自己的扩展配置或脚本是否又改写了规则。

扩展的执行顺序及策略组字段可查阅 [Clash Verge Rev 扩展文档](https://www.clashverge.dev/guide/extend.html) 和 [Mihomo 策略组文档](https://wiki.metacubex.one/config/proxy-groups/)。
