# 25 Skills Gratuitas para o Claude Code

Curadoria testada de skills gratuitas que transformam o Claude Code de assistente genérico em ferramenta de produção. Cada skill aqui foi selecionada, testada e organizada por categoria — sem lixo, sem hype.

> **Por que essa curadoria existe?** Porque existem centenas de skills soltas pela internet e a maioria é ruído. Aqui estão só as que realmente mudam o jogo.

---

## Instalação Rápida

```bash
# 1. Clone o repositório
git clone https://github.com/betinhapotter/skills-da-jaya.git

# 2. Copie as skills que quiser para o seu projeto
cp skills-da-jaya/*.skill seu-projeto/.claude/skills/

# 3. Para os ZIPs (pacotes completos), extraia primeiro
unzip skills-da-jaya/superpowers-main.zip -d seu-projeto/.claude/skills/
unzip skills-da-jaya/token-optimizer-main.zip -d seu-projeto/.claude/skills/
unzip skills-da-jaya/ui-ux-pro-max-skill-main.zip -d seu-projeto/.claude/skills/
```

Ou manualmente: baixe o ZIP deste repo, extraia e coloque os arquivos `.skill` em `.claude/skills/` do seu projeto. O Claude ativa automaticamente quando precisar.

---

## Skills Incluídas

### 🤖 Produtividade e Agentes

Skills que fazem o Claude trabalhar com método, não com achismo.

| Skill | O que faz | Origem |
|-------|-----------|--------|
| **brainstorming** | Sessão visual estruturada de ideação antes de qualquer projeto | [Superpowers](https://github.com/obra/superpowers) |
| **dispatching-parallel-agents** | Dispara múltiplos agentes ao mesmo tempo — 30 min viram 5 | [Superpowers](https://github.com/obra/superpowers) |
| **writing-plans** | Cria plano detalhado e aguarda aprovação antes de executar | [Superpowers](https://github.com/obra/superpowers) |
| **executing-plans** | Executa planos complexos passo a passo com rastreamento de progresso | [Superpowers](https://github.com/obra/superpowers) |
| **subagent-driven-development** | Organiza times de agentes especializados para projetos grandes | [Superpowers](https://github.com/obra/superpowers) |
| **systematic-debugging** | Debug metódico e estruturado — encontra e resolve erros com consistência | [Superpowers](https://github.com/obra/superpowers) |
| **verification-before-completion** | Antes de entregar, o Claude verifica o próprio trabalho | [Superpowers](https://github.com/obra/superpowers) |
| **stop-slop** | Detecta texto genérico de IA e força respostas diretas e precisas | [Stop Slop](https://github.com/hvpandya/stop-slop) |

### 🎨 Design e Visual

| Skill | O que faz | Origem |
|-------|-----------|--------|
| **ui-ux-pro-max** | 50+ estilos visuais e 161 paletas de cores prontas para usar | [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| **banner-design** | Briefings e banners para redes sociais em qualquer formato | Incluída no pacote UI/UX |
| **brand** | Sistema completo de identidade de marca — cores, tipografia, voz, assets | Incluída no pacote UI/UX |
| **design-system** | Tokens de design, componentes e geração de slides | Incluída no pacote UI/UX |
| **canvas-design** | Arte visual profissional em PNG e PDF direto no Claude | Incluída no pacote UI/UX |

### 📄 Documentos

Skills nativas do Claude Code (Anthropic). Já vêm instaladas.

| Skill | O que faz |
|-------|-----------|
| **pdf** | Lê, analisa, resume e processa qualquer PDF |
| **pptx** | Cria e edita apresentações PowerPoint completas |
| **docx** | Cria e edita documentos Word |
| **xlsx** | Lê, analisa e processa planilhas Excel |

### 💰 Tokens e Custo

| Skill | O que faz | Origem |
|-------|-----------|--------|
| **token-optimizer** | Audita uso de tokens, detecta desperdício e mostra economia em dólar | [Token Optimizer](https://github.com/alexgreensh/token-optimizer) |
| **token-coach** | Coach em tempo real de eficiência de contexto | [Token Optimizer](https://github.com/alexgreensh/token-optimizer) |

### 📱 Conteúdo e Marketing

Skills focadas em criação de conteúdo, pesquisa e produção para redes sociais.

| Skill | O que faz |
|-------|-----------|
| **transcription** | Whisper API + ffmpeg + yt-dlp — transcreve áudio/vídeo com suporte a chunks >25MB, gera SRT/VTT/JSON |
| **ia-trends-researcher** | Pipeline de busca em 5 camadas (notícias, X, GitHub, arxiv, comunidades) + síntese de ângulos |
| **humanizar-texto** | 12 técnicas específicas anti-IA com checklist final validável |
| **calendario-instagram-notion** | Schema completo do database Notion via MCP + geração de hooks por fórmula |
| **analise-anuncios** | Framework de 3 dimensões (copy/criativo/estratégia) + relatório de inteligência competitiva |
| **pesquisa-contexto** | Pesquisa em 5 camadas com critérios de validação + fontes BR e internacionais |

### 🧠 Autoconhecimento e Contexto para IA

| Skill | O que faz |
|-------|-----------|
| **self-md** | Constrói seu Self.md — um design system pessoal com 8 camadas e 40 perguntas profundas que gera um arquivo de contexto rico para qualquer IA te entender de verdade |

---

## Estrutura do Repositório

```
skills-da-jaya/
├── *.skill                         # Skills avulsas (copiar direto para .claude/skills/)
├── superpowers-main.zip            # Pacote completo de produtividade (8 skills)
├── token-optimizer-main.zip        # Pacote de otimização de tokens (2 skills)
└── ui-ux-pro-max-skill-main.zip    # Pacote completo de design (5 skills)
```

---

## Repositórios Fonte

Crédito aos autores originais:

| Pacote | Autor | Link |
|--------|-------|------|
| Superpowers | obra | [github.com/obra/superpowers](https://github.com/obra/superpowers) |
| Stop Slop | Hardik Pandya | [github.com/hvpandya/stop-slop](https://github.com/hvpandya/stop-slop) |
| UI/UX Pro Max | nextlevelbuilder | [github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| Token Optimizer | Alex Green | [github.com/alexgreensh/token-optimizer](https://github.com/alexgreensh/token-optimizer) |

---

## Licença

Este repositório é uma curadoria de skills gratuitas e open source. Cada skill mantém a licença original do seu autor. Consulte os repositórios fonte para detalhes.
