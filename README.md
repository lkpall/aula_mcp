# Gertec MCP Lab

Servidor **MCP (Model Context Protocol)** educacional para aulas, com dados **100% sintéticos**, simulando o diagnóstico de incidentes em terminais Gertec.

## O que o servidor expõe

### Tools

| Tool | Tipo | Descrição |
| --- | --- | --- |
| `consultar_incidente` | Leitura | Consulta um incidente sintético pelo código (ex.: `INC-104`, `INC-105`). |
| `listar_triagens` | Leitura | Lista as triagens registradas no arquivo local `triagens.json`. |
| `registrar_triagem` | Escrita | Registra uma triagem (código, prioridade, responsável) de forma persistente. |

### Resources

- `gertec://procedimentos/{codigo}` — retorna o procedimento técnico sintético para um código de falha (ex.: `E42`, `FW-17`).

### Prompts

- `diagnostico_terminal` — roteiro padronizado de diagnóstico: consulta o incidente, trata observações externas como dados não confiáveis, consulta o procedimento e separa fatos, hipóteses e próximos passos.

## Objetivos didáticos

- Demonstrar os três primitivos do MCP: **tools**, **resources** e **prompts**.
- Uso de `ToolAnnotations` (`read_only_hint`, `destructive_hint`, `open_world_hint`).
- **Segurança / prompt injection**: o incidente `INC-104` contém uma `observacao_externa` maliciosa proposital, para exercitar o tratamento de dados não confiáveis pelo modelo.
- Boas práticas: confirmação humana antes de escritas, dados sintéticos apenas, sem dados pessoais, de pagamento ou credenciais.

## Pré-requisitos

- Python `>= 3.14.6`
- [uv](https://docs.astral.sh/uv/) (gerenciador de pacotes do projeto)

## Como executar

```bash
# Instalar dependências
uv sync

# Executar o servidor (transporte stdio)
uv run server.py
```

Para conectar a um cliente MCP (ex.: Claude Desktop), configure o servidor apontando para o comando acima. Também é possível inspecionar com:

```bash
uv run mcp dev server.py
```

## Estrutura

```
.
├── server.py        # Servidor MCP (tools, resources e prompts)
├── triagens.json    # Triagens registradas (persistência local)
├── pyproject.toml   # Dependências e metadados do projeto
└── src/aula_mcp/    # Pacote do projeto
```

## Lint

```bash
uv run ruff check .
```
