# OpenAI / Codex 接码验证排障指南｜`We couldn't verify your phone number` 怎么办？

注册 OpenAI 或激活 Codex 时反复弹出 **`We couldn't verify your phone number`**？试了一堆免费接码网站还是收不到短信，甚至越试越锁？

这个仓库整理了触发报错的 **4 个高频根因、一次通过的标准 4 步排障流程**，以及后续账号安全习惯和 **ChatGPT Pro 5x / 20x / 50x Codex 额度对比速查**。

> **免登录快速排查**：[英文报错诊断台 & 省钱算账器](https://www.acyg.cc/tools/?utm_source=github_codex_fix&utm_medium=github) ｜ [Codex 接码与点数专区](https://www.acyg.cc/codex/?utm_source=github_codex_fix&utm_medium=github)

---

## 一、触发报错的 4 个高频原因

1. **用了 VoIP 虚拟号或公开免费接码号**：如 Google Voice、TextNow 或网上随便搜的免费接码号，OpenAI 后端会直接拒绝下发验证码。
2. **出口 IP 纯净度太差**：节点被多人共享或风险分过高时，号码还没真正校验就会被风控拦截，统一抛出 `verify failed`。
3. **短时间高频重试触发冷却**：同一账号 10 分钟内连续多次点击 `Send code`，会被服务端频控锁定。
4. **美国号码格式填错**：粘贴号码时重复带上了 `+1` 区号，或者夹带了空格、连字符、括号，导致前端/后端校验直接失败。

---

## 二、一次通过的 4 步标准排障清单

- [ ] **第 1 步：隔离网络与浏览器环境**  
  切换到低共享、干净的美国或海外节点，关闭可能泄露真实地区的浏览器扩展，新建**无痕窗口**打开验证页面。
- [ ] **第 2 步：频控冷却后再试**  
  如果刚刚已经连续报错好几次，**先静置等待 15–30 分钟**，让服务端冷却计时器重置，别硬点 `Send code`。
- [ ] **第 3 步：使用专享一次性美国号码**  
  避开公开免费接码池，准备专享美国实体段号码完成短信验证（参考：自助美国接码卡密 ¥9.90 / 次）。
- [ ] **第 4 步：核对纯数字格式填写**  
  区号下拉选定 `+1`，输入框仅粘贴**纯数字号码**（去掉 `+1`、空格和 `-`），点击发送后一般 10–40 秒内收到验证码。

---

## 三、验证通过后的 2FA 与节点习惯建议

1. **立即开启 2FA 验证器备份**：绑定 TOTP 验证器（如 1Password / Bitwarden / Authy / Google Authenticator），并离线保存恢复码，减少后续再次触发短信校验的概率。
2. **固定常用登录地区**：日常使用尽量固定 1 个低共享节点地区，不要频繁在多个国家/大洲间切换登录。
3. **保护好账号凭证**：不要把登录态 Cookie、Token 或 API Key 发到公开 Issue、截图或群聊里。

---

## 四、ChatGPT Pro 5x / 20x / 50x Codex 额度对比速查

| 档位 | 官方标价 | 参考价格 | 适用场景 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **ChatGPT Plus** | $20 / 月 | ¥136（菲区）/ ¥150（美区 iOS） | 日常写作、查资料、轻度编程 | 入门首选 |
| **ChatGPT Pro 5x** | $100 / 月 | ¥680（智利）/ ¥689（美区 iOS） | 个人日常开发与中高频 Codex | 智利订阅需 Free 无订阅号 |
| **ChatGPT Pro 20x** | $200 / 月 | ¥1190（菲区）/ ¥1390（美区 iOS） | 全职多项目并发跑 Agent | 菲区新开需 Free 无订阅号；老号续费认准专用续费规格 |
| **ChatGPT Pro 50x** | $500 / 月 | ¥3350（智利） | 工作室或极限高频算力需求 | 智利订阅需 Free 无订阅号 |

> 注：以上为目录公开参考价，实时售价与现货库存以实际结算页为准。

---

## 五、延伸阅读与实用工具

- [提示 We couldn't verify your phone number 怎么办？完整排障步骤](https://www.acyg.cc/guide/openai-phone-verify-failed/?utm_source=github_codex_fix&utm_medium=github)
- [OpenAI / Codex 美国手机号接码验证教程与常见失败排查](https://www.acyg.cc/guide/codex-sms-verify-guide/?utm_source=github_codex_fix&utm_medium=github)
- [ChatGPT Pro 5x、20x、50x 怎么选？Codex 额度与菲区/智利/美区区别](https://www.acyg.cc/guide/chatgpt-pro-5x-20x-50x-compare/?utm_source=github_codex_fix&utm_medium=github)
- [AI 省钱算账器 & 英文报错诊断台（免登录）](https://www.acyg.cc/tools/?utm_source=github_codex_fix&utm_medium=github)
- [Codex 接码与点数专区](https://www.acyg.cc/codex/?utm_source=github_codex_fix&utm_medium=github)

> 说明：本仓库仅整理公开排障流程与档位对比，不代表 OpenAI 官方。
