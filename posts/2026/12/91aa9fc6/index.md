# JWT：从签名到应用间传递


很多团队做认证的第一步就错了：接了 JWT 库、生成 token、在每个请求里带上，然后遇到一个问题——这个 token 里到底存了什么？谁改过它？下游服务怎么知道它没被篡改？这些问题的答案都在 JWT 的规范分层和签名机制里，但很多文章只讲三段式结构，跳过了为什么这么设计、以及落地时选什么算法、怎么在服务间传递。这篇从规范讲起，把整条链路走通。

<!--more-->

| 章节 | 回答的问题 | 核心概念 |
|---|---|---|
| **一、JWT 是什么** | token 长什么样？里面存了什么？ | Header / Payload / Signature |
| **二、验证流程** | 服务端怎么确认 token 是真的？ | 签名验证 / 无状态 |
| **三、JWS 与 JWE** | JWT 只有签名一种保护方式吗？ | JWS / JWE / 嵌套与剥离重签 |
| **四、签名算法** | 对称和非对称怎么选？ | HS256 / RS256 / EdDSA |
| **五、应用间传递** | token 在服务之间怎么传？ | Authorization Header / Cookie / JWKS |
| **六、安全要点** | 实际部署有哪些常见的安全问题？ | alg:none / 密钥轮换 / 时效 |

## 一、JWT 是什么

JWT（JSON Web Token）是一个自包含的、带签名的令牌。自包含的意思是用户信息直接写在 token 里，服务端不需要查数据库或存 session 就能知道这是谁。带签名意味着 token 一旦被篡改，任何持有验证密钥的服务都能发现。

它长这样：

```text
eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1c2VyMTIzIn0.signature
```

三个部分用 `.` 分隔，各自独立编码：

| 部分 | 内容 | 说明 |
|---|---|---|
| Header | `{"alg":"RS256","typ":"JWT","kid":"key-2026-01"}` | 声明签名算法和密钥 ID，Base64Url 编码 |
| Payload | `{"sub":"user123","role":"admin","exp":1718000000}` | 实际数据（claims），Base64Url 编码 |
| Signature | 签名 | 用密钥对前两部分签名，防止篡改 |

![JWT 三段式结构解剖图](jwt-anatomy.webp)

Payload 里的 claims 有几个标准字段值得记住：`iss`（签发者）、`sub`（主题，通常是用户 ID）、`aud`（受众，token 给谁用的）、`exp`（过期时间）。这些字段不是随便起的——RFC 7519 定义了它们的语义，验证方应该逐个检查。

### 1.1 两个容易误解的点

第一，Payload 只是 Base64 编码，不是加密。任何人拿到 token 都能解开看内容。可以用命令验证：

```bash
echo 'eyJzdWIiOiJ1c2VyMTIzIn0' | base64 -d
# 输出：{"sub":"user123"}
```

所以 Payload 里只放用户 ID、角色、过期时间这类"公开但需要验证真实性"的数据。密码、手机号、密钥——都不能放。

第二，签名的意义是防篡改，不是保密。服务端用密钥验证签名，客户端改了 Payload 里的任何内容（比如把 `role:user` 改成 `role:admin`），签名就对不上，验证直接失败。但"对不上"的前提是验证方真的去验了——第六章会讲几种让验证形同虚设的攻击。

## 二、验证流程

JWT 的核心好处是无状态——服务端不需要存 session。用户信息直接写在 token 里，签名保证它没被改过。整个流程不需要"查一下这个 token 有没有在服务端登记过"。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: 登录，提交账号密码
    S->>S: 验证身份，用密钥签发 JWT
    S->>C: 返回 token
    Note over C,S: 后续所有请求都带 token
    C->>S: GET /api/data<br/>Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.xxxxx.yyyyy
    S->>S: 验证签名和过期时间
    S->>C: 200 OK（直接从 Payload 读用户身份）
```

这个流程天然适合分布式场景：任何一台服务实例只要有验证密钥或公钥，就能独立验证 token，不需要共享 session 存储或调远程接口。

## 三、JWS 与 JWE：JWT 的两种保护方式

很多人把 JWT 当成一个东西，其实 RFC 7519 定义的 JWT 是一个容器格式——它规定了 claims 的结构和编码方式，但没有规定怎么保护这个容器。实际落地靠两套独立的规范：

| 规范 | 全称 | 做什么 |
|---|---|---|
| RFC 7515 | JWS（JSON Web Signature） | 签名，保证没被改过 |
| RFC 7516 | JWE（JSON Web Encryption） | 加密，保证看不懂 |

你日常见到的 JWT 几乎全部是 JWS——三段式、Payload 明文可见、只有签名保护完整性。JWE 是加密版本，五段式，工程中出现频率低得多。

### 3.1 JWS：只有签名

就是第一章描述的三段式结构。Payload 谁都能读，但没人能改。

核心保证是完整性和来源认证。验证方可以通过签名确认这个 token 确实是持有私钥的一方签发的，且内容没有被改过。

这里有个特别容易混的方向问题：**非对称的加密和签名，密钥用法是相反的**。

| | 加密 | 签名 |
|---|---|---|
| 用谁的密钥 | 接收方的**公钥** | 签发方的**私钥** |
| 谁来解 / 验 | 接收方拿**私钥**解密 | 验证方拿**公钥**验签 |
| 公钥公开意味着 | 谁都能加密一份给接收方 | 谁都能验签，但验不出是谁签的 |

两条路径放在一起看更直观——加密的秘密在接收方手里，签名的秘密在签发方手里：

![非对称加密与签名的密钥方向对比](encryption-vs-signature-keys.webp)

公钥公开，所以「谁都能加密一份给 Bob」；私钥保密，所以「只有 Alice 能签出验得过的签名」。这两条性质的区别，正是 3.6 那个剥离重签攻击的根。

### 3.2 JWE：加密 + 完整性

JWE 比三段式多两段：

```text
Header.EncryptedKey.IV.Ciphertext.Tag
```

| 段 | 内容 |
|---|---|
| Header | 加密算法（`alg` + `enc`），如 `RSA-OAEP` + `A256GCM` |
| EncryptedKey | 用接收方公钥加密的内容加密密钥（CEK） |
| IV | 初始化向量 |
| Ciphertext | 加密后的 Payload |
| Tag | 认证标签（AEAD 算法的完整性校验） |

JWE 不产生签名。`Tag` 是 AEAD 算法自带的认证标签，它保证密文没被改过，但绑定的是接收方的密钥，并不能告诉你这份内容是谁签发的。这个区别在 3.3 和 3.6 会变得关键。

JWE 用密钥封装：随机生成一个对称密钥（CEK），用它加密 Payload；再用接收方的公钥把 CEK 加密。接收方先用私钥解出 CEK，再用 CEK 解 Payload。这样 Payload 可以很大，但公钥运算只处理一个短密钥，效率可控。

整条链路走一遍是这样的：

![JWE 密钥封装流程：发送方用 CEK 加密 Payload、用接收方公钥封装 CEK，接收方用私钥解出 CEK 后解密并验 Tag](jwe-key-wrapping-flow.webp)

### 3.3 为什么单独的 JWE 不能确认发送者

公钥是公开的——通常就挂在 `/.well-known/jwks.json` 上，任何人随时能拉。

于是有件事会发生：**任何人都能用你的公钥，造一份格式完全合法的 JWE 发给你。**

```mermaid
flowchart TB
    M["攻击者只拿到了 Bob 的公钥"] --> C["构造任意内容<br/>用 Bob 的公钥加密"]
    C --> J["一个格式完全合法的 JWE"]
    J --> B["Bob 用私钥解开<br/>数据完整，没有格式错误"]
    B --> Q["但「这条指令是谁发的」<br/>答不上来"]
```

假设你的接口接受加密的指令。攻击者手上有你的公钥，他构造一段：

```json
{"userId": 1001, "role": "admin"}
```

用你的公钥加密，包装成 JWE 发过来。你的服务端用私钥解开——**解得开，而且数据完全符合预期**。问题在于你无法区分这条指令来自受信任的合作方，还是来自任何一个拿到你公钥的人。

`Tag` 在这里帮不上忙。AEAD 的认证标签绑定的是**接收方**的密钥，它保证的是「这份密文在传输途中没被改过」；至于密文是谁写给你的，公钥加密这件事本身没留下任何记录。

具体到风险有三条：

| 风险 | 机制 | 后果 |
|---|---|---|
| 身份冒充 | 公钥公开，谁都能加密一份给你 | 服务端把攻击者的请求当成可信合作方的请求 |
| 无法追责 | 密文里没有发送方的签名，第三方无从验证它出自谁 | 纠纷时没法向第三方证明「这条指令确实是对方发的」 |
| 解密开销成为攻击面 | 服务端必须先做一次非对称私钥运算才能解出内容，而这时还不知道发送者是谁 | 攻击者可用公钥批量构造垃圾 JWE，消耗服务端解密算力 |

第三条常被忽略：`Tag` 确实明文放在五段式的最后一段，但要验证它得先解出 CEK、跑完 AEAD，也就是**认证发生在解密之后**。任何能连到这个接口的客户端，都能白让服务端做一次 RSA 私钥运算（或 ECDH 标量乘）。

结论很直接：**JWE 单独使用时，发送者身份必须由外层保证**——HTTPS 会话、登录态、mTLS 证书，这些都先于 JWE 建立。所以「前端把密码加密后传给后端」这种用法是成立的：加密只是传输层的一道保险，身份由 HTTPS 和登录态负责。

一旦业务要求「确认这条指令确实是他发的」，单独的 JWE 就不够了，必须叠上签名——这就是 3.5 的 Nested JWT。

### 3.4 什么时候用 JWE

绝大多数场景 JWS 就够了——Payload 里只有用户 ID 和角色，可读性不是问题。需要 JWE 的情况：

- Payload 含 PII（身份证号、手机号），合规要求中间方不能读到
- token 中携带密钥或凭据，内容本身就是秘密
- 金融 / 医疗行业的端到端加密要求

这三条都是**机密性**的需求。发送者身份是另一回事——按 3.3 的分析，两者要同时成立就得用 3.5 的嵌套结构。

### 3.5 Nested JWT：把一个 JWT 塞进另一个

JWS 和 JWE 不是互斥的。RFC 7519 给 Nested JWT 的定义是「嵌套使用签名和/或加密的 JWT」——一个 JWT 被当成外层 JWS 或 JWE 的载荷。

标准做法是**先签后密**：先把 Claims Set 签成 JWS，再把这个 JWS 整体当明文，用接收方的公钥加密成 JWE。

```mermaid
flowchart TB
    P["Claims 明文"] --> S["内层 JWS<br/>用发送方私钥签名"]
    S --> E["外层 JWE<br/>用接收方公钥加密"]
    E --> T["发出去的五段式 token"]
```

一层套一层，两个保证同时拿到：内层签名管「没被改过、确实是他签的」，外层加密管「除了你我没人看得懂」。

外层 JWT 的 JOSE Header 必须带上 `"cty": "JWT"`。RFC 7519 §5.2 对嵌套场景用的词是 MUST——「this Header Parameter MUST be present; in this case, the value MUST be "JWT"」。它的作用是告诉解析器：解出来的不是一个普通 JSON 对象，而是另一个完整的 JWT 字符串，需要继续往里解析。

RFC 8725 §3.11 还补了一条容易被忽略的：嵌套时**内层** JWT 也要用 `typ` 显式声明自己的类型，否则外层和内层可能被当成同一种东西处理。

### 3.6 顺序为什么不能反：剥离重签攻击

把顺序反过来——先加密再签名——会引入一个真实可利用的漏洞。这类攻击通常叫**剥离重签**（strip-and-re-sign）。

设 Alice 要给 Bob 发一条机密指令，而 Bob 同时信任 Mallory 的公钥。

```mermaid
sequenceDiagram
    participant A as Alice
    participant M as Mallory
    participant B as Bob
    A->>B: 外层签名，内层是密文 C
    M->>B: 剥掉签名，重签密文 C
    B->>B: 验签通过，归因给 Mallory
```

关键在「先密后签」的结构里，**内层密文 C 是明文可见的**——它就躺在外层 JWS 的载荷里，Base64URL 一解就是完整的密文块。攻击者根本不需要解密它。完整过程是：

1. Alice 正常发送。内层 JWE 用 Bob 的公钥加密 Claims（内层不含任何签名），外层 JWS 是 Alice 对密文 C 的签名。
2. Mallory 截获，把外层的 Header 和签名剥掉，抽出完整的内层密文 C。
3. Mallory 用自己的私钥对**同一个 C** 重新签名，构造新的外层 JWT 发给 Bob。
4. Bob 验外层签名——用的是 Mallory 的公钥，验证通过。他以为这是 Mallory 发来的请求。
5. Bob 用自己的私钥解密 C，拿到 Alice 的原始指令。

第 5 步是致命的：内层密文里只有「用 Bob 公钥加密的数据」，**没有任何能证明这份指令出自 Alice 的东西**。Bob 只能把 Alice 的指令归到 Mallory 名下——一份支付指令、一张订单凭证、一条授权，在账面上都成了 Mallory 提交的。

整个过程 Mallory 没破解任何加密算法，也没拿到任何私钥。她只是换了个签名。

RFC 7519 §11.2 从防守方角度描述了同一个问题：「attacks in which the signature is stripped, leaving just an encrypted message」——签名被剥掉，只剩一个加密消息。

### 3.7 先签后密为什么能挡住

同样的攻击放在正确顺序上就失效了。

**签名剥不掉。** 内层 JWS 的签名被锁在外层密文里。Mallory 剥掉外层 JWE，手里只剩一堆解不开的字节，看不见里面的签名，更改不了。

**身份绑定在密文内部。** 即使 Mallory 把整个外层 JWE 原封不动转给 Bob，Bob 解密后看到的内层 JWS 依然是 Alice 的私钥签的——用 Alice 的公钥验签，原始发送者一眼可辨。

反过来还有两点顺带的好处：签名覆盖的是明文 Claims 而不是密文，很多法域不认「对密文的签名」，RFC 7519 §11.2 专门提了这件事；而把签名锁进密文里，中间人（网关、代理）即便能拿到外层 token 也看不出是谁签的。

OIDC Core §16.14 把这条写成了硬性要求：签名和加密同时需要时，必须先签明文 Claims，再加密这个 JWS。

### 3.8 验证方也不能只验外层

上面的攻击能成立，前提是验证方只验外层签名。规范对此有明确要求。

RFC 8725 §3.3：Nested JWT 的**内外两层加密操作都必须验证**，任何一层验不过，整个 token 就得拒掉。

RFC 8725 §2.3 点出了实际的坑：「一些库在解密 JWE 拿到内层 JWS 后，并不总是验证内部签名」。选库时要确认它默认会验内层——不少库的 `decrypt` 只负责解密，验签得自己另调一次 API，忘了这一步就是一条完整的绕过路径。

如果业务上确实只能采用「先密后签」（比如需要让中间网关在不解密内容的前提下验证外层签名），规范给出的解法是在加密前的明文里显式写入身份绑定：强制带上 `iss` 和 `aud`，解密后严格校验内层 `iss` 与外层签名者的身份完全一致。两层不一致直接拒掉。

### 3.9 三类典型用法

| 场景 | 做法 | 要点 |
|---|---|---|
| 机密性 + 不可否认性 | 先签后密，内层 JWS + 外层 JWE | 最常见；接收方先解密，再验内层签名 |
| 多跳代理与权限委派 | 网关把原 token 整体包进新的外层 JWT，补上自己的签名、时间戳和路由上下文 | 原 token 一个字节都不改；外层带 `cty: "JWT"` |
| 多方联合背书 | A 签内层，B 校验无误后签外层，下游逐层验证签名链 | 每层一把独立密钥；内层要有 `typ` |

代价也很实在。嵌套让 token 明显膨胀（Base64URL 套 Base64URL），加解密各多一次。RFC 7519 附录 A.2 专门演示了这个结构。实践中只在跨安全边界传递高敏感数据时才用，在高频的内部 API 调用上套嵌套，是拿延迟换安全。

## 四、签名算法：信任模型的分岔口

签名算法的选择不只是安全等级的差别，更决定了谁能签发 token——这是信任模型的分岔口。

### 4.1 对称：HS256

签发方和验证方共享同一个密钥。签名和验证都是用同一个秘密做 HMAC。

优点是实现简单，速度极快，token 最小。

致命缺点是所有能验签的服务都有能力签发——因为它拿到了密钥。任何一个服务被攻破，攻击者就能伪造任意用户的 token。密钥分发也麻烦：N 个服务要共享同一个秘密，泄露面随服务数量线性增长。

适用场景是单体应用，签发和验证在同一进程，没有密钥分发问题。

### 4.2 非对称：RS256 / ES256 / EdDSA

私钥签发、公钥验证。验证方只持有公钥，数学上不可能用它生成有效签名。

![对称签名与非对称签名的信任模型对比](signing-trust-model.webp)

| 算法 | 密钥 | 签名速度 | token 大小 | 备注 |
|---|---|---|---|---|
| RS256 | RSA 2048+ 位 | 慢 | 较大 | 兼容性最好，生态最成熟 |
| PS256 | RSA 2048+ 位 | 慢 | 较大 | RSA-PSS 填充，比 PKCS1v15 更安全 |
| ES256 | EC P-256 | 快 | 小 | 签名短，但随机数 k 重复会导致私钥泄露 |
| EdDSA | Ed25519 | 极快 | 小 | 确定性签名，不需要随机数，新项目首选 |

ES256 的随机数问题值得单独说：每次签名需要一个随机数 k，如果 k 重复或可预测，攻击者可以从两个签名反推出私钥。实现库必须用 RFC 6979 确定性 k——选库时确认这一点。

EdDSA（Ed25519）在几个维度上都占优：签名和验证速度快，密钥短，而且是确定性签名——不存在随机数风险。唯一的门槛是部分 JOSE 库还没支持。

### 4.3 选型决策

```mermaid
flowchart TB
    A["多个服务需要验签？"] -->|"否（单体）"| B["HS256<br/>简单高效，密钥不出进程"]
    A -->|"是"| C["资源受限？<br/>移动端 / IoT"]
    C -->|"是"| D["ES256 或 EdDSA<br/>token 小，验签快"]
    C -->|"否"| E["库支持 EdDSA？"]
    E -->|"是"| F["EdDSA<br/>首选"]
    E -->|"否"| G["RS256 或 PS256<br/>兼容性最好"]
```

一句话总结：多服务场景一律选非对称。只有单体应用、密钥不需要离开进程时，HS256 才是合理选择。

## 五、应用间传递

token 的传递方式和架构模式有关。这一章按浏览器到网关再到微服务的链路讲。

### 5.1 标准方式：Authorization Header

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.xxxxx.yyyyy
```

这是 RFC 6750 定义的 Bearer 方案，适用于所有 HTTP API 调用。浏览器场景下前端通常把 token 存在内存或 `localStorage`，每次请求手动带上；非浏览器场景（服务间调用）直接在 HTTP client 里设置。

### 5.2 浏览器场景：HttpOnly Cookie

把 token 放在 `HttpOnly` 的 Cookie 里，浏览器自动携带，JS 读不到：

```http
Set-Cookie: token=eyJhbGci...; HttpOnly; Secure; SameSite=Strict; Max-Age=900
```

比 `localStorage` 更安全——能防 XSS 偷 token。但要配好 CSRF 防护：`SameSite=Strict` 或 `Lax` 阻止跨站请求自动携带 Cookie，对于 `Lax` 仍放行的顶层 GET 请求，敏感操作应该再加 CSRF token。

### 5.3 不该用的方式：URL 参数

```text
https://api.example.com/callback?token=eyJhbGci...
```

URL 会进浏览器历史、代理日志、Referer 头。只在两种场景可以接受：OAuth2 回调（授权码换 token 之后返回给前端）和邮件验证链接（点一次就失效）。日常 API 不要用。

### 5.4 微服务间传递

微服务间传递 token 有两种模式，经常混合使用：

**透传用户 token。** 网关验证用户的 JWT 后，原样转发给下游服务。下游服务独立验签（不需要信任网关的判断）。这要求所有下游服务都能拿到签发方的公钥——JWKS 就是为此设计的。

**服务间身份 token。** 服务 A 调用服务 B 时，用 OAuth2 `client_credentials` 方式向授权服务器申请一个代表服务 A 自身的 token。和用户无关，纯粹是机器对机器的身份认证。

完整的链路：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant GW as 网关
    participant IdP as 认证中心
    participant S as 下游服务
    C->>IdP: 登录，获取用户 token
    C->>GW: 请求 + 用户 token
    GW->>GW: 拉 IdP 的 JWKS 公钥，验签
    GW->>S: 转发请求 + 原始用户 token
    S->>S: 独立拉 JWKS 验签，不信任网关
```

### 5.5 JWKS：公钥怎么分发

非对称签名的验证方需要签发方的公钥。JWKS（JSON Web Key Set）是一个 HTTP 端点，签发方在固定路径暴露公钥集合：

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "key-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "（Base64Url 编码的模数）",
      "e": "AQAB"
    }
  ]
}
```

验证流程：

1. 拿到 JWT，解析 Header 里的 `kid`（密钥 ID）
2. 去 JWKS 端点拉公钥集合（缓存 5–15 分钟）
3. 用 `kid` 匹配到对应的公钥
4. 用该公钥验证签名

`kid` 的存在让密钥轮换不停机：把新 key 加进 JWKS，新 token 用新 `kid` 签；等旧 token 全部过期后，从 JWKS 里删掉旧 key。验证方只要缓存了 JWKS，新旧 token 都能验。

缓存未命中时要刷新一次——新 token 用了新 `kid`，本地缓存里没有，应该主动拉一次 JWKS 再匹配。只拉一次然后长期缓存的话，轮换后新 token 会全部 401。

这里有个没说出口的前提：**你得先相信这个端点确实是签发方的**。端点走 HTTPS，而 HTTPS 的服务端身份认证靠的是另一套机制——[X.509 证书与信任链](/posts/2026/12/5984781b/) 讲的就是那一套。所谓「JWT 无状态」，省掉的只是服务端查 session 这一步，信任本身的传递并没有省掉。

## 六、安全要点：常见的安全问题和防御

这一章把实际部署中高频出现的安全问题列出来。每一条都对应一个可以预防的攻击。

| 坑 | 后果 | 防御 |
|---|---|---|
| HS256 密钥用了短字符串 | 暴力破解几小时就出来 | 32 字节以上 CSPRNG 随机值 |
| 验签时信任 token 里声明的 `alg` | `alg:none` 攻击——签名直接跳过验证 | 白名单只允许预期的算法，拒绝 `none` |
| HS256 和 RS256 混用同一个 `kid` | 算法混淆攻击——公钥被当 HMAC 密钥 | 每个 `kid` 绑定固定的算法 |
| ES256 随机数 k 重复 | 私钥被直接算出 | 用 RFC 6979 确定性 k |
| token 时效太长或没有 `exp` | 泄露后无法过期 | 15 分钟以内，配 refresh token |
| Payload 放了敏感信息 | 任何人 Base64 解开就能看 | 只放 ID、角色、时间戳 |
| JWKS 缓存不处理新 `kid` | 轮换后新 token 全部 401 | 缓存 miss 时强制刷新一次 |
| 密钥轮换直接删旧 key | 在途 token 全部失效 | 先加新 key，等旧 token 过期，再删旧 key |

### 6.1 `alg:none` 攻击

JWT 规范定义了一个 `none` 算法——表示没有签名。这在调试时有用，但上线后必须拒绝。如果验证代码写的是从 token 的 Header 里读 `alg`，然后用对应算法验证，攻击者只需要把 Header 改成 `{"alg":"none"}` 并删掉签名，就能伪造任何 Payload。

防御方式：验证代码里写死允许的算法列表，比如只允许 `RS256`，而不是从 token 里读。

### 6.2 JWT 无法主动撤销

JWT 签发之后，在过期之前一直是有效的——服务端没有地方记录"这个 token 已被撤销"。如果用户修改了密码或被踢出登录，旧的 token 仍然有效。

解决方案有三种，各有代价：

| 方案 | 做法 | 代价 |
|---|---|---|
| 短时效 + refresh token | Access token 15 分钟，refresh token 7 天且服务端可撤销 | 需要维护 refresh token 存储 |
| 黑名单 | 被撤销的 token 加进 Redis 黑名单 | 每次验签多一次查询，回到半有状态 |
| 版本号 | 用户记录里存一个 token 版本号，签发时写进 Payload，验证时比对 | 每次验签要查用户表 |

没有完美方案。工程实践中最常见的折中是短时效加 refresh token：接受 access token 在 15 分钟窗口内无法撤销，但把 refresh token 的撤销能力做到服务端。

> **一句话总结**：JWT 签了名就保证没被改过，加了密就保证没人能看；算法选择决定了谁能签发，JWKS 解决了公钥怎么分发，剩下的坑都在于验证方是不是真的验了。

如果只能带走三句话：

1. **Payload 是 Base64 不是加密。** 只放 ID 和角色，密码和手机号不能放进去。
2. **多服务场景一律选非对称签名。** 公钥分发比共享密钥安全得多，验证方不可能反过来伪造 token。
3. **验证时锁死算法白名单。** `alg:none` 攻击的全部前提是验证方信任 token 里声明的算法。

## 参考资料

- [RFC 7519 - JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)
- [RFC 7515 - JSON Web Signature (JWS)](https://tools.ietf.org/html/rfc7515)
- [RFC 7516 - JSON Web Encryption (JWE)](https://tools.ietf.org/html/rfc7516)
- [RFC 8725 - JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 7517 - JSON Web Key (JWK)](https://tools.ietf.org/html/rfc7517)
- [RFC 6750 - The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://tools.ietf.org/html/rfc6750)
- [RFC 6979 - Deterministic Usage of the Digital Signature Algorithm (DSA) and Elliptic Curve Digital Signature Algorithm (ECDSA)](https://tools.ietf.org/html/rfc6979)
- [OpenID Connect Core 1.0 §16.14 - Signing and Encryption Order](https://openid.net/specs/openid-connect-core-1_0.html#SigningAndEncryptionOrder)

