## Vim 명령어

Neovim 안에서 `:RustDiagKo` 명령어로 플러그인을 제어할 수 있습니다.

### `:RustDiagKo enable`

번역을 활성화합니다.

```vim
:RustDiagKo enable
```

실행 후 `[rustlings-ko] 활성화되었습니다` 메시지가 표시됩니다.

### `:RustDiagKo disable`

번역을 비활성화합니다. 비활성화하면 rust-analyzer의 영어 원문이 그대로 표시됩니다.

```vim
:RustDiagKo disable
```

실행 후 `[rustlings-ko] 비활성화되었습니다` 메시지가 표시됩니다.

### `:RustDiagKo toggle`

번역을 켜고 끕니다. 현재 활성화 상태이면 비활성화하고, 비활성화 상태이면 활성화합니다.

```vim
:RustDiagKo toggle
```

### `:RustDiagKo clear-cache`

번역 캐시를 초기화합니다. 캐시를 지우면 다음 진단 시 모든 메시지가 새로 번역됩니다.

```vim
:RustDiagKo clear-cache
```

보통은 사용할 필요가 없지만, 번역 테이블을 수정한 후 새 번역을 적용하고 싶을 때 유용합니다.

---

## 키맵 설정 (선택)

자주 쓰는 명령어에 키맵을 설정할 수 있습니다. `~/.config/nvim/init.lua`에 추가:

```lua
-- <leader>tk 로 번역 토글
vim.keymap.set("n", "<leader>tk", "<cmd>RustDiagKo toggle<CR>", { desc = "Rust 진단 한국어 번역 토글" })

-- <leader>tc 로 캐시 초기화
vim.keymap.set("n", "<leader>tc", "<cmd>RustDiagKo clear-cache<CR>", { desc = "번역 캐시 초기화" })
```

---

## Lua API

Lua 코드에서 직접 플러그인을 제어할 수 있습니다.

### `require("rustlings-ko").setup(opts)`

플러그인을 초기화합니다. **Neovim 시작 시 한 번만 호출**해야 합니다.

```lua
require("rustlings-ko").setup({
  show_original = true,
})
```

### `require("rustlings-ko").enable()`

번역을 활성화합니다.

```lua
require("rustlings-ko").enable()
```

### `require("rustlings-ko").disable()`

번역을 비활성화합니다.

```lua
require("rustlings-ko").disable()
```

### `require("rustlings-ko").toggle()`

번역을 토글합니다.

```lua
require("rustlings-ko").toggle()
```

### 활용 예시: 조건부 활성화

```lua
-- 특정 프로젝트에서만 번역 활성화
vim.api.nvim_create_autocmd("DirChanged", {
  callback = function()
    local cwd = vim.fn.getcwd()
    if cwd:find("my%-korean%-project") then
      require("rustlings-ko").enable()
    else
      require("rustlings-ko").disable()
    end
  end,
})
```

---

## 진단 팝업 관련

### 진단 메시지 보는 방법

Neovim에서 진단 메시지를 보는 방법은 여러 가지가 있습니다:

#### 1. 줄 끝 가상 텍스트 (기본)

Neovim은 기본적으로 에러가 있는 줄 끝에 메시지를 표시합니다. 긴 메시지는 잘릴 수 있습니다.

#### 2. 커서 위치에서 팝업 띄우기

```vim
:lua vim.diagnostic.open_float()
```

#### 3. 커서 멈추면 자동 팝업 (권장)

`init.lua`에 추가:

```lua
vim.api.nvim_create_autocmd("CursorHold", {
  callback = function()
    vim.diagnostic.open_float(nil, { focusable = false })
  end,
})
vim.opt.updatetime = 300
```

#### 4. 진단 목록 보기

현재 파일의 모든 진단 메시지를 목록으로 보기:

```vim
:lua vim.diagnostic.setloclist()
```