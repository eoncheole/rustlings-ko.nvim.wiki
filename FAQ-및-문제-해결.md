## 자주 묻는 질문

### Q: 설치했는데 한국어가 안 보여요

다음을 순서대로 확인하세요:

**1. rust-analyzer가 실행 중인지 확인**

Neovim에서 Rust 파일을 열고:

```vim
:lua print(vim.inspect(vim.lsp.get_active_clients()))
```

`rust-analyzer` 또는 `rust_analyzer`가 목록에 있어야 합니다. 없으면 LSP 설정이 필요합니다. [설치 가이드](설치-가이드)의 "rust-analyzer LSP 연결" 섹션을 참고하세요.

**2. Cargo 프로젝트인지 확인**

rust-analyzer는 `Cargo.toml`이 있는 프로젝트에서만 동작합니다. 단독 `.rs` 파일에서는 작동하지 않습니다.

```bash
# 테스트 프로젝트 생성
cargo init /tmp/test-project
nvim /tmp/test-project/src/main.rs
```

**3. 플러그인이 로드되었는지 확인**

```vim
:lua print(require("rustlings-ko"))
```

테이블이 출력되면 로드된 것입니다. 에러가 나면 플러그인 경로가 잘못된 것입니다.

**4. 플러그인이 활성화되어 있는지 확인**

```vim
:RustDiagKo enable
```

---

### Q: 일부 메시지만 번역되고 나머지는 영어예요

정상입니다. 매핑 테이블에 없는 메시지는 영어 원문이 그대로 표시됩니다.

해결 방법:
- 자주 보는 메시지라면 [번역 기여](번역-기여-가이드)로 추가해 주세요
- 모든 메시지를 번역하고 싶다면 [LLM 모드](LLM-모드-설정)를 사용하세요

---

### Q: 다른 언어 (Python, TypeScript 등) 진단도 번역되나요?

아닙니다. **rust-analyzer에서 오는 메시지만** 번역됩니다. pyright, tsserver 등 다른 LSP 클라이언트에는 영향을 주지 않습니다.

---

### Q: 성능에 영향이 있나요?

거의 없습니다.

- 매핑 모드: 단순 문자열 매칭이므로 무시할 수 있는 수준입니다
- LRU 캐시: 같은 메시지는 한 번만 번역하고 캐시에서 가져옵니다
- LLM 모드: 비동기 호출이므로 Neovim이 멈추지 않습니다

---

### Q: 원문도 같이 보고 싶어요

```lua
require("rustlings-ko").setup({
  show_original = true,
})
```

결과:
```
`i32` 타입이 예상되었지만 `String` 타입이 발견되었습니다
[원문] expected `i32`, found `String`
```

---

### Q: 잠깐 번역을 끄고 싶어요

```vim
:RustDiagKo disable
```

다시 켜려면:

```vim
:RustDiagKo enable
```

---

### Q: LLM 모드에서 API 키를 넣었는데 번역이 안 돼요

확인 사항:

1. `mode = "llm"` 으로 설정했는지 확인
2. `llm_provider`가 `"anthropic"` 또는 `"openai"` 인지 확인
3. API 키가 유효한지 확인
4. 네트워크 연결 확인
5. LLM 번역은 **비동기**입니다. 처음에는 영어가 보이고, 다음 진단 갱신 시 한국어가 표시됩니다

```bash
# API 키 테스트 (터미널에서)
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: YOUR_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-sonnet-4-20250514","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}'
```

---

### Q: 업데이트는 어떻게 하나요?

| 플러그인 매니저 | 명령어 |
|-----------------|--------|
| lazy.nvim | Neovim에서 `:Lazy update` |
| packer.nvim | Neovim에서 `:PackerUpdate` |
| 수동 설치 | 터미널에서 `cd ~/.local/share/nvim/site/pack/plugins/start/rustlings-ko.nvim && git pull` |

---

### Q: 특정 프로젝트에서만 사용하고 싶어요

```lua
-- init.lua에 추가
vim.api.nvim_create_autocmd("DirChanged", {
  callback = function()
    local cwd = vim.fn.getcwd()
    if cwd:find("my%-project") then
      require("rustlings-ko").enable()
    else
      require("rustlings-ko").disable()
    end
  end,
})
```

---

## 문제 해결

### 에러: `module 'rustlings-ko' not found`

플러그인 경로가 Neovim의 런타임 경로에 포함되지 않았습니다.

**lazy.nvim 사용 시:**
`:Lazy` 에서 `rustlings-ko.nvim`이 설치되었는지 확인하세요. 없으면 `:Lazy sync`를 실행하세요.

**수동 설치 시:**
```lua
-- init.lua에 경로 확인
vim.opt.rtp:append("정확한/경로/rustlings-ko.nvim")
```

---

### 에러: `[rustlings-ko] 잘못된 mode입니다`

`mode` 옵션에 `"mapping"` 또는 `"llm"` 이외의 값을 넣었습니다.

```lua
-- 잘못된 예
mode = "auto"       -- 지원하지 않음
mode = "translate"  -- 지원하지 않음

-- 올바른 예
mode = "mapping"
mode = "llm"
```

---

### 에러: `[rustlings-ko] LLM 모드에는 llm_api_key가 필요합니다`

`mode = "llm"`으로 설정했지만 API 키를 넣지 않았습니다.

```lua
require("rustlings-ko").setup({
  mode = "llm",
  llm_provider = "anthropic",
  llm_api_key = "여기에-API-키-입력",  -- 이 줄이 필요합니다
})
```

---

### 진단 팝업이 자동으로 안 떠요

`init.lua`에 다음을 추가하세요:

```lua
vim.api.nvim_create_autocmd("CursorHold", {
  callback = function()
    vim.diagnostic.open_float(nil, { focusable = false })
  end,
})
vim.opt.updatetime = 300
```

---

### rust-analyzer가 느려요 / 처음에 진단이 안 떠요

rust-analyzer가 프로젝트를 처음 분석할 때 시간이 걸립니다 (프로젝트 크기에 따라 수초~수분). 하단 상태바에서 rust-analyzer의 로딩 상태를 확인할 수 있습니다.

---

## 버그 문제

위 방법으로 해결되지 않는 문제가 있다면 [GitHub Issues](https://github.com/eoncheole/rustlings-ko.nvim/issues)에 다음 정보와 함께 알려주세요:

1. Neovim 버전: `nvim --version`
2. rust-analyzer 버전: `rust-analyzer --version`
3. 운영체제
4. 설정 내용 (`setup()` 호출 부분)
5. 에러 메시지 또는 스크린샷