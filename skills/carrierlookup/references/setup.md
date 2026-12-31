# Connect CarrierLookup

Use only the official REST API with `CARRIERLOOKUP_API_KEY` in the execution environment. A website login does not supply this variable.

If absent on macOS and the user has configured a dedicated CarrierLookup credential for Codex, check only the exact login Keychain item for service `CarrierLookup - Codex` and account `CARRIERLOOKUP_API_KEY`. Respect OS access controls and the user's chosen account. Do not enumerate items, change permissions or inspect other credentials. For an authorized API request only, load it into a temporary variable in the same isolated shell as the REST helper, with tracing off. Use `CARRIERLOOKUP_API_KEY="$(security find-generic-password -s 'CarrierLookup - Codex' -a CARRIERLOOKUP_API_KEY -w)"` only inside that shell. Never run the password lookup as standalone output, export it to unrelated tools or persist it. On denial stop, on absence guide private setup. Clear the variable when done.

## Private setup

Only when the requested operation requires missing credentials, use the user's language. Give the setup steps and only the ending that fits the current request.

“请登录 [CarrierLookup](https://carrierlookup.online/)，在账户设置的 API Keys 管理区域创建或复制可用密钥。在自己的终端或受信客户端私密配置 `CARRIERLOOKUP_API_KEY`，不要把密钥发到聊天中。” If unavailable, check plan or team permissions with the owner. Do not request another person's key.

- Setup or balance verification only — “配置好后只验证连接，不会提交检测数据或产生检测费用。”
- A clear, pending execution request with defined inputs and service — “配置好并验证通过后，我会按你的要求继续提交检测，可能产生费用。完成后会给你检测结果和扣费明细。”
- If asked to wait, stop. For a quote or existing task, continue only that request. Never start a new check. Respect budget limits, required permissions and any later pause or cancellation.

Check only presence with `test -n "${CARRIERLOOKUP_API_KEY:-}"`. In an interactive Bash terminal the **user** can run the following one line at a time. Launch the CLI from that shell. GUI apps may require their own private settings and restart.

```bash
set +x
unset CARRIERLOOKUP_API_KEY
IFS= read -r -s -p 'CarrierLookup API key: ' CARRIERLOOKUP_API_KEY
printf '\n'
test -n "$CARRIERLOOKUP_API_KEY" && export CARRIERLOOKUP_API_KEY
```

PowerShell 7 users can enter `$env:CARRIERLOOKUP_API_KEY = Read-Host -Prompt 'API key' -MaskInput` privately. These are temporary process settings. Trusted children can read them. Clear the variable after use. Never print it, use shell tracing, put keys in arguments, inspect client secrets or save them in project files.

When authorized, verify the selected account via the read-only operation in [REST](rest.md). Zero funds can be authenticated. Missing credentials, an access denial and a network failure require different explanations. Never send a sample as a connectivity test. Resume an existing execution request without asking again. Setup alone never initiates a check.
