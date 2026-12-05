# Picacg-Sign-In

哔咔漫画每日打卡脚本：登录 → punch-in 打卡 → 邮件通知结果。多账号、随机设备 UUID、账号间随机延迟 5–10 秒。哔咔 API 的 HMAC-SHA256 签名已内置，不用自己抓包算。

## 本地运行

Python 3.7+，唯一依赖 httpx：

```bash
pip install httpx
```

配置两个环境变量：

| 变量 | 格式 |
|---|---|
| `ACCOUNT_LIST` | `邮箱1:密码1,邮箱2:密码2`（逗号分隔多账号） |
| `EMAIL_CONFIG` | SMTP 配置 JSON，见下 |

```json
{
  "smtp_server": "smtp.qq.com",
  "port": 465,
  "sender_email": "you@qq.com",
  "password": "SMTP 授权码（不是登录密码）",
  "receiver_email": "you@qq.com"
}
```

```bash
ACCOUNT_LIST='a@x.com:pass1,b@x.com:pass2' \
EMAIL_CONFIG='{"smtp_server":"smtp.qq.com","port":465,"sender_email":"you@qq.com","password":"授权码","receiver_email":"you@qq.com"}' \
python script.py
```

## GitHub Actions 定时打卡

workflow 已内置（`.github/workflows/pica-sign-in.yml`）：

1. 仓库 Settings → Secrets and variables → Actions，添加 `ACCOUNT_LIST`、`EMAIL_CONFIG` 两个 Secret
2. Actions 页手动 Run workflow 验证一遍
3. 之后按 cron 自动跑（当前为每天 UTC 06:00，即北京时间 14:00；改 `pica-sign-in.yml` 里的 cron 即可调整）

## 实现要点

- 签名：`signature = HMAC-SHA256(api_secret, url + time + nonce + method + api_key)`，请求头带 `time` / `nonce` / `signature` / `app-uuid`，与哔咔 Android 客户端 (v2.2.1.3.3.4) 协议一致
- 每个账号打卡之间 `random.uniform(5, 10)` 秒随机延迟，模拟真人节奏
- 当天已打卡会返回 Already punch-in，属正常现象，不算错误
- 所有账号结果汇总为一封「哔咔打卡结果通知」邮件

## 常见问题

- **邮件没收到**：QQ / 163 邮箱要用授权码而不是登录密码；顺便查垃圾邮件
- **登录失败**：核对账号密码；哔咔接口偶发不稳定，重跑即可
- **凭据安全**：账号信息放在 Actions Secrets 里不会出现在日志，脚本本身也不落盘

## 风险提示

仅供个人学习研究。自动化打卡有封号风险，脚本已用随机延迟尽量压低频率，风险自负。
