伪造规则文件是一个 json 文件，由一个根数组包含多个子数组组成，每个子数组就是一条伪造规则，每条规则包含三个元素:

1. 被伪造的域名匹配数组: 规定伪造哪些域名

* 类型: string[]

* 特殊:
  * 该值成员包含星号 (*): 星号用作通配符，会在伪造时匹配任意数量的任意字符
  * 该值成员包含脱字符 (^): 脱字符用作排除符，会在伪造时排除匹配排除符之后的所有字符串
  * 该值成员以脱字符开头 (^): 会在伪造时忽略该匹配 (相当于注释，可用于临时禁用某些匹配)
  * 该值成员以井号开头 (#): 会在全局伪造时忽略该匹配 (即该匹配仅用于浏览器伪造)
  * 该值成员以比索符号开头 ($): 会在浏览器伪造时忽略该匹配 (即该匹配仅用于全局伪造)

* 例如:
  * ["wikipedia.org"]: 仅匹配 wikipedia.org, 不匹配 www.wikipedia.org, zh.wikipedia.org 等
  * ["wikipedia.org","www.wikipedia.org"]: 仅匹配 wikipedia.org 和 www.wikipedia.org，不匹配 zh.wikipedia.org 等
  * ["*wikipedia.org"]: 匹配 wikipedia.org, www.wikipedia.org, zh.wikipedia.org 等，不匹配 wikinews.org, www.wiktionary.org 等
  * ["$\*wik\*.org"]: 匹配 wikipedia.org, www.wikipedia.org, zh.wikipedia.org, wikinews.org, www.wiktionary.org 等，且仅用于全局伪造
  * ["#\*wik\*.org^\*wiki\*edia.org]" 匹配 wikinews.org, www.wiktionary.org, wiki.archlinux.org 等，不匹配 wikipedia.org, www.wikimedia.org 等，且仅用于浏览器伪造

* 注意:
  * 该值不可为空数组
  * 该值成员不可为空字符串
  * 该值成员如有重复/重叠，会在伪造时优先匹配靠上/靠前的规则
  * 如果后两个元素完全相同，建议将域名放在同一个域名匹配数组中

2. 伪造成的 SNI Server Name: 规定将匹配到的域名伪造成什么

* 类型: string?

* 特殊:
  * 该值为空字符串: 会在伪造时被自动替换为不重复的字符串
  * 该值为 null: 会在全局伪造时拔除整个 SNI 拓展标记，在浏览器伪造时与空字符串效果相同

* 例如:
  * "g.cn"
  * ""
  * null

* 注意:
  * 该值除了为空字符串或 null 以外不可重复
  * 该值如无特定要求，建议填写空字符串

3. 域名所对应的可用 ip 或 域名: 规定如何解析匹配到的域名

* 类型: string

* 特殊:
  * 该值为 ipv6: 需用方括号包裹
  * 该值为域名: 会在伪造时被自动解析为 ip
  * 该值为空字符串: 会在伪造时被自动替换为 127.0.0.1

* 例如:
  * "23.215.0.136"
  * "[2001:1af8:4700:a02b:d::340d]"
  * "pixiv.example.com"

> 一条完整的伪造规则示例: `[["*example.com"],"","23.215.0.136"]`

> 设计上伪造规则允许以 Base64 编码、添加注释以及不强制尾随逗号，但为了兼容性考虑建议尽量不要使用这些特性