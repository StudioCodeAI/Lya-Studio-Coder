<div align="center">

<a href="https://studiocodeai.github.io/Lya-Studio-Coder/index.html"><img src="assets/lya-logo.jpg" alt="Site oficial do Lya Studio Coder" width="200"></a>

# Lya Studio Coder

### Seu workspace de desenvolvimento com IA: escolha o modelo, coordene os agentes e revise o trabalho.

[Baixar para Windows](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR) · [Site oficial](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)

[English](README.en.md) · Português

</div>

---

O Lya Studio Coder reúne editor de código, vários provedores de IA, inferência local, orquestração de agentes, memória de longo prazo e ferramentas de desenvolvimento em um único workspace desktop para Windows.

<div align="center">
<img src="assets/screenshots/tela-geral.jpg" alt="Visão geral real do workspace do Lya Studio Coder" width="1000">
</div>

- Edite, use o terminal, escolha modelos e acompanhe agentes no mesmo workspace.
- Escolha um provedor hospedado compatível ou um motor de inferência local para cada fluxo.
- Deixe o COSMOS coordenar agentes especializados e revise as mudanças antes de aplicá-las.
- Reaproveite conhecimento do projeto com a memória Core5.

## Quatro produtos, quatro fluxos de trabalho

Os produtos se sobrepõem em alguns recursos, mas foram concebidos para fluxos de trabalho principais diferentes. A disponibilidade varia conforme plano, conta, extensões e configuração.

| Produto | Foco principal | Modelos e ferramentas | Destaque |
|---|---|---|---|
| **Visual Studio Code** | Editor e ambiente de desenvolvimento extensível | Copilot e outros ambientes de agentes; provedores de modelos e modelos locais por integrações e extensões compatíveis | Ecossistema amplo de editor e extensões |
| **Google Antigravity** | Plataforma de desenvolvimento centrada em agentes | Agentes Antigravity, servidores MCP, skills, regras e plugins | Agentes e tarefas de várias etapas no centro do fluxo |
| **Claude Desktop** | Assistente desktop com conectores e extensões desktop | Claude, conectores remotos e extensões MCP locais; fluxos de programação também podem usar Claude Code | Conecta o Claude a ferramentas locais e serviços externos por MCP |
| **Lya Studio Coder** | IDE desktop nativa com workspace multiagente | APIs hospedadas compatíveis, motores locais como Ollama e llama.cpp, e CLIs de agentes compatíveis | Orquestração COSMOS, memória Core5, execução Core6 e mudanças revisáveis em uma IDE |

A proposta do Lya é reunir escolha de modelos e coordenação de agentes no workspace de desenvolvimento. O comparativo descreve o fluxo principal de cada produto; não afirma que as outras plataformas não tenham agentes, extensões, modelos locais ou escolha de modelos.

| Capacidade | VS Code | Antigravity | Claude Desktop | Lya Studio Coder |
|---|---|---|---|---|
| Editor de código integrado | Sim | Sim | Assistente desktop; programação também via Claude Code | Sim |
| Várias integrações de modelos | Copilot, BYOK e integrações compatíveis | Varia conforme superfície e conta | Assistente Claude e conectores MCP | Vários provedores e APIs compatíveis |
| Fluxo com modelo local | Por provedores ou extensões compatíveis | Ferramentas locais e MCP; modelos disponíveis variam | Extensões MCP locais; inferência fornecida pelo Claude | Integrações Ollama e llama.cpp |
| Coordenação de agentes | Depende do ambiente de agente e das extensões | Fluxos centrados em agentes | Agentes Claude e ferramentas conectadas | COSMOS coordena até quatro Stars |
| Memória de longo prazo | Depende de extensões e do ambiente | Integrações e contexto configurado | Projetos, conectores e extensões desktop | Motor e ferramentas de memória Core5 |
| Execução de ferramentas | Depende do ambiente e extensões | Ferramentas nativas, MCP, skills e permissões | Conectores e extensões desktop | Kernel Core6, ferramentas MCP, sandbox e controles da orquestração |
| Revisão de mudanças dos agentes | Depende do fluxo | Depende das permissões e do fluxo | Depende da ferramenta e do fluxo | Trabalho isolado com etapa de revisão antes de aplicar |

Fontes oficiais: [modelos e ambientes de agentes do VS Code](https://code.visualstudio.com/features/models), [provedores e modelos locais no VS Code](https://code.visualstudio.com/docs/agent-customization/model-providers), [recursos do Antigravity](https://antigravity.google/docs/features/), [MCP no Antigravity](https://antigravity.google/docs/mcp/), [MCP local no Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) e [conectores do Claude](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities).

## Por que desenvolvedores escolhem o Lya

### Core5: memória de longo prazo

Core5 preserva conhecimento duradouro para agentes de IA. As memórias são arquivos Markdown estruturados, podem ter escopo global ou por projeto e são recuperadas por busca híbrida textual e vetorial.

Clientes compatíveis acessam o Core5 por MCP para carregar contexto da sessão, buscar memórias, ler um registro ou salvar conhecimento duradouro. Core5 é a camada de memória, não um modelo de IA.

O ecossistema Lya inclui um serviço Core5 MCP independente e uma capacidade de memória Core5 V2 integrada ao Lya Studio Coder. São componentes relacionados da arquitetura de memória.

### Core6: ferramentas e execução

Core6 é um kernel determinístico de execução baseado em plugins. Ele expõe ferramentas tipadas por MCP e conecta ferramentas à arquitetura de memória. Não raciocina nem substitui o modelo: o agente conectado decide o que pedir para o Core6 executar.

Dentro do Lya Studio Coder, as chamadas às ferramentas Core6 passam pelo sandbox do workspace e pelos modos de orquestração da IDE.

### COSMOS: uma equipe de agentes

COSMOS planeja e coordena o trabalho entre agentes especializados chamados Stars. Conforme a tarefa e os provedores configurados, pode encaminhar trabalho para modelos via API, motores locais ou CLIs de agentes compatíveis.

O Lya Studio Coder suporta até quatro agentes em paralelo. Eles podem trabalhar em cópias isoladas do projeto, e você pode revisar as mudanças propostas e a autoria antes de aplicá-las.

### CURE: recuperação informada pela memória

O CURE acompanha fluxos compatíveis de chat, editor, build e execução para identificar falhas recorrentes. Pode apresentar diagnósticos e mitigações já registradas no Core5 para ajudar o agente a se recuperar.

### Use o modelo adequado para a tarefa

Conecte provedores compatíveis, como Claude, GPT, Gemini, DeepSeek, NVIDIA e outras APIs. Para inferência local, configure motores como Ollama ou llama.cpp.

Os modelos disponíveis dependem do acesso ao provedor, das credenciais, do hardware e da versão do Lya. Escolha a integração que se encaixa na tarefa.

## Local-first, com clareza sobre os dados

O Lya Studio Coder é um aplicativo desktop para Windows com fluxos de desenvolvimento local, opções de inferência local, recursos de memória local e credenciais de provedores criptografadas no dispositivo.

- **Modelo local:** as solicitações vão para o motor local configurado.
- **API hospedada:** prompts e contexto relevante são enviados ao provedor escolhido, conforme os termos dele.
- **Sincronização opcional na nuvem:** apenas os recursos de sincronização configurados usam seu serviço de nuvem.
- **Mudanças dos agentes:** revise o trabalho proposto antes de aplicá-lo. O modo Planejar impede alterações no projeto enquanto estiver ativo.
- **Credenciais:** LSCode Keychain armazena chaves de provedores criptografadas no dispositivo.
- **Ferramentas:** operações de arquivo no workspace estão sujeitas ao sandbox e aos controles de orquestração da IDE.

Local-first não significa que todos os fluxos funcionem offline. Modelo, servidores MCP e sincronização opcional determinam por onde os dados passam.

## Veja o Lya em ação

| Editor e diagnósticos | Workspace multiagente COSMOS |
|---|---|
| <img src="assets/screenshots/editor.png" alt="Editor do Lya Studio Coder" width="420"> | <img src="assets/screenshots/cosmos.png" alt="Workspace multiagente COSMOS" width="420"> |

| Memória Core5 | Provedores e modelos locais |
|---|---|
| <img src="assets/screenshots/memoria.png" alt="Interface de memória Core5" width="420"> | <img src="assets/screenshots/provedores.png" alt="Configurações dos provedores" width="420"> |

| Loja de skills e linguagens | Publicação e distribuição |
|---|---|
| <img src="assets/screenshots/skills.png" alt="Loja de skills e linguagens" width="420"> | <img src="assets/screenshots/publisher.png" alt="Painel de publicação do Lya Publisher" width="420"> |

[Explore a galeria completa e as demonstrações no site oficial](https://studiocodeai.github.io/Lya-Studio-Coder/index.html).

## Pronto para o trabalho de desenvolvimento

- Editor Monaco com navegação, diagnósticos, diff do Git e edição assistida por IA
- Explorador de arquivos, busca, terminal integrado, build, execução e suporte a depuração
- Missões COSMOS, Stars paralelas, ferramentas MCP, mudanças revisáveis e retomada de missões
- Provedores hospedados, motores locais e CLIs de agentes compatíveis
- Interface de memória e ferramentas de memória de longo prazo Core5
- Cliente e servidor MCP, skills, gramáticas, snippets, temas e temas de ícones
- Interface traduzida para português, inglês, espanhol, alemão, francês, japonês, coreano, russo e chinês

Veja a lista completa em [Funcionalidades](docs/FUNCIONALIDADES.md).

## Comece a usar

### Instalar pelo WinGet

~~~powershell
winget install StudioCodeAI.LyaStudioCoder
~~~

Ou instale por [GitHub Releases](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest), pela [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR) ou pelo [portal de download Azure](https://black-rock-023c8940f.6.azurestaticapps.net).

- [Quick Start](docs/QUICK_START.md)
- [Guia de instalação](docs/INSTALACAO.md)
- [Manual do usuário](docs/manual.html)
- [Referência de funcionalidades](docs/FUNCIONALIDADES.md)
- [Changelog](CHANGELOG.md)

O Lya Studio Coder tem como alvo atual Windows 10/11 x64. Consulte o guia de instalação para os requisitos atuais.

## Mais recursos

- [Página oficial do produto](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)
- [Diagrama de arquitetura](docs/ARQUITETURA-LYA-STUDIO-CODER.drawio)
- [Lya Publisher no manual](docs/manual.html#publisher)
- [Comunidade e FAQ](COMMUNITY.md)
- [Fazer uma pergunta](https://github.com/StudioCodeAI/Lya-Studio-Coder/discussions/new?category=q-a)
- [Sugerir uma funcionalidade](https://github.com/StudioCodeAI/Lya-Studio-Coder/discussions/new?category=feature-ideas)
- [Relatar um problema](https://github.com/StudioCodeAI/Lya-Studio-Coder/issues/new/choose)
- [Ko-fi](https://ko-fi.com/lyastudiocoder)

## Distribuição e licença

O Lya Studio Coder é software proprietário, gratuito para baixar, uso pessoal e avaliação. O código-fonte não está incluído neste repositório. Os instaladores oficiais são distribuídos pelo [GitHub Releases](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases), pela [Microsoft Store](https://apps.microsoft.com/detail/9nrw0dwtw9z8?hl=pt-BR&gl=BR) e pelo [portal de download Azure](https://black-rock-023c8940f.6.azurestaticapps.net). Consulte a [LICENSE](LICENSE).

---

<div align="center">

[Baixar a versão mais recente](https://github.com/StudioCodeAI/Lya-Studio-Coder/releases/latest) · [Visitar o site oficial](https://studiocodeai.github.io/Lya-Studio-Coder/index.html)

**Um workspace. Seus modelos. Seus agentes. Seu controle.**

[Studio Code AI](https://github.com/StudioCodeAI) · Ponta Grossa, Brasil

</div>

