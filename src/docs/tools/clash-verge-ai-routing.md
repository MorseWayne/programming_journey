# 在 Clash Verge Rev 中为 OpenAI、Google（含 Gemini）和微软服务手动选择节点

OpenAI 使用「OpenAI 手动选择」组。Gemini 和 Google 域名库收录的其他服务共用「Gemini 手动选择」组。在「代理」页为这个组换线后，Google 搜索、YouTube 和 Google API 的新连接也会使用选定的节点。微软登录、Office、Azure、OneDrive 和 GitHub 使用独立的「微软 手动选择」组。三个组共享候选列表，可以选同一条线路，也可以分别指定。节点变慢或掉线时，对应组会保留你的选择。需要换线时，在该组点选另一个节点。本文配置在 Linux 的 Clash Verge Rev 2.5.10、Mihomo 1.19.33 上验证过。

| 服务 | 分流规则 | 在「代理」中选择 |
| --- | --- | --- |
| OpenAI（含 ChatGPT） | `GEOSITE,openai` | OpenAI 手动选择 |
| Gemini（如 `daily-cloudcode-pa.googleapis.com`） | `GEOSITE,google-gemini` | Gemini 手动选择 |
| 其他 Google 服务（如 `www.googleapis.com`、`www.google.com`、`www.youtube.com`） | `GEOSITE,google` | Gemini 手动选择 |
| 微软服务（含 GitHub、Bing 和 Windows Update） | `GEOSITE,microsoft` | 微软 手动选择 |

## 哪些节点会出现在组里

脚本在每次加载订阅时按节点名称筛选，同时支持订阅直接列出的节点和 `proxy-providers` 提供的节点。

| 节点名称示例 | 结果 | 原因 |
| --- | --- | --- |
| `日本专线 02B` | 加入三个组 | 命中地区名。脚本也识别旗帜和常见地区缩写 |
| `AI解锁专线 B`、`ai-01` | 加入三个组 | 名称含有 `ai` 即匹配，忽略大小写，允许缺少地区标记 |
| `香港 AI`、`CN-AI`、`套餐到期 AI` | 排除 | 中国大陆、香港和套餐提示等排除项优先 |
| `专线 01` | 排除 | 名称中没有可识别的地区或 `ai` |

地区取自订阅标签。对于只标了 `AI` 的线路，实际出口地区需要另行核实。

## 安装全局脚本

1. 进入 Clash Verge Rev 的「订阅」，打开「全局扩展脚本」编辑器。默认脚本只有一个返回配置的 `main` 函数，可以直接替换为下方代码。若已有自定义逻辑，保留原脚本，把下方入口改名为 `applyAiGroups`，并在原入口返回最终配置时调用 `return applyAiGroups(config);`。
2. 保存脚本，重新选中当前订阅。出站模式选「规则」，并让需要分流的应用通过系统代理、TUN 或显式配置的 Clash 代理端口访问网络。
3. 在「代理」页展开「OpenAI 手动选择」「Gemini 手动选择」和「微软 手动选择」，分别点击要使用的节点。首次使用或没有可恢复的选择时，默认项为 `REJECT`，该组会拒绝连接，直到你选定线路。微软组停在 `REJECT` 时，访问 GitHub 的新连接也会被拒绝。
4. 需要重启后自动使用时，在设置中启用「开机自启」。桌面登录后，Clash Verge 会按保存的代理设置启动并加载全局脚本。

```js
// Separate manual selectors. A new subscription waits for a choice at REJECT.
function main(config) {
  const blocked = "🇨🇳|🇭🇰|香港|港島|港岛|港九|港服|港区|港區|九龍|九龙|新界|中国大陆|中國大陸|大陆|大陸|内地|內地|回国|回國|北京|上海|广州|廣州|深圳|杭州|hong[ ._-]*kong|china|mainland|shanghai|zhuhai|中国节点|中國節點|(?:^|[^a-z])(?:ai(?:hk|cn)|(?:hk|cn)ai)(?:[^a-z]|$)|(?:^|[^a-z])(?:hk(?:g|t|bn)?|cn|chn)(?:[^a-z]|$)|剩[余餘]|流量|到期|重置|套餐|续费|續費|导航|導航|公告|官网|官網|回家页|回家頁|🚫|https?://";
  const regionNames = "台湾|台灣|臺灣|澳门|澳門|日本|新加坡|狮城|獅城|美国|美國|韩国|韓國|加拿大|英国|英國|德国|德國|法国|法國|澳大利亚|澳大利亞|澳洲|马来西亚|馬來西亞|菲律宾|菲律賓|印度|印尼|土耳其|俄[罗羅]斯|泰国|泰國|越南|尼日利亚|奈及利亞|巴西|荷兰|荷蘭|瑞士|瑞典|阿根廷|南非|墨西哥|意大利|義大利|西班牙|新西兰|紐西蘭";
  const english = "taiwan|taipei|maca[ou]|japan|tokyo|osaka|singapore|united[ -]states|america|los angeles|seattle|korea|seoul|canada|united kingdom|london|germany|frankfurt|france|paris|australia|malaysia|philippines|indonesia|india|turkey|russia|thailand|vietnam|nigeria|brazil|netherlands|switzerland|sweden|italy|spain|new zealand";
  const codes = "(?:^|[^a-z])(?:tw|twn|mo|jp|jpn|sg|sgp|us|usa|kr|kor|ca|can|uk|gb|de|fr|au|my|ph|id|in|tr|ru|th|vn|ng|br|nl|ch|se|it|es|nz)(?:[^a-z]|$)";
  // Use a Unicode code point range for regional-indicator flag pairs.
  const flags = "[🇦-🇿]{2}";
  const allowed = [flags, regionNames, english, codes, "ai"].join("|");
  const accept = new RegExp(allowed, "iu");
  const deny = new RegExp(blocked, "i");
  const nodes = config.proxies || [];
  const groups = config["proxy-groups"] || [];
  const candidates = nodes.filter(node => node.name && accept.test(node.name) &&
    !deny.test(node.name) && !/^(direct|reject|reject-drop|dns|pass)$/i.test(node.type));
  const providers = Object.keys(config["proxy-providers"] || {});
  const taken = new Set(nodes.concat(groups).map(item => item.name));
  function addGroup(name) {
    let target = name;
    while (taken.has(target)) target += "·";
    taken.add(target);
    const group = {
      name: target, type: "select", "empty-fallback": "REJECT",
      proxies: ["REJECT"].concat(candidates.map(node => node.name))
    };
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
  const openai = addGroup("OpenAI 手动选择");
  const gemini = addGroup("Gemini 手动选择");
  const microsoft = addGroup("微软 手动选择");
  config.rules = [
    "GEOSITE,openai," + openai,
    "GEOSITE,google-gemini," + gemini,
    "GEOSITE,google," + gemini,
    "GEOSITE,microsoft," + microsoft
  ].concat(config.rules || []);
  return config;
}
```

## 验证与排查

- 在「规则」中按上表顺序核对四条 GeoSite 规则。它们应排在订阅的通用规则（如 `DOMAIN-KEYWORD,google`）之前。
- 核对 Google API 分流时，发起到 `www.googleapis.com:443` 的新连接，在「连接」详情中查看命中规则和策略链。预期命中 `GEOSITE,google`，并经过「Gemini 手动选择」和选定节点。「已关闭连接」中的旧记录保留当时的路由。
- 核对微软分流时，通过 Clash 访问 `login.microsoftonline.com` 或 `github.com`。在「连接」中找到刚发起的请求，应看到 `GEOSITE,microsoft`、「微软 手动选择」和你选定的节点。
- 切换订阅后，三个组会根据新订阅重建候选列表。若面板显示 `REJECT`，先在该组选择节点。若组内只有 `REJECT`，检查订阅是否有效，以及节点名称能否通过上面的筛选。
- 选好节点后，可在终端通过混合代理端口检查连通性。把下方的 `10808` 改成本机端口。OpenAI 未携带 API 密钥时通常返回 `401`，Gemini 网页入口可达时通常返回 `200`。具体选中了哪个节点，以「连接」里的策略链为准。

```sh
proxy=http://127.0.0.1:10808
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://api.openai.com/v1/models
curl --noproxy '' -x "$proxy" -sSI --max-time 15 -o /dev/null -w '%{http_code}\n' https://gemini.google.com/app
```

若加载时报找不到 `openai`、`google-gemini`、`google` 或 `microsoft`，检查当前 GeoSite 数据文件是否包含相应分类。若规则顺序与预期不同，检查该订阅自己的扩展配置或脚本是否又改写了规则。

扩展的执行顺序及策略组字段可查阅 [Clash Verge Rev 扩展文档](https://www.clashverge.dev/guide/extend.html) 和 [Mihomo 策略组文档](https://wiki.metacubex.one/config/proxy-groups/)。
