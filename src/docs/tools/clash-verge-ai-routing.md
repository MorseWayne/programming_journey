# 在 Clash Verge Rev 中为 OpenAI、Google（含 Gemini）和微软服务手动选择节点

OpenAI 使用「OpenAI 手动选择」组。Gemini、Google 登录、搜索、Play、Google API 和 YouTube 共用「Google 手动选择」组。在「代理」页为这个组换线后，这些服务的新连接都会使用选定的节点。微软服务使用「微软 手动选择」组，GitHub 继续按原订阅规则分流。每个组独立保存手动选择。需要换线时，在对应组点选另一个节点。本文配置在 Linux 的 Clash Verge Rev 2.5.10、Mihomo 1.19.33 上验证过。

| 服务 | 分流规则 | 在「代理」中选择 |
| --- | --- | --- |
| OpenAI（含 ChatGPT） | `GEOSITE,openai` | OpenAI 手动选择 |
| Gemini（如 `gemini.google.com`、`aicode.googleapis.com`） | `GEOSITE,google-gemini` | Google 手动选择 |
| Google 登录、搜索、Play、API 和静态资源 | `GEOSITE,google` | Google 手动选择 |
| YouTube | `GEOSITE,youtube` | Google 手动选择 |
| 域名含 `google` 或 `youtube` 的连接 | `DOMAIN-KEYWORD,google`、`DOMAIN-KEYWORD,youtube` | Google 手动选择 |
| 微软服务（如微软账号登录和 Bing） | `GEOSITE,microsoft`，排除 `GEOSITE,github` | 微软 手动选择 |

## 哪些节点会出现在组里

脚本在每次加载订阅时按节点名称筛选，同时支持订阅直接列出的节点和 `proxy-providers` 提供的节点。各组都会筛掉套餐提示等非线路条目。

- 「Google 手动选择」在地区上只排除带有中国大陆标记的节点。香港、澳门、台湾和其他地区均可入选，只有线路编号的节点也可以入选。
- 「OpenAI 手动选择」和「微软 手动选择」要求节点名称包含可识别的地区、旗帜或 `ai`，并排除带有中国大陆或香港标记的节点。

| 节点名称示例 | Google | OpenAI 和微软 |
| --- | --- | --- |
| `日本专线 02B`、`台湾专线 01B`、`澳门专线 01` | 加入 | 加入 |
| `香港 AI`、`中国-香港` | 加入 | 排除 |
| `AI解锁专线 B`、`ai-01` | 加入 | 加入 |
| `专线 01` | 加入 | 排除 |
| `CN-AI`、`中国大陆专线`、`套餐到期 AI` | 排除 | 排除 |

地区筛选依据订阅标签。实际出口地区以使用该节点发起的请求为准。

## 安装全局脚本

1. 进入 Clash Verge Rev 的「订阅」，打开「全局扩展脚本」编辑器。默认脚本只有一个返回配置的 `main` 函数，可以直接替换为下方代码。若已有自定义逻辑，保留原脚本，把下方入口改名为 `applyAiGroups`，并在原入口返回最终配置时调用 `return applyAiGroups(config);`。
2. 保存脚本，重新选中当前订阅。出站模式选「规则」，并让需要分流的应用通过系统代理、TUN 或显式配置的 Clash 代理端口访问网络。
3. 在「代理」页展开「OpenAI 手动选择」「Google 手动选择」和「微软 手动选择」，分别点击要使用的节点。没有可恢复的选择时，OpenAI 和 Google 组默认选中 `REJECT`，需先选一条线路才能连接。微软组默认选中 `DIRECT`。从旧版「Gemini 手动选择」升级后，在「Google 手动选择」中重新选一次节点。
4. 需要重启后自动使用时，在设置中启用「开机自启」。桌面登录后，Clash Verge 会按保存的代理设置启动并加载全局脚本。

```js
// OpenAI and Google start at REJECT. Microsoft starts at DIRECT.
function main(config) {
  const notices = "剩[余餘]|流量|到期|重置|套餐|续费|續費|导航|導航|公告|官网|官網|回家页|回家頁|🚫|https?://";
  const blocked = "🇨🇳|🇭🇰|香港|港島|港岛|港九|港服|港区|港區|九龍|九龙|新界|中国大陆|中國大陸|大陆|大陸|内地|內地|回国|回國|北京|上海|广州|廣州|深圳|杭州|hong[ ._-]*kong|china|mainland|shanghai|zhuhai|中国节点|中國節點|(?:^|[^a-z])(?:ai(?:hk|cn)|(?:hk|cn)ai)(?:[^a-z]|$)|(?:^|[^a-z])(?:hk(?:g|t|bn)?|cn|chn)(?:[^a-z]|$)|" + notices;
  const googleBlocked = [
    "🇨🇳|大陆|大陸|内地|內地|回国|回國",
    "北京|上海|广州|廣州|深圳|杭州|珠海|苏州|蘇州|南京|成都|重庆|重慶|武汉|武漢|厦门|廈門|青岛|青島|天津|西安",
    "(?:^|[^a-z])(?:mainland|cn|chn|prc|aicn|cnai|beijing|shanghai|guangzhou|shenzhen|hangzhou|zhuhai)(?:[^a-z]|$)",
    "^[^a-z0-9\u3400-\u9fff]*(?:中国|中國|china)[ ._-]*(?:[0-9]|节点|節點|专线|專線|直连|直連|家宽|家寬|node|server|direct|telecom|unicom|mobile|$)",
    notices
  ].join("|");
  const regionNames = "台湾|台灣|臺灣|澳门|澳門|日本|新加坡|狮城|獅城|美国|美國|韩国|韓國|加拿大|英国|英國|德国|德國|法国|法國|澳大利亚|澳大利亞|澳洲|马来西亚|馬來西亞|菲律宾|菲律賓|印度|印尼|土耳其|俄[罗羅]斯|泰国|泰國|越南|尼日利亚|奈及利亞|巴西|荷兰|荷蘭|瑞士|瑞典|阿根廷|南非|墨西哥|意大利|義大利|西班牙|新西兰|紐西蘭";
  const english = "taiwan|taipei|maca[ou]|japan|tokyo|osaka|singapore|united[ -]states|america|los angeles|seattle|korea|seoul|canada|united kingdom|london|germany|frankfurt|france|paris|australia|malaysia|philippines|indonesia|india|turkey|russia|thailand|vietnam|nigeria|brazil|netherlands|switzerland|sweden|italy|spain|new zealand";
  const codes = "(?:^|[^a-z])(?:tw|twn|mo|jp|jpn|sg|sgp|us|usa|kr|kor|ca|can|uk|gb|de|fr|au|my|ph|id|in|tr|ru|th|vn|ng|br|nl|ch|se|it|es|nz)(?:[^a-z]|$)";
  // Use a Unicode code point range for regional-indicator flag pairs.
  const flags = "[🇦-🇿]{2}";
  const allowed = [flags, regionNames, english, codes, "ai"].join("|");
  const nodes = config.proxies || [];
  const groups = config["proxy-groups"] || [];
  const providers = Object.keys(config["proxy-providers"] || {});
  const taken = new Set(nodes.concat(groups).map(item => item.name));
  function addGroup(name, defaultProxy = "REJECT", include = allowed, exclude = blocked) {
    const accept = include ? new RegExp(include, "iu") : null;
    const deny = new RegExp(exclude, "i");
    const candidates = nodes.filter(node => node.name && (!accept || accept.test(node.name)) &&
      !deny.test(node.name) && !/^(direct|reject|reject-drop|dns|pass)$/i.test(node.type));
    let target = name;
    while (taken.has(target)) target += "·";
    taken.add(target);
    const group = {
      name: target, type: "select", "empty-fallback": defaultProxy,
      proxies: [defaultProxy].concat(candidates.map(node => node.name))
    };
    if (providers.length) {
      group.use = providers;
      if (include) group.filter = "(?i)" + include;
      group["exclude-filter"] = "(?i)" + exclude;
      group["exclude-type"] = "Direct|Reject|RejectDrop|Dns|Pass";
    }
    groups.push(group);
    config["proxy-groups"] = groups;
    return target;
  }
  const openai = addGroup("OpenAI 手动选择");
  const google = addGroup("Google 手动选择", "REJECT", "", googleBlocked);
  const microsoft = addGroup("微软 手动选择", "DIRECT");
  config.rules = [
    "GEOSITE,openai," + openai,
    "GEOSITE,google-gemini," + google,
    "GEOSITE,google," + google,
    "GEOSITE,youtube," + google,
    "DOMAIN-KEYWORD,google," + google,
    "DOMAIN-KEYWORD,youtube," + google,
    "AND,((GEOSITE,microsoft),(NOT,((GEOSITE,github))))," + microsoft,
  ].concat(config.rules || []);
  return config;
}
```

## 验证与排查

- 在「规则」中核对上表中的规则。它们位于脚本生成的列表开头，Google 和 YouTube 的 GeoSite 匹配优先于关键字规则，订阅自带规则在其后。
- 通过 Clash 分别访问 `gemini.google.com`、`accounts.google.com` 和 `www.youtube.com`。在「连接」中查看新连接的策略链，三者都应经过「Google 手动选择」和同一个选定节点。以「连接」显示的实际匹配项为准，例如 YouTube 域名也可能先命中 `GEOSITE,google`。
- 访问 `login.microsoftonline.com` 核对策略链是否经过「微软 手动选择」，再访问 `github.com` 核对其仍按订阅规则分流。
- 切换订阅后，三个组会根据新订阅重建候选列表。若面板显示 `REJECT`，先在该组选择节点。若组内只有 `REJECT`，检查订阅是否有效，以及节点名称能否通过上面的筛选。
- 选好节点后，可在终端通过混合代理端口检查连通性。把下方的 `10808` 改成本机端口。OpenAI 未携带 API 密钥时通常返回 `401`，Gemini 网页入口可达时通常返回 `200`。具体选中了哪个节点，以「连接」里的策略链为准。

```sh
proxy=http://127.0.0.1:10808
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://api.openai.com/v1/models
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://gemini.google.com/app
```

若加载时报找不到 `openai`、`google-gemini`、`google`、`youtube`、`microsoft` 或 `github`，检查当前 GeoSite 数据文件是否包含相应分类。若规则顺序与预期不同，检查该订阅自己的扩展配置或脚本是否又改写了规则。

扩展的执行顺序及策略组字段可查阅 [Clash Verge Rev 扩展文档](https://www.clashverge.dev/guide/extend.html) 和 [Mihomo 策略组文档](https://wiki.metacubex.one/config/proxy-groups/)。
