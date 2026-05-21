---
name: embedded-c-formatting
description: Apply BARR-C:2018 formatting and coding standards for embedded C projects (Raspberry Pi Pico, Arduino)
---

## What I do
Enforce consistent formatting and coding standards across all embedded C projects following the BARR-C:2018 standard and user-defined conventions.

## Princípios Fundamentais
- Documentação em **PT-BR**, código em **English**
- `main()` como orquestrador — módulos encapsulados
- Gerar arquivos completos, sem remendos
- Sem validações não solicitadas

## Regras Gerais

### C Standard
- **C99** obrigatório
- Compilador C++ restrito ao subconjunto C
- Extensões proprietárias, `#pragma`, assembly inline apenas no mínimo necessário em drivers
- `#define` nunca deve renomear keywords da linguagem

### Formatação
- **Indentação**: 4 espaços, NUNCA tabs
- **Largura de linha**: máximo 80 caracteres
- **Chaves**: estilo Allman (`{` em linha própria, alinhado com `}`)
- **Line endings**: LF (0x0A) apenas — nunca CR-LF
- **Linhas em branco**: máximo uma instrução por linha, linha em branco antes e depois de cada bloco natural
- Arquivo termina com comentário de fim + linha em branco

### Espaçamento

| Contexto | Regra | Exemplo |
|----------|-------|---------|
| Keywords `if`, `while`, `for`, `switch`, `return` | 1 espaço após | `if (cond)` |
| Operadores binários (`=`, `+`, `==`, `&&`) | 1 espaço antes e depois | `a = b + c` |
| Operadores unários (`!`, `++`, `--`) | Sem espaço | `!flag`, `++i` |
| Ponteiros em declaração | Espaço em ambos lados | `int * p_ptr` |
| Ponteiros em uso | Sem espaço | `*p_ptr` |
| Ternário (`?`, `:`) | 1 espaço antes e depois | `a ? b : c` |
| Acesso struct (`->`, `.`) | Sem espaços | `ptr->field`, `obj.field` |
| Colchetes array | Sem espaços | `arr[0]` |
| Parênteses expressão | Sem espaços internos | `(a + b)` |
| Chamada de função | Sem espaço | `func(arg)` |
| Declaração de função | 1 espaço antes de `(` | `void foo (int arg)` |
| Vírgula parâmetros | 1 espaço após | `func(a, b)` |
| Ponto e vírgula no `for` | 1 espaço após | `for (i = 0; i < n; ++i)` |

### Parênteses
- Nunca confiar em precedência de operadores
- Operandos de `&&` e `||` sempre entre parênteses: `if ((a > 0) && (b < MAX))`

## Nomenclatura

### Variáveis (snake_case, sem maiúsculas)

| Prefixo | Uso | Exemplo |
|---------|-----|---------|
| `g_` | Globais | `g_zero_offset` |
| `gb_` | Globais booleanas | `gb_system_ready` |
| `p_` | Ponteiros | `p_led_reg` |
| `pp_` | Ponteiro para ponteiro | `pp_vector_table` |
| `b_` | Booleanos locais | `b_is_buffer_full` |
| `h_` | Handles não-ponteiros | `h_input_file` |

- Ordem múltipla: `[g][p|pp][b|h]` — ex: `gp_buffer` (global pointer)
- Mínimo **3 caracteres** (inclusive loop: `row`, não `i`)
- Máximo 31 caracteres
- Sem números embutidos no nome
- Sem underline inicial

### Funções
- Formato: `Modulo_VerbosSubstantivo()` — ex: `Display_Init()`, `Protocol_Parse()`
- Públicas prefixadas com módulo
- Booleanas: `led_is_on()`, `button_is_pressed()`
- Máximo 31 caracteres, sem underline inicial

### Tipos
- `snake_case` terminando com `_t`: `timer_reg_t`
- Sempre via `typedef`

### Módulos
- Minúsculas, números e `_`
- Únicos nos primeiros 8 caracteres

## Funções
- Máximo ~100 linhas
- **Fail-fast / early returns**: testar condições de falha no início
- **Proibido**: nested ifs profundos (máx 2 níveis)
- **Tipo de retorno em linha separada** do nome no `.c`
- `static` para funções locais ao módulo
- Preferir `inline` functions a macros do tipo função

## Keywords
### Usar
- `static` — funções/variáveis locais ao módulo
- `const` — variáveis imutáveis, parâmetros somente leitura
- `volatile` — variáveis acessadas por ISR, múltiplas threads, registradores mapeados

### Proibidos
- `auto`, `register`, `goto` (só para frente no mesmo bloco), `continue` (evitar)
- `abort()`, `exit()`, `setjmp()`, `longjmp()`

## Tipos de Dados
- Usar `stdint.h` (fixed-width types): `uint8_t`, `int16_t`, etc.
- Usar `stdbool.h` para booleanos
- Sufixo `u` em literais unsigned: `0u`, `100u`

## Comentários e Documentação
- **Interface (.h):** Doxygen obrigatório acima de todas as funções públicas
- **Implementação (.c):** Doxygen para funções `static`
- Comentários em **Português (Brazilian)**
- **`/* */` apenas** — NUNCA `//`
- Código desativado: `#if 0 ... #endif`
- Debug: `#ifndef NDEBUG ... #endif`
- **Todo cast deve ter comentário** explicando por que é seguro
- Marcadores: `WARNING:`, `NOTE:`, `TODO:`

## Loops e Controle
- **Loops infinitos**: `for (;;)` — NUNCA `while (1)`
- **Yoda conditions**: `if (NULL == p_data)`
- `switch`: `case` alinhado ao `switch`, conteúdo recuado
- Sem números mágicos — usar `#define` ou `enum`

## Estrutura de Módulos
- Um `.h` por `.c`
- Include guards obrigatórios
- Header/source organization padrão

## Testes
- Pasta: `testes/` (sempre em português)
- Unity test framework
- Layout: `testes/<modulo>/test_<modulo>.c`
- Mínimo: 1 teste sucesso + 1 teste falha por módulo
- Mocks para isolar hardware/I/O real

## Protocolo JSON (PC <-> Embedded)
- Mensagens terminam com `\n`
- Encoding: UTF-8
- Respostas: `{"status": "ACK", "msg": "..."}` ou `{"status": "NACK", "msg": "..."}`
- Baudrate padrão: **115200**

## When to use me
Use this skill when creating, modifying, or reviewing embedded C code to ensure BARR-C:2018 compliance and formatting consistency.
