# my-mihomo-rules

个人 Mihomo (Clash Meta) 代理规则集，通过 rule-provider 远程引用。

## 文件说明

| 文件 | 用途 |
|------|------|
| direct.txt | 强制直连域名 |
| proxy.txt | 强制代理域名 |
| ai.txt | AI 相关域名 |
| reject.txt | 拦截域名 |
| game.txt | 游戏相关域名 |

## 规则格式

- `behavior: domain` + `format: text`
- 每行一条域名，支持 `+.domain.com`（匹配域名本身及所有子域名）

## 引用方式

在 Mihomo 配置中添加：

```yaml
rule-anchor:
  domain-text: &domain-text {type: http, interval: 3600, behavior: domain, format: text}

rule-providers:
  my_direct:
    <<: *domain-text
    url: "https://raw.githubusercontent.com/BakerSean168/my-mihomo-rules/main/direct.txt"
    path: ./ruleset/my_direct.txt

  my_proxy:
    <<: *domain-text
    url: "https://raw.githubusercontent.com/BakerSean168/my-mihomo-rules/main/proxy.txt"
    path: ./ruleset/my_proxy.txt

  my_ai:
    <<: *domain-text
    url: "https://raw.githubusercontent.com/BakerSean168/my-mihomo-rules/main/ai.txt"
    path: ./ruleset/my_ai.txt

  my_reject:
    <<: *domain-text
    url: "https://raw.githubusercontent.com/BakerSean168/my-mihomo-rules/main/reject.txt"
    path: ./ruleset/my_reject.txt

  my_game:
    <<: *domain-text
    url: "https://raw.githubusercontent.com/BakerSean168/my-mihomo-rules/main/game.txt"
    path: ./ruleset/my_game.txt

rules:
  - RULE-SET,private_domain,DIRECT
  - RULE-SET,my_direct,DIRECT
  - RULE-SET,my_ai,🤖 ChatGPT
  - RULE-SET,my_proxy,🚀 默认代理
  - RULE-SET,my_reject,🛑 拦截
  - RULE-SET,my_game,🎮 游戏
  # ... 其他第三方规则 ...
  - MATCH,🐟 漏网之鱼
```

## 更新规则

只需编辑对应的 .txt 文件并 push 到 GitHub，客户端更新规则集或等待 interval 自动刷新即可生效，无需修改主配置。
