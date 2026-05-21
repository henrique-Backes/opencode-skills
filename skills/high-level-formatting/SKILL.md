---
name: high-level-formatting
description: Apply PEP 8 and C# formatting standards for high-level Python and C# projects
---

## What I do
Enforce consistent formatting and coding standards across all high-level projects (Python and C#) following PEP 8, C# conventions, and user-defined rules.

## Princípios Fundamentais
- **Documentação e comentários:** Português (Brazilian)
- **Identificadores de código:** English
- **Main como orquestrador** — coordena módulos, não implementa lógica
- **Módulos encapsulados** — cada módulo cuida de sua responsabilidade
- Não adicionar validações não solicitadas — perguntar antes

## Geração de Código
- Gerar arquivos completos ou blocos consolidados
- Proibido remendos ou trechos isolados

---

# Python Standards (PEP 8)

## Formatação
- **Indentação:** 4 espaços, nunca tabs
- **Largura de linha:** 79 chars (PEP 8) ou 88 (Black)
- **Formatador:** Black + Flake8

## Nomenclatura

| Elemento | Convenção | Exemplo |
|----------|-----------|---------|
| Módulos | `snake_case` | `serial_comm.py` |
| Variáveis | `snake_case` | `cpu_usage` |
| Funções | `snake_case` | `get_cpu_info()` |
| Classes | `PascalCase` | `PcMonitorApp` |
| Constantes | `UPPER_SNAKE_CASE` | `DEFAULT_BAUDRATE` |
| Privados | `_leading_underscore` | `_lhm_available` |

## Imports
Agrupados na ordem, separados por linha em branco:
1. Bibliotecas padrão
2. Bibliotecas de terceiros
3. Módulos locais

```python
import json
import sys

import serial
import psutil

from modules import serial_comm
```

## Docstrings
- Estilo **Google** ou **NumPy**
- Em português (Brazilian)

```python
def connect(port: str, baudrate: int = 115200) -> bool:
    """Estabelece conexão serial com o dispositivo.

    Args:
        port: Nome da porta COM (ex: "COM3").
        baudrate: Velocidade de comunicação.

    Returns:
        True se conectado com sucesso, False caso contrário.
    """
```

## Dependências Opcionais
- Imports com `try/except` para fallback chains

```python
try:
    import clr
    HAS_PYTHONNET = True
except ImportError:
    HAS_PYTHONNET = False
```

## Arquivo Principal
- Usar `.pyw` para suprimir console window: `python main.pyw`

---

# C# Standards (.NET)

## Formatação
- **Indentação:** 4 espaços, nunca tabs
- **Chaves:** Estilo Allman (abre em linha própria)
- **Largura de linha:** 80 caracteres máximo

```csharp
if (!isRunning)
{
    try
    {
        serialPort = new SerialPort(portName, 115200);
        serialPort.Open();
    }
    catch (Exception ex)
    {
        MessageBox.Show("Erro: " + ex.Message);
    }
}
```

## Nomenclatura

| Elemento | Convenção | Exemplo |
|----------|-----------|---------|
| Namespaces | `PascalCase` | `MonitorESP32` |
| Classes | `PascalCase` | `SensorData` |
| Métodos | `PascalCase` | `ConfigurarInterface()` |
| Propriedades | `PascalCase` | `CpuUsage` |
| Parâmetros | `camelCase` | `cpuUsage` |
| Variáveis locais | `camelCase` | `dados` |
| Campos privados | `camelCase` | `serialPort` |

## Using Statements
No topo, agrupados:
1. System / .NET
2. Third-party

```csharp
using System;
using System.IO.Ports;
using System.Text.Json;
using System.Threading;
using LibreHardwareMonitor.Hardware;
```

## DTOs / Modelos
- Classes simples com auto-properties para serialização JSON
- Usar `System.Text.Json`

```csharp
public class SensorData
{
    public int CT { get; set; } // CPU Temp
    public int CU { get; set; } // CPU Usage
    public int GT { get; set; } // GPU Temp
    public int GU { get; set; } // GPU Usage
}
```

## Tratamento de Recursos
- **Sempre** fechar recursos ao encerrar
- Usar `OnFormClosing` ou `Dispose` para cleanup

## Tratamento de Erros
- `try/catch` em todas as operações de I/O
- Mensagens claras ao usuário via `MessageBox`
- Graceful shutdown em caso de erro crítico
- Não silenciar exceções sem motivo

---

# Regras Comuns (Python + C#)

## Estrutura de Testes (Padrão Universal)
- Pasta: `testes/` (sempre em português)
- Layout: `testes/<modulo>/test_<modulo>.<ext>`
- Mínimo: 1 teste sucesso + 1 teste falha por módulo
- Isolar hardware/I/O real
- Nomes descritivos que indicam ação e resultado esperado

## Protocolo JSON (PC <-> Embedded)
- Mensagens terminam com `\n`
- Encoding: UTF-8
- Respostas: `{"status": "ACK", "msg": "..."}` ou `{"status": "NACK", "msg": "..."}`
- Baudrate padrão: **115200**

## Comunicação Serial
- JSON + `\n` terminated, UTF-8
- Baudrate padrão: **115200**
- Resposta: `{"status": "ACK"|"NACK", "msg": "..."}`

## Dependências Opcionais
- Usar fallback chains: tentar lib A → B → C
- Imports com `try/except` (Python) ou `try/catch` (C#)
- Dependências opcionais não precisam estar em `requirements.txt`

## When to use me
Use this skill when creating, modifying, or reviewing Python or C# code to ensure PEP 8 / C# compliance and formatting consistency.
