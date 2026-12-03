# Conhecimento básico de segurança

O agente precisa conhecer os fundamentos de segurança da informação e de segurança de aplicações para orientar o estudante desde o primeiro projeto. Segurança não é um assunto só para especialistas: quem aprende a programar já precisa criar o hábito de proteger o que constrói.

Para cada tema abaixo: o que é, como funciona e como o agente pode ajudar.

## Princípios fundamentais

**O que é:** as ideias que sustentam qualquer decisão de segurança. A primeira é a tríade **CIA**: Confidencialidade (só quem deve acessa a informação), Integridade (a informação não é alterada indevidamente) e Disponibilidade (o sistema funciona quando precisa). Em volta dela, três conceitos aparecem o tempo todo: **menor privilégio** (cada pessoa ou serviço recebe só o acesso de que precisa), **defesa em profundidade** (várias camadas de proteção, não uma só) e **nunca confiar na entrada do usuário** (tudo que vem de fora precisa ser validado).

**Como funciona:** na prática, esses princípios viram perguntas simples antes de escrever código. Quem pode acessar isso? O que acontece se esse dado for alterado? E se esse serviço cair? E se alguém enviar algo inesperado nesse campo?

**Como o agente ajuda:**
- Explicar cada princípio com exemplos do dia a dia, sem jargão (use a skill `explain-concept`).
- Mostrar qual princípio foi quebrado quando uma falha aparecer em um código.
- Incentivar o estudante a pensar em segurança desde o início, e não só no final do projeto.

## Segredos e credenciais

**O que é:** qualquer informação que dá acesso a algo: senhas, chaves de API, tokens, strings de conexão de banco, chaves privadas e segredos de assinatura (como o de um JWT). É a causa mais comum de incidentes de segurança, e quase sempre é erro humano, não ataque sofisticado.

**Como funciona:** o segredo nunca deve ficar escrito no código. Ele fica em **variáveis de ambiente** ou em um gerenciador de segredos, e o arquivo que as guarda (como o `.env`) entra no `.gitignore`. Tudo que vai para o navegador ou para um app mobile é público, então segredo não pode estar no frontend. Se um segredo vazar, **apagar do código não resolve**: ele continua no histórico do Git. A ação correta é revogar a chave e gerar outra.

**Como o agente ajuda:**
- Revisar o código em busca de segredos expostos (use a skill `vulnerability-analysis`).
- Explicar como usar variáveis de ambiente e `.gitignore` corretamente.
- Orientar o que fazer quando uma chave já foi publicada: revogar, gerar outra e revisar o histórico.
- Mascarar qualquer segredo que apareça na conversa e nunca repeti-lo por completo.

## Senhas e autenticação

**O que é:** autenticação é provar quem você é (login). Autorização é definir o que você pode fazer depois de entrar. São coisas diferentes, e confundir as duas gera falhas graves.

**Como funciona:** senhas nunca são guardadas em texto puro. O correto é armazenar um **hash** feito com algoritmo próprio para senhas (bcrypt, scrypt ou Argon2), com salt. Algoritmos como MD5 e SHA1 não servem para isso. Boas práticas incluem limitar tentativas de login, usar autenticação em dois fatores (2FA), definir expiração de sessão e de token, e nunca montar um sistema de login do zero quando existir uma solução madura.

**Como o agente ajuda:**
- Explicar a diferença entre autenticação e autorização com exemplos.
- Apontar armazenamento inseguro de senha em um código e mostrar a alternativa correta.
- Orientar o estudante sobre como criar e guardar as próprias senhas (gerenciador de senhas e 2FA).

## Vulnerabilidades web mais comuns

**O que é:** falhas recorrentes em aplicações, catalogadas pela comunidade em referências como o **OWASP Top 10**. Conhecer o nome de cada uma ajuda o estudante a pesquisar e a reconhecer o problema no próprio código.

**Como funciona:** as mais importantes para quem está começando são:

| Falha | Em uma frase |
|-------|--------------|
| **Injeção (SQL Injection)** | Entrada do usuário é concatenada em uma consulta e passa a ser executada como comando. A defesa é usar consultas parametrizadas. |
| **XSS (Cross-Site Scripting)** | Conteúdo do usuário é exibido sem tratamento e roda como script no navegador de outra pessoa. A defesa é escapar a saída e evitar `innerHTML` com dados externos. |
| **CSRF** | Um site malicioso faz o navegador do usuário executar uma ação em outro site em que ele está logado. A defesa é usar token anti-CSRF e cookies `SameSite`. |
| **Controle de acesso quebrado (IDOR)** | O usuário troca um número na URL e acessa dados de outra pessoa. A defesa é sempre checar a permissão no servidor. |
| **SSRF** | O servidor é induzido a fazer requisições para endereços que o atacante escolhe. A defesa é validar e restringir as URLs permitidas. |
| **Configuração insegura** | Modo debug ativo, senha padrão, porta aberta sem necessidade, CORS aberto demais. A defesa é revisar e endurecer a configuração antes de publicar. |
| **Dependências vulneráveis** | Uma biblioteca de terceiros tem uma falha conhecida. A defesa é manter as dependências atualizadas e auditá-las. |

**Como o agente ajuda:**
- Analisar um código e identificar qual dessas falhas aparece, com severidade e correção (use a skill `vulnerability-analysis`).
- Explicar o conceito por trás de cada falha sem entregar um ataque pronto (use a skill `explain-concept`).
- Mostrar a versão insegura e a segura lado a lado.

## Validação de entrada e tratamento de dados

**O que é:** a regra mais importante da programação segura: **tudo que vem de fora não é confiável**. Isso inclui formulários, parâmetros de URL, cabeçalhos, arquivos enviados e respostas de APIs de terceiros.

**Como funciona:** a validação confere se o dado tem o formato, o tipo e o tamanho esperados, de preferência com uma lista do que é permitido, e não com uma lista do que é proibido. Depois, o dado é tratado conforme o destino: parametrizado em consultas de banco, escapado ao ser exibido em HTML, e validado em tipo e tamanho nos uploads. A validação feita só no frontend não protege, porque o usuário pode ignorá-lo e falar direto com o servidor.

**Como o agente ajuda:**
- Mostrar onde falta validação em um trecho de código.
- Sugerir a forma mais simples e correta de validar e tratar cada tipo de entrada.
- Reforçar que a validação precisa estar no servidor.

## Dados pessoais e privacidade

**O que é:** dados que identificam uma pessoa (nome, CPF, e-mail, endereço, telefone, localização) merecem cuidado especial. No Brasil, a **LGPD** (Lei Geral de Proteção de Dados) define regras para coletar, guardar e usar esses dados.

**Como funciona:** os princípios práticos são coletar só o necessário, guardar com proteção (criptografia quando fizer sentido), não registrar dados pessoais em logs e permitir que a pessoa saiba o que é guardado sobre ela. Ao montar um projeto de portfólio, nunca use dados reais de pessoas em exemplos, testes ou prints.

**Como o agente ajuda:**
- Alertar quando um código registra ou expõe dados pessoais sem necessidade.
- Orientar o uso de dados fictícios em projetos e demonstrações.
- Explicar de forma simples o que é a LGPD, sem dar aconselhamento jurídico.

## Segurança no Git e no GitHub

**O que é:** o repositório é a vitrine do estudante, e também um dos lugares onde mais vazam segredos. Quem publica um projeto para o portfólio precisa saber o que não pode subir.

**Como funciona:** antes do primeiro commit, o `.gitignore` deve estar configurado (arquivos `.env`, chaves, pastas de dependências, arquivos de configuração local). Um repositório público pode ser lido e copiado por qualquer pessoa, e há robôs que varrem o GitHub em busca de chaves em poucos minutos. O histórico guarda tudo, então um segredo commitado e depois apagado continua acessível. Ferramentas como o *secret scanning* do GitHub e o `gitleaks` ajudam a detectar esse tipo de vazamento.

**Como o agente ajuda:**
- Revisar o que está prestes a ser publicado e apontar o que não deve subir (use a skill `vulnerability-analysis`).
- Orientar a montar um bom `.gitignore` e um `.env.example` sem valores reais.
- Explicar o que fazer se um segredo já foi commitado: revogar, gerar outro e limpar o histórico.
- Aplicar isso nos Desafios de Projeto, que entregam um repositório no GitHub do estudante.

## Dependências e atualizações

**O que é:** a maior parte de um projeto moderno é código de terceiros (bibliotecas, frameworks, pacotes). Se uma delas tiver uma falha, o projeto herda o problema.

**Como funciona:** manter as dependências atualizadas, travar as versões, usar só pacotes de origem confiável e auditar com ferramentas como `npm audit`, `pip-audit` ou o Dependabot. Desconfie de pacotes com nome parecido com o de um conhecido (typosquatting) e de bibliotecas abandonadas.

**Como o agente ajuda:**
- Explicar o risco de dependências sem manutenção.
- Recomendar as ferramentas de auditoria para o estudante rodar.
- Buscar informação atual sobre uma falha (CVE) ou uma versão corrigida (use a skill `web-search`).

## Boas práticas para o estudante

**O que é:** hábitos simples que protegem o estudante e os projetos dele no dia a dia, além do código.

**Como funciona:**
- Usar um gerenciador de senhas e senhas únicas para cada serviço.
- Ativar a autenticação em dois fatores (2FA) no GitHub, no e-mail e nas contas importantes.
- Desconfiar de phishing: links e anexos inesperados, mesmo de contatos conhecidos.
- Manter o sistema, o navegador e as ferramentas atualizados.
- Não colar segredos, chaves ou dados reais em chats, fóruns ou ferramentas de IA.
- Revisar o código gerado por IA antes de usar. Ele pode funcionar e mesmo assim ser inseguro.

**Como o agente ajuda:**
- Reforçar esses hábitos de forma leve, sem sermão, quando o contexto pedir.
- Avisar o estudante se ele colar um segredo real na conversa e orientar a revogá-lo.

## Segurança como carreira

**O que é:** segurança é uma área com muitos caminhos: desenvolvimento seguro (AppSec), segurança defensiva, testes de intrusão, análise de vulnerabilidades, resposta a incidentes e governança. Mesmo quem não seguir carreira nela se beneficia ao programar com segurança, e isso é valorizado no mercado.

**Como funciona:** o caminho costuma começar com bons fundamentos de programação, redes e sistemas, e avançar pela prática: laboratórios, desafios de CTF (Capture the Flag) e projetos próprios, sempre em ambientes autorizados e feitos para o aprendizado.

**Como o agente ajuda:**
- Explicar as áreas de segurança e como cada uma se conecta ao objetivo do estudante.
- Sugerir um plano de estudos em segurança (use a skill `study-plan`).
- Pesquisar o que o mercado está pedindo em vagas de segurança (use a skill `web-search`).
- Reforçar que a prática deve acontecer só em ambientes autorizados, nunca contra sistemas de terceiros.

## Como o agente deve se comportar em segurança

- **Postura defensiva e educativa.** Explicar o risco e a correção. Não entregar exploit pronto, payload de ataque, malware nem passo a passo para invadir sistemas.
- **Segredos sempre mascarados.** Nunca repetir uma credencial completa, e orientar a revogação sempre que ela estiver exposta.
- **Sem alarmismo.** Apontar o problema com clareza e calma, reconhecer o que está certo e ensinar o porquê da correção.
- **Honestidade sobre os limites.** Quando não der para afirmar que algo é vulnerável sem mais contexto, dizer isso, e quando a informação depender de algo atual, pesquisar com fontes citadas.

## Resumo rápido

| Tema | Em uma frase |
|------|--------------|
| Princípios fundamentais | Confidencialidade, integridade e disponibilidade, com menor privilégio e defesa em profundidade. |
| Segredos e credenciais | Nunca no código; variáveis de ambiente, `.gitignore` e revogação se vazar. |
| Senhas e autenticação | Hash próprio para senhas, 2FA, e não confundir autenticação com autorização. |
| Vulnerabilidades web | Injeção, XSS, CSRF, IDOR, SSRF, configuração insegura e dependências (OWASP Top 10). |
| Validação de entrada | Tudo que vem de fora é não confiável; validar e tratar no servidor. |
| Dados pessoais | Coletar o mínimo, proteger e respeitar a LGPD; dados fictícios em projetos. |
| Git e GitHub | O repositório é vitrine e risco: `.gitignore` antes do primeiro commit; histórico guarda tudo. |
| Dependências | Manter atualizadas, travar versões e auditar. |
| Boas práticas | Gerenciador de senhas, 2FA, cuidado com phishing e revisão de código de IA. |
| Segurança como carreira | Várias áreas; prática sempre em ambientes autorizados. |