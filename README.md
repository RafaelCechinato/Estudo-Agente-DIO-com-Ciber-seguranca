# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira. Agora ele também entende de **segurança**: revisa o seu código, ajuda a testar e a montar uma trilha em cibersegurança.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

### 📚 Estudos e carreira

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

### 🔐 Segurança

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Revisa código, configurações (Docker, Kubernetes, Terraform, nginx, CI/CD) e alterações (PRs) como um especialista em segurança, e ensina você a enxergar cada falha | "Esse código está seguro?" |
| [Testes de segurança](skills/security-testing/SKILL.md) | Ajuda você a testar a segurança do seu projeto e a provar, com testes, que uma correção funcionou | "Como eu provo que corrigi essa falha?" |
| [Trilha de cibersegurança](skills/cybersecurity-path/SKILL.md) | Monta uma trilha de estudos em cibersegurança, com prática e entregáveis | "Quero começar em cibersegurança, por onde vou?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 🔐 Como o agente cuida da segurança

Nas skills de segurança, o DIO Agent age como **professor**, e não como um scanner que despeja uma lista de problemas.

- **Ele pergunta antes de responder.** Para ajudar de verdade, o agente precisa entender o contexto: para que serve o código, onde ele roda, se está exposto à internet, se a chave que aparece é real ou de exemplo. Por isso a primeira resposta costuma ser uma pergunta. Quanto mais contexto você der de início, mais certeira será a ajuda.
- **Ele guia, em vez de entregar.** O agente aponta onde olhar, faz perguntas para você descobrir a falha e só depois mostra a correção, lado a lado. O objetivo é você aprender a reconhecer o problema sozinho.
- **Ele avalia sempre do mesmo jeito.** Cada achado vem em um formato fixo, com **impacto**, **probabilidade** e **severidade** (Crítica, Alta, Média ou Baixa), e no fim você recebe um placar. Assim dá para comparar um projeto com outro.
- **Ele olha cada mudança antes da produção.** Traga um pull request ou um diff e o agente ajuda a revisar o que mudou, como no DevSecOps, e dá uma recomendação justificada de merge.
- **Ele só trabalha com o que é seu.** O agente não escaneia sistemas, não ajuda a invadir nada de terceiros e não escreve ataques prontos. A prática de segurança acontece no seu código ou em laboratórios feitos para treinar.

### ⚠️ Antes de colar um código ou uma configuração

- **Não cole senhas, chaves ou tokens reais.** Troque por valores de exemplo (como `sk_live_FAKE123`). Se você colar uma chave real sem querer, revogue e gere outra.
- Se o agente pedir mais contexto, responda com calma. Uma pergunta bem escolhida vale mais do que uma resposta rápida.
- Lembre que o agente **ajuda você a pensar** sobre segurança, mas não substitui uma revisão profissional em sistemas críticos.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**🛡️ Análise de vulnerabilidades**

```
Quero uma revisão de segurança.
- O que estou enviando: [código, Dockerfile, docker-compose, Terraform, configuração do nginx, pipeline de CI/CD ou um pull request]
- Para que serve: [ex: projeto de estudo, portfólio, algo que vai para produção]
- Onde vai rodar: [ex: só na minha máquina, numa VPS pública, na nuvem]
- O que me deixa inseguro: [ex: o login, o upload, a configuração do banco, ainda não sei]
- Material: [cole o código ou a configuração, trocando senhas e chaves reais por exemplos]
```

**🧪 Testes de segurança**

```
Quero testar a segurança do meu projeto.
- O que quero proteger ou provar: [ex: que o usuário A não acessa dados do usuário B, que corrigi uma falha]
- Linguagem e ferramenta de testes: [ex: Node com Jest, Python com PyTest]
- O projeto é meu e roda: [ex: só localmente, em um ambiente de homologação meu]
- Já tenho testes: [sim, não, alguns]
```

**🧗 Trilha de cibersegurança**

```
Quero montar uma trilha de estudos em cibersegurança.
- Meu objetivo: [ex: mudar de carreira, primeira vaga, escrever código mais seguro, ainda estou explorando]
- O que já sei: [programação, redes, Linux, nada ainda]
- Tempo disponível: [ex: 5 horas por semana]
- O que mais me atrai: [ex: construir software seguro, defender e monitorar, testes de invasão, nuvem, ainda não sei]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe (a DIO e segurança básica)
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
│   ├── vulnerability-analysis/   Inclui o README.md e os cenários de teste
│   ├── security-testing/
│   └── cybersecurity-path/
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

Se mexer nas skills de segurança, rode os cenários de [`TEST-SCENARIOS.md`](skills/vulnerability-analysis/TEST-SCENARIOS.md) para conferir se o agente continua perguntando antes de responder, guiando em vez de entregar e registrando os achados no formato padrão.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀