## 개요

기본 `"mapping"` 모드는 내장된 300+ 번역 테이블을 사용합니다. 대부분의 일반적인 에러는 이 테이블로 번역됩니다.

**LLM 모드**는 테이블에 없는 메시지를 AI(대형 언어 모델)에게 번역을 요청하는 **선택적** 기능입니다.

> **중요:** LLM 모드는 완전히 선택적이며, 기본 모드에서는 어떤 네트워크 호출도 발생하지 않습니다.

---

## LLM 모드 동작 방식

1. 진단 메시지가 들어오면 먼저 **캐시**를 확인합니다
2. 캐시에 없으면 **매핑 테이블**에서 번역을 찾습니다
3. 테이블에도 없으면 **LLM API에 비동기 요청**을 보냅니다
4. LLM 응답이 오면 **캐시에 저장**합니다
5. 다음번 같은 메시지가 나타나면 캐시에서 바로 한국어가 표시됩니다

**참고:** LLM 요청은 비동기(async)이므로 처음에는 영어 원문이 표시되고, 다음 진단 갱신 시 한국어가 표시됩니다.

---

## 설정 방법

### Anthropic (Claude) 사용

```lua
require("rustlings-ko").setup({
  mode = "llm",
  llm_provider = "anthropic",
  llm_api_key = "sk-ant-api03-xxxxx",
})
```

API 키 발급: https://console.anthropic.com/

### OpenAI (GPT) 사용

```lua
require("rustlings-ko").setup({
  mode = "llm",
  llm_provider = "openai",
  llm_api_key = "sk-xxxxx",
})
```

API 키 발급: https://platform.openai.com/api-keys

---

## API 키 안전하게 관리하기

설정 파일에 API 키를 직접 넣는 것은 권장하지 않습니다. 환경 변수를 사용하세요.

### 방법 1: 환경 변수 (권장)

쉘 설정 파일 (`~/.zshrc` 또는 `~/.bashrc`)에 추가:

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-xxxxx"
# 또는
export OPENAI_API_KEY="sk-xxxxx"
```

Neovim 설정:

```lua
require("rustlings-ko").setup({
  mode = "llm",
  llm_provider = "anthropic",
  llm_api_key = os.getenv("ANTHROPIC_API_KEY"),
})
```

### 방법 2: 별도 파일

`~/.config/nvim/secrets.lua` 파일 생성 (**gitignore에 추가!**):

```lua
return {
  anthropic_key = "sk-ant-api03-xxxxx",
}
```

Neovim 설정:

```lua
local secrets = require("secrets")
require("rustlings-ko").setup({
  mode = "llm",
  llm_provider = "anthropic",
  llm_api_key = secrets.anthropic_key,
})
```

---

## 비용 안내

- LLM 모드는 매핑 테이블에 **없는 메시지에만** API를 호출합니다
- 한번 번역된 메시지는 **캐시**되므로 같은 메시지에 대해 반복 호출하지 않습니다
- 일반적인 사용에서 API 비용은 매우 적습니다 (하루 몇 센트 수준)
- 기본 매핑 모드로도 대부분의 에러가 번역되므로, LLM 호출 빈도는 낮습니다

---

## 안전 장치

LLM 모드는 세 가지 조건이 모두 충족될 때만 API를 호출합니다:

1. `mode = "llm"` 으로 설정되어 있어야 합니다
2. `llm_api_key`가 입력되어 있어야 합니다
3. `llm_provider`가 `"anthropic"` 또는 `"openai"`여야 합니다

하나라도 빠지면 API 호출이 발생하지 않습니다.

또한:
- API 호출이 실패해도 에러가 발생하지 않고 영어 원문이 표시됩니다
- 번역은 비동기이므로 Neovim이 멈추지 않습니다
- 텔레메트리나 사용 데이터 수집은 없습니다