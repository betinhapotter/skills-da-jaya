# Self.md — Design System Pessoal para IA

> *"Você não explica quem é toda vez que abre um projeto. O Self.md faz isso por você."*

---

## O que é

O **Self.md** é um arquivo de contexto rico sobre você — gerado a partir de 40 perguntas profundas organizadas em 8 camadas de profundidade.

Não é um formulário. Não é um perfil de rede social.

É o **`.env` da sua identidade** — uma vez criado, você injeta em qualquer sistema de IA e ela já sabe com quem está falando, como você pensa, o que quer e como prefere ser tratado.

Sem Self.md → cada conversa começa do zero, você perde turnos calibrando contexto.  
Com Self.md → o agente já parte do seu DNA. Primeira linha já é execução.

---

## Como usar

### 1. Gere o seu Self.md

Use a skill com Claude e responda as 8 camadas no seu ritmo — pode ser por escrito, em áudio, ou em fragmentos ao longo de sessões diferentes. A IA consolida e entrega o arquivo estruturado em Markdown.

```
"Quero montar meu Self.md"
"Me ajuda a responder essas perguntas sobre mim"
"Tenho umas respostas aqui, consolida pra mim"
```

---

### 2. Use onde a IA estiver

#### Claude.ai / ChatGPT — conversa direta

Cole o conteúdo do Self.md no início da conversa e diga:

```
Leia meu Self.md e use como contexto para tudo que você me responder.

[conteúdo do Self.md aqui]
```

A partir daí, a IA te conhece. Não precisa explicar quem você é de novo.

---

#### Claude Code / Cursor — projetos de código

Salve como `SELF.md` na raiz do projeto, junto com o `CLAUDE.md`:

```
meu-projeto/
├── CLAUDE.md        ← instruções do projeto
├── SELF.md          ← quem você é (Self.md)
└── src/
```

O agente lê automaticamente antes de cada sessão. Zero calibração manual.

---

#### AIOX / projetos multi-agente — uso mais poderoso

No AIOX, cada squad recebe um `system_prompt`. O Self.md vira a **camada base de contexto** injetada em todos os agentes.

```python
# Exemplo: injetando Self.md como contexto base de qualquer agente

with open("SELF.md", "r") as f:
    self_md = f.read()

system_prompt = f"""
{self_md}

---

## Instrução específica deste agente

Você é o BrandCraft. Sua função é...
"""
```

Sem Self.md → BrandCraft, MenteSquad, ContentSquad, instagram-forge começam do zero.  
Com Self.md → todos já sabem quem você é, como pensa, o que tolera e o que não tolera.

---

#### n8n / automações — contexto em workflows

No nó de LLM do n8n, adicione o Self.md como parte do system prompt:

```
{{ $node["ReadSelfMd"].json["content"] }}

---

Agora execute a tarefa: {{ $json["task"] }}
```

Ou armazene o Self.md como variável de ambiente e injete em todos os workflows que envolvem IA.

---

#### API direta — integração em qualquer sistema

```javascript
const selfMd = fs.readFileSync('SELF.md', 'utf8')

const response = await anthropic.messages.create({
  model: 'claude-sonnet-4-6',
  system: selfMd,
  messages: [
    { role: 'user', content: 'sua tarefa aqui' }
  ]
})
```

---

## Estrutura do Self.md gerado

```markdown
# Self.md — [Nome]
_Este arquivo é meu contexto rico para sistemas de IA. Leia antes de responder._
_v1.0 · [data]_

## Identity Tokens
quem você é, em estado puro — papéis, localização, perfis

## Cognitive Architecture
como você pensa, aprende, decide e processa o mundo

## Objectives & Vision
para onde você está indo — horizonte de 3 anos, projetos, legado

## Operating System
rotinas, ferramentas, padrões de trabalho e energia

## Constraints & Blockers
o que freia, o que sabota, medos ativos

## Relational Field
quem compõe seu sistema — pessoas que energizam e drenam

## Somatic Layer
o que o corpo sabe — práticas, sinais de alinhamento/desalinhamento

## AI Interface
como usar IA de forma eficiente — preferências, aversões, tarefas a delegar

## Living Changelog
data · o que mudou e por quê
```

---

## As 8 camadas de profundidade

| # | Camada | O que captura |
|---|--------|---------------|
| 1 | Identidade operacional | Papéis, rotina, ferramentas, decisão, prazo |
| 2 | Arquitetura mental | Aprendizado, paralisia, genialidade, sabotagem |
| 3 | Objetivos e sonhos | Horizonte 3 anos, projeto adiado, unicidade |
| 4 | Dinheiro e liberdade | Número de liberdade, bloqueios, relação com risco |
| 5 | Motor interno | Combustível real, valores, raiva produtiva, medo ativo |
| 6 | Corpo e epistemologia | Práticas somáticas, sinal de desalinhamento, teoria própria |
| 7 | Relações e sistema | Campo relacional, legado, onde ainda se diminui |
| 8 | Interface com IA | Como delegar, feedback, o que a IA ideal faria proativamente |

---

## Princípios

- **Profundidade > completude** — 3 camadas com honestidade valem mais que 8 rasas
- **Sem julgamento** — qualquer resposta é válida, inclusive "não sei ainda"
- **Sessões múltiplas** — construa ao longo de dias ou semanas
- **Artefato vivo** — versione quando mudar, registre no Living Changelog

---

## Instalação da skill (Superpowers / AIOX)

Baixe o arquivo `.skill` e instale via Superpowers:

```bash
# via CLI do AIOX
aiox skill install self-md.skill

# ou copie a pasta manualmente para o diretório de skills
cp -r self-md-skill/ ~/.aiox/skills/
```

---

## Créditos

Skill criada por **Jaya Roberta**  
[github.com/betinhapotter/skills-da-jaya](https://github.com/betinhapotter/skills-da-jaya)

Shakti Jaya — Terapia Integrativa & Método dos 5 Elementos  
[shaktijaya.com.br](https://www.shaktijaya.com.br)
