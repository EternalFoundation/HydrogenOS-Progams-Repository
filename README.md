# Guia Completo: Como Criar um App para o HydrogenOS

**Versão alvo:** HydrogenOS `0.1.0` / ZeroKernel `0.1.0` (`x86_64`, VirtualBox)  
**Organização:** Eternal Foundation  
**Repositório oficial:** `https://github.com/EternalFoundation/HydrogenOS-Progams-Repository`  
**Bootloader preservado:** `HyprSystem_Boot 1.0` (`src/hyprsystem_boot.s`)

> **Aviso de transparência:** o HydrogenOS é um sistema experimental bare-metal em **Ring 0**, sem kernel Linux, sem `libc` e sem loader ELF externo por enquanto. Hoje, um aplicativo é desenvolvido em **C freestanding**, registrado no **Event Engine** (`src/events.c`), empacotado no formato binário **`.Hypr` v1** (`tools/hypr_pack.py`), validado por **SHA-256 real** (`src/crypto/sha256.c`) e publicado no repositório oficial.

---

## 1. Visão Geral do Ciclo de Vida de um App

```text
1. Implementar a função do app (C freestanding, sem libc e sem SSE/x87)
2. Registrar no Event Engine (src/events.c -> event_run)
3. Adicionar especificação em tools/hypr_pack.py (SPECS)
4. Gerar .Hypr v1 + manifest.json + repository.json + src/repo_builtin_pkgs.h
5. Adicionar entrada correspondente em src/repository.c (local_catalog)
6. Compilar o kernel (make clean && make), gerar a ISO (python3 make_iso.py) e testar
7. Publicar a pasta programs/<app>/ e repository.json no GitHub
```

---

## 2. Regras Obrigatórias do Ambiente Freestanding

Todo código executado no HydrogenOS precisa respeitar as restrições de compilação do ZeroKernel (`Makefile`):

- **Sem biblioteca padrão C (`libc`)**: proibido incluir `<stdio.h>`, `<stdlib.h>`, `<string.h>` ou `<stdint.h>`. Use apenas os headers internos em `src/`.
- **Sem SSE, AVX, MMX ou x87**: o `Makefile` usa:
  ```text
  -m64 -ffreestanding -fno-builtin -nostdlib -nostdinc
  -fno-stack-protector -fno-pie -mno-red-zone
  -mno-sse -mno-sse2 -mno-mmx -mno-3dnow -mgeneral-regs-only
  -Wall -Wextra -Werror -O2
  ```
  Qualquer ponto flutuante (`float`/`double`) ou instrução vetorial quebra a build ou causa **Guru Meditation** no VirtualBox. Use inteiros (`uint64_t`, `int64_t`, `uint32_t`, `size_t`).
- **Sem warnings**: `-Werror` está ativo.
- **Execução em Ring 0**: não há isolamento de memória entre o app e o kernel; evite loops infinitos bloqueantes, ponteiros nulos e buffers maiores que a pilha.
- **Limite do `HYDROGEN.BIN`**: o bootloader `HyprSystem_Boot 1.0` carrega até **65536 bytes** (64 KiB) na área de staging. Mantenha o app enxuto.
- **Não modifique `src/hyprsystem_boot.s`**: o desenvolvimento de apps é independente do bootloader.

---

## 3. APIs Internas Disponíveis (`src/`)

### 3.1 Tipos básicos (`src/types.h`)
- `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`
- `int8_t`, `int16_t`, `int32_t`, `int64_t`
- `size_t`, `uintptr_t`
- `bool` (alias de `int`), `true`, `false`, `NULL`

### 3.2 Saída no terminal VGA e Serial (`src/drivers.h`)
```c
#include "drivers.h"

void vga_clear(void);
void vga_set_color(uint8_t fg, uint8_t bg);
void vga_set_status_bar(const char *left, const char *right);
void vga_putchar(char c);

void kputc(char c);
void kprint(const char *str);
void kprint_dec(uint64_t val);
void kprint_hex(uint64_t val);

void serial_putchar(char c);
void serial_print(const char *str);
```
Cores disponíveis em `enum vga_color`: `VGA_BLACK`, `VGA_BLUE`, `VGA_GREEN`, `VGA_CYAN`, `VGA_RED`, `VGA_MAGENTA`, `VGA_BROWN`, `VGA_LIGHT_GREY`, `VGA_DARK_GREY`, `VGA_LIGHT_BLUE`, `VGA_LIGHT_GREEN`, `VGA_LIGHT_CYAN`, `VGA_LIGHT_RED`, `VGA_LIGHT_MAGENTA`, `VGA_YELLOW`, `VGA_WHITE`.

### 3.3 Teclado, Tempo e Memória (`src/drivers.h` / `src/mm.h`)
```c
/* Teclado PS/2 (IRQ1) */
bool keyboard_has_char(void);
char keyboard_getchar(void);

/* Tempo: PIT (100 Hz) e RTC (BIOS) */
uint64_t pit_ticks(void);
void rtc_print_datetime(void);

/* Memória */
size_t pmm_used_frames(void);
size_t pmm_total_frames(void);
size_t kheap_used_bytes(void);
size_t kheap_total_bytes(void);
```

### 3.4 VirtualBox e Rede (`src/vbox.h` / `src/network/e1000.h`)
- `bool vbox_is_detected(void);`
- `void vbox_print_report(void);`
- `bool e1000_is_ready(void);`
- `void e1000_print_status(void);`

---

## 4. Passo a Passo: Criando um App Real (`uptime`)

Neste exemplo criaremos um app chamado **`uptime`** (`v1.0.0`, sem dependências externas) que exibe há quanto tempo o HydrogenOS está ligado em segundos e ticks do PIT, além da data/hora do RTC.

### Passo 1 — Regras de nomeação
O validador `hypr_is_safe_name()` em `src/hypr.c` bloqueia:
- nomes vazios;
- barras `/` ou `\`;
- sequências `..` (path traversal).

Use apenas letras minúsculas, números, `-` ou `_` (até 31 caracteres, limite de `name[32]` em `hypr_manifest_t`).

### Passo 2 — Registrar o app no Event Engine (`src/events.c`)
Dentro de `event_run(const char *app_name)`, adicione o bloco do seu app:

```c
    } else if (kstrcmp(app_name, "uptime") == 0) {
        uint64_t ticks = pit_ticks();
        uint64_t secs  = ticks / 100;
        uint64_t mins  = secs / 60;
        uint64_t rem_s = secs % 60;

        vga_set_color(VGA_LIGHT_GREEN, VGA_BLACK);
        kprint("  Hydrogen Uptime v1.0.0\n");
        vga_set_color(VGA_LIGHT_GREY, VGA_BLACK);
        kprint("  Data/Hora RTC: "); rtc_print_datetime(); kprint("\n");
        kprint("  Ativo ha:      ");
        kprint_dec(mins); kprint("m ");
        kprint_dec(rem_s); kprint("s (");
        kprint_dec(ticks); kprint(" ticks @ 100 Hz)\n");
```

### Passo 3 — Adicionar o app ao empacotador (`tools/hypr_pack.py`)
Na lista `SPECS` de `tools/hypr_pack.py`, adicione:

```python
    {
        "name": "uptime",
        "title": "Hydrogen Uptime",
        "version": "1.0.0",
        "architecture": "x86_64",
        "entrypoint": "uptime",
        "description": "Displays system uptime in minutes, seconds and PIT ticks",
        "author": "Eternal Foundation",
        "dependencies": "",
        "min_hydrogen": "0.1.0",
        "payload": b"HYPR_PAYLOAD_V1:uptime:builtin_event_entry\n",
    },
```

> **Dependências:** se o seu app depender de outro pacote (como `vboxcheck` depende de `sysinfo`), informe o nome no campo `"dependencies": "sysinfo"`. O `pm_install()` impede a instalação sem a dependência e o `pm_delete()` bloqueia a remoção enquanto houver dependente instalado.

### Passo 4 — Gerar o pacote `.Hypr` v1 e o cache embutido
Execute na raiz do projeto:

```bash
python3 tools/hypr_pack.py repo_release/HydrogenOS-Progams-Repository src/repo_builtin_pkgs.h
```

Esse comando gera automaticamente:
1. `repo_release/HydrogenOS-Progams-Repository/programs/uptime/uptime.Hypr` (container binário v1);
2. `repo_release/HydrogenOS-Progams-Repository/programs/uptime/manifest.json` (com `payload_sha256`, `package_sha256`, `size_bytes` e `signature_status`);
3. `repo_release/HydrogenOS-Progams-Repository/repository.json` (índice atualizado com hashes reais);
4. `src/repo_builtin_pkgs.h` (array C `builtin_pkg_uptime_hypr[]` pronto para o kernel validar em tempo real).

### Passo 5 — Registrar no catálogo local (`src/repository.c`)
Adicione a entrada correspondente em `local_catalog[]`:

```c
    {
        "uptime",
        "Hydrogen Uptime",
        "1.0.0",
        "x86_64",
        "Displays system uptime in minutes, seconds and PIT ticks",
        "Eternal Foundation",
        NULL,
        "programs/uptime/uptime.Hypr",
        builtin_pkg_uptime_hypr,
        sizeof(builtin_pkg_uptime_hypr)
    },
```

### Passo 6 — Compilar, gerar a ISO e validar
```bash
make clean && make
python3 make_iso.py
```

Verificações recomendadas após compilar:

```bash
# 1. Confirmar 0 instruções SSE/AVX e 0 instruções x87 (evita Guru Meditation)
objdump -d build/hydrogen.elf | grep -E '\b(movups|movaps|movdqu|movdqa|movss|movsd|xmm|ymm|zmm)\b' | wc -l
objdump -d build/hydrogen.elf | grep -E '\b(fld|fst|fstp|fadd|fsub|fmul|fdiv|fxch|finit|fninit)\b' | wc -l

# 2. Confirmar que o bootloader HyprSystem_Boot 1.0 não foi alterado
sha256sum src/hyprsystem_boot.s
# Esperado: 088e456c17d3f9888d4d3a8a78ecf9d6e2aaba052b90f85a40a3a38011b7347d

# 3. Executar testes unitários host-side do SHA-256 e validador .Hypr
gcc -Wall -Wextra -Werror -O2 -fno-pie -c tests/test_sha256_hypr.c -o build/test_sha256_hypr.o
gcc -no-pie -o build/test_sha256_hypr build/test_sha256_hypr.o build/crypto/sha256.o build/hypr.o build/string.o
./build/test_sha256_hypr
```

### Passo 7 — Testar no shell do HydrogenOS (VirtualBox)
Com a VM configurada como **`Other/Unknown (64-bit)`** e dando boot pela `build/hydrogen-os.iso`:

```text
sudo event search 'uptime'
event info 'uptime'
sudo event install 'uptime'
event installed
event run 'uptime'
sudo event delete 'uptime'
```

O `sudo event install 'uptime'` executa todo o pipeline real:
1. Bloqueia nomes inseguros (`hypr_is_safe_name`).
2. Localiza no catálogo local (`repo_find_package`).
3. Verifica se já está instalado e atualizado (semver).
4. Executa `hypr_validate_buffer()` sobre os bytes reais do `.Hypr` (magic `HYPR`, versão `1`, `x86_64`, bounds, **SHA-256 real do payload** e `manifest.json`).
5. Verifica compatibilidade mínima (`min_hydrogen`).
6. Verifica dependências declaradas.
7. Calcula o SHA-256 do pacote completo e consulta o status de assinatura (`signature_verify_digest`).
8. Registra o app em `/apps/uptime` no VFS e no registro interno do gerenciador.

---

## 5. Anatomia do Formato Binário `.Hypr` v1

Estrutura little-endian com cabeçalho fixo de **68 bytes** (`hypr_header_t` em `src/hypr.h`):

| Offset | Tamanho | Campo | Descrição |
| :---: | :---: | :--- | :--- |
| `0` | 4 | `magic` | `"HYPR"` (`0x52505948`) |
| `4` | 2 | `format_version` | `1` |
| `6` | 2 | `arch` | `1` (`x86_64`) |
| `8` | 4 | `flags` | Reservado (`0`) |
| `12` | 4 | `manifest_off` | Offset do `manifest.json` (`68`) |
| `16` | 4 | `manifest_len` | Tamanho do `manifest.json` em bytes |
| `20` | 4 | `payload_off` | Offset do payload (`68 + manifest_len`) |
| `24` | 4 | `payload_len` | Tamanho do payload em bytes |
| `28` | 32 | `payload_sha256` | Hash **SHA-256 real** (FIPS 180-4) do payload |
| `60` | 4 | `sig_len` | Tamanho da assinatura (`0` se não assinado) |
| `64` | 4 | `reserved` | Reservado (`0`) |

### Campos do `manifest.json` dentro do `.Hypr`

| Campo | Obrigatório | Limite no kernel | Exemplo |
| :--- | :---: | :---: | :--- |
| `name` | Sim | 31 chars | `"uptime"` |
| `version` | Sim | 15 chars (semver `X.Y.Z`) | `"1.0.0"` |
| `architecture` | Sim | 15 chars (`"x86_64"`) | `"x86_64"` |
| `entrypoint` | Não | 31 chars | `"uptime"` |
| `description` | Não | 79 chars | `"Displays system uptime..."` |
| `author` | Não | 31 chars | `"Eternal Foundation"` |
| `dependencies` | Não | 47 chars (nome de 1 pacote ou `""`) | `""` ou `"sysinfo"` |
| `min_hydrogen` | Não | 15 chars (semver `X.Y.Z`) | `"0.1.0"` |

*(O parser em `src/hypr.c` também aceita `minimum_hydrogen_version` como alias legado de `min_hydrogen`.)*

---

## 6. Como Publicar no Repositório GitHub

Envie o conteúdo gerado em `repo_release/HydrogenOS-Progams-Repository/` para o repositório oficial **`https://github.com/EternalFoundation/HydrogenOS-Progams-Repository`** (mantendo a grafia exata `Progams`, sem o segundo `r`):

```text
HydrogenOS-Progams-Repository/
├── repository.json
├── README.md
└── programs/
    ├── sysinfo/
    │   ├── manifest.json
    │   └── sysinfo.Hypr
    ├── calculator/
    │   ├── manifest.json
    │   └── calculator.Hypr
    ├── clock/
    │   ├── manifest.json
    │   └── clock.Hypr
    ├── vboxcheck/
    │   ├── manifest.json
    │   └── vboxcheck.Hypr
    └── uptime/
        ├── manifest.json
        └── uptime.Hypr
```

---

## 7. Checklist Rápido de Versionamento e Qualidade

- [ ] Ao atualizar um app existente, incremente a versão semver em `tools/hypr_pack.py` e em `src/repository.c` para que `sudo event upgrade` detecte a atualização.
- [ ] Rode `python3 tools/hypr_pack.py repo_release/HydrogenOS-Progams-Repository src/repo_builtin_pkgs.h` sempre que alterar manifesto ou payload.
- [ ] Garanta que `build/hydrogen.elf` tenha **0 instruções SSE** e **0 instruções x87**.
- [ ] Garanta que `HYDROGEN.BIN` permaneça abaixo de **65536 bytes**.
- [ ] Confirme que o SHA-256 de `src/hyprsystem_boot.s` não mudou.
- [ ] Não altere o status `SIG_UNPROVISIONED` em `src/crypto/signature.c` sem antes provisionar uma chave pública **Ed25519** real da Eternal Foundation.
