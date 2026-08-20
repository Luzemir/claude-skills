# Claude Code Skills

Colecao de skills personalizadas para o [Claude Code](https://claude.ai/code).

## Skills Disponiveis

### `/balancete`
Analisa balancetes contabeis (PDF/imagem), extrai dados automaticamente, calcula indicadores financeiros e gera um relatorio HTML interativo com graficos e recomendacoes para clientes leigos em contabilidade.

**Uso:**
```
/balancete caminho/do/arquivo.pdf
```

**O que faz:**
- Extrai dados de PDFs (texto ou imagem)
- Calcula 12 indicadores financeiros (margem, carga tributaria, liquidez, etc.)
- Gera alertas inteligentes (positivos, atencao, perigo)
- Cria HTML com 8 graficos interativos (Chart.js)
- Exporta para PDF com um clique
- Nomeia automaticamente: `balancete_[MMAAAA]_[cliente].html`

## Como Instalar

Clone este repositorio na pasta de skills pessoais do Claude Code:

```bash
# Remove a pasta skills existente (faca backup se necessario)
# e clona o repo no lugar
git clone https://github.com/Luzemir/claude-skills.git ~/.claude/skills
```

Ou copie skills individuais para `~/.claude/skills/`.

## Estrutura

```
skills/
  balancete/
    SKILL.md        # Instrucoes da skill
    template.html   # Template HTML de referencia
  README.md
```

## Licenca

Uso livre. Compartilhe e adapte como quiser.
