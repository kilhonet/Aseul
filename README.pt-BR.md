# Aseul

**Programa gratuito para Windows e macOS que mostra num relance, na barra de tarefas ou na barra de menus, quanto você já usou do Claude, do Codex e de outras IAs.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, a [versão em coreano](README.ko.md) prevalece.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20macOS%2013%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/aseul?lang=pt)

![Tela do Aseul](images/aseul-en.png)

## Visão geral

O Claude e o Codex têm um limite de 5 horas e um limite semanal, e outras IAs têm seus próprios limites semanais ou mensais. Você provavelmente já esbarrou em um deles no meio do trabalho, ou abriu uma página de uso só para ver quanto ainda restava.

O Aseul coloca um **pequeno medidor circular** na barra de tarefas, ao lado do relógio (no macOS, na barra de menus). Um círculo por conta: o anel externo é o uso semanal e o interno, o uso de 5 horas. Cada anel se preenche no sentido horário a partir das 12 horas conforme você usa, e vai do verde ao vermelho à medida que se aproxima do limite. Uma olhada basta para saber se está no limite.

Clique no medidor para abrir a janela de status com o uso exato, o tempo até o próximo reinício, quando você chegará ao limite no ritmo atual e o seu uso nos últimos 7 dias. Fechar a janela deixa o medidor na barra de tarefas, ainda se atualizando.

## Principais recursos

- **Medidor circular** — um anel duplo por conta (externo = semanal, interno = 5 horas). No início, da esquerda para a direita: Claude, Codex, Gemini; você pode mudar a ordem.
- **Cinco faixas de cor** — cada anel é dividido em cinco faixas de 20 %: verde, verde-limão, amarelo, laranja e vermelho. As faixas vazias aparecem esmaecidas, então você sempre vê qual cor vem a seguir.
- **Compatível com várias IAs** — Claude · Codex · Gemini (Windows) · GitHub Copilot · Grok · Cursor · OpenCode Go · MiniMax Code. Se você estiver conectado ao aplicativo que usa, ele aparece sozinho.
- **Login direto** — para Claude e Codex (ChatGPT), faça login no navegador em **Conta**, nas Configurações. O uso aparece mesmo sem o Claude Code ou o Codex instalados e, se você já estiver conectado neles, o Aseul simplesmente lê esse login.
- **Várias contas** — adicione mais contas do Claude e do Codex e veja todas juntas. Cada conta ganha um círculo no medidor e uma seção na janela de status.
- **Atualização automática** — verifica o uso regularmente para mantê-lo em dia, e com mais frequência quando você se aproxima rápido de um limite.
- **Números ao passar o mouse** — passe o mouse sobre o medidor para ver uma linha por conta, como `Claude : 5% / 50%` (5 horas / semanal).
- **Janela de status em forma de relógio** — o arco colorido é quanto você usou e o ponteiro branco, quanto tempo passou. Se a cor estiver à frente do ponteiro, você está gastando mais rápido que o relógio.
- **Previsão do limite** — mostra quando você chegará ao limite no ritmo atual, como **Com folga** ou **Neste ritmo, limite em cerca de 48 min**.
- **Histórico de 7 dias** — um gráfico sempre visível na janela de status, com uma barra por dia mostrando o uso semanal e quanto foi usado naquele dia.
- **Acompanha o tema da barra de tarefas** — numa barra de tarefas clara o medidor fica sobre um painel de LED preto; numa escura aparecem só os anéis. A troca de tema vale na hora. Você também pode escolher a cor de fundo ou arredondar os cantos (Windows).
- **Um medidor em cada monitor** — o medidor também aparece na barra de tarefas do segundo monitor, e a janela de status abre no monitor em que você clica (Windows).
- **Só os serviços que você usa** — os círculos são desenhados apenas para os serviços conectados. Se você usa só o Codex, vê só o círculo do Codex. Você também pode ocultar uma conta que não quer ver ou arrastar os serviços para mudar a ordem.
- **Nove temas** — Sistema · Claro · Escuro · Lavanda · Menta · Sépia · Rosa · Meia-noite · Floresta.
- **Iniciar com o Windows** — liga e desliga nas Configurações. O instalador deixa ligado.
- **22 idiomas** — segue o idioma do sistema, e você pode trocar na hora nas Configurações.

## Download / Instalação

| Tipo | Link |
|---|---|
| Instalador para Windows | [Baixar](https://down.kilho.net/aseul?lang=pt) |
| Portátil para Windows (ZIP) | [Baixar](https://down.kilho.net/aseul?lang=pt&nosetup) |
| macOS (dmg) | [Baixar](https://down.kilho.net/aseul?lang=pt&mac) |

O instalador abre o Aseul assim que termina e liga Iniciar com o Windows. Na versão portátil, descompacte o ZIP e execute `Aseul.exe`. No macOS, abra o dmg e arraste o Aseul para a pasta Aplicativos. As telas e os menus deste documento são da versão para Windows.

## Como usar

### Primeiros passos

1. Execute o Aseul. Em instantes aparece um **medidor circular** na barra de tarefas, logo à esquerda da área de notificação (no macOS, na barra de menus).
2. Se você já estiver conectado a um aplicativo compatível, como **Claude Code**, **Codex** ou **Antigravity** (Gemini), o uso aparece na hora. Se não, a janela de status se abre: clique no botão de configurações na barra de título, vá em **Conta** → **Adicionar**, escolha **Entrar no Claude** ou **Entrar no Codex** e conclua no navegador.
3. Olhe o medidor. O anel externo é o uso semanal e o interno, o de 5 horas. Quanto mais cheio e mais perto do vermelho, menos resta.
4. Para ver os números exatos, **passe o mouse** sobre o medidor ou **clique** nele para abrir a janela de status.
5. Feche a janela de status pelo botão de fechar ou com **Esc**. O medidor continua lá, se atualizando.

### Elementos da tela

**Medidor da barra de tarefas**

| Elemento | Significado |
|---|---|
| Círculos (da esquerda para a direita) | Um por conta (só serviços conectados; a ordem muda na janela de status). Um círculo vazio quando não há nada para mostrar |
| Anel externo | Uso semanal (mensal nos serviços com limite mensal, como o Copilot) |
| Anel interno | Uso de 5 horas (só em serviços com limite de 5 horas) |
| Cor do anel | 0–20 % verde, 20–40 % verde-limão, 40–60 % amarelo, 60–80 % laranja, 80–100 % vermelho |
| Passar o mouse | `% de 5 horas / % semanal` por conta |
| Clique | Abre a janela de status |
| Botão direito | Menu (tabela abaixo) |

**Menu do botão direito**

| Menu | O que faz |
|---|---|
| **Aseul** | Abre a janela de status — o mesmo que clicar no medidor |
| **Configurações** | Abre a janela de configurações |
| **Criado por Kilho Oh** | Abre o site |
| **Sair** | Encerra o Aseul |

**Janela de status**

| Elemento | Significado |
|---|---|
| Botão de configurações (barra de título) | Abre as Configurações |
| Nome do serviço | Ícone e nome, seguidos do e-mail da conta conectada |
| **Com folga** · **Neste ritmo, limite em cerca de …** · **Limite atingido** | Previsão do limite pelo seu ritmo até agora, para o mais urgente entre o de 5 horas e o semanal |
| Mostradores **5 h** · **Semanal** | O número no centro é o uso. O arco colorido é quanto você usou; o ponteiro branco, o tempo desde o reinício. Serviços com limite mensal mostram **Mensal** |
| **Reinicia em …** | Tempo até esse limite voltar a 0 |
| Gráfico de 7 dias | Uma barra por dia, com hoje na extrema direita |
| **⠿** | Aparece à esquerda ao passar o mouse sobre um serviço. Arraste para mudar a ordem |

**Configurações**

| Guia | O que dá para fazer |
|---|---|
| **Geral** | Tema, idioma, fundo e cantos do medidor (Windows), iniciar com o Windows |
| **Conta** | Adicionar, excluir e entrar em contas; mostrar ou ocultar pelas caixas de seleção |
| **Sobre** | Versão, site, licenças |

### Dicas para situações comuns

**Conferir o que resta antes de uma tarefa longa**
Passe o mouse sobre o medidor para ver na hora o uso de 5 horas / semanal, como `Claude : 35% / 72%`. Se o uso semanal estiver perto da faixa vermelha, dá para deixar os trabalhos grandes para depois do reinício.

**Saber quando um limite reinicia**
Clique no medidor para abrir a janela de status. Abaixo dos mostradores 5 h e Semanal aparece o tempo restante, como **Reinicia em 2 d 21 h**.

**Saber se dá para chegar até o reinício**
Olhe a extremidade direita da linha do nome na janela de status. **Com folga** quer dizer que, no ritmo atual, você chega até o reinício; algo como **5 h: Neste ritmo, limite em cerca de 48 min** quer dizer que você chegará ao limite por volta desse momento. Também basta ver se a cor do mostrador passou do ponteiro.

**Ver em quais dias desta semana você mais usou**
Cada serviço na janela de status tem à direita um gráfico dos últimos 7 dias. Há uma barra por dia, com hoje na extrema direita. A altura da barra é o uso semanal daquele dia; a parte superior mais forte é quanto subiu naquele dia. Passe o mouse sobre uma barra para ver a data, o uso semanal e o aumento do dia, como `10/15(qui) · 56% (+12%)`.

**Ver também o Copilot, o Grok ou o Cursor**
Não há nada a fazer no Aseul. Se você estiver conectado ao aplicativo neste PC, ele aparece sozinho na próxima verificação. O mesmo vale para o OpenCode Go e o MiniMax Code; para o GitHub Copilot, entre no GitHub CLI (`gh`). Nos serviços com limite mensal, o anel externo e o segundo mostrador exibem o uso mensal.

**Ver também o uso do Gemini (Windows)**
Basta entrar no Antigravity com sua conta Google. Na próxima verificação, um círculo do Gemini é adicionado ao medidor e uma seção do Gemini à janela de status. Se a sua conta não tiver limite de 5 horas, só o anel externo (semanal) é desenhado e a dica de ferramenta mostra `-` no lugar das 5 horas, como `Gemini : - / 5%`.

**Usar só o app ou o site do Claude, ou o ChatGPT**
Não é preciso instalar o Claude Code nem o Codex. Botão direito no medidor → **Configurações** → **Conta** → **Adicionar** e escolha **Entrar no Claude** ou **Entrar no Codex**; o navegador se abre. Depois do login, o uso aparece.

**Usar juntas uma conta do trabalho e uma pessoal**
Nas Configurações, vá em **Conta** → **Adicionar** e faça login mais uma vez com outra conta do Claude ou do Codex. Cada conta ganha um círculo no medidor e uma seção na janela de status. A dica inclui o e-mail, como `Claude (kim@example.com) : 35% / 72%`, para você distinguir as contas.

**Usar só um serviço**
Não há nada para configurar. Só os serviços conectados ganham um círculo no medidor e uma seção na janela de status.

**Ocultar uma conta que você não quer ver**
Em **Conta**, nas Configurações, desmarque a caixa dessa conta. Ela sai do medidor, da dica e da janela de status. O login é mantido, então basta marcar de novo para que volte na hora.

**Colocar na frente o serviço que você mais consulta**
Na janela de status, passe o mouse sobre um serviço, segure **⠿** à esquerda e arraste para cima ou para baixo. Os círculos do medidor e a dica seguem a mesma ordem, que continua igual na próxima vez que você abrir o Aseul.

**Conferir de qual conta é o uso**
Na janela de status, o e-mail da conta conectada aparece ao lado do nome do serviço. Em **Conta**, nas Configurações, uma tabela reúne o e-mail e o estado da conexão de todas as contas.

**Usar uma barra de tarefas clara**
Um painel de LED preto fica atrás do medidor para que as cores dos anéis fiquem nítidas. Mude para escuro e o painel some, deixando só os anéis. As trocas de tema valem na hora.

**Combinar o medidor com a cor da barra de tarefas (Windows)**
Em **Geral**, nas Configurações, escolha **Escolher cor...** em **Fundo do medidor** e selecione a cor que quiser. Com **Nenhum**, só os anéis aparecem. Ligue **Cantos arredondados do medidor** para arredondar os cantos do fundo.

**Mudar as cores da janela de status**
Escolha em **Tema**, na guia **Geral** das Configurações. A janela de status e a de configurações mudam na hora.

**Usar dois monitores (Windows)**
Se o segundo monitor tiver barra de tarefas, o medidor também aparece lá. Clique no medidor mais próximo e a janela de status abre naquele monitor.

**Mudar o tamanho da barra de tarefas**
Quando a altura da barra de tarefas muda, por exemplo com botões pequenos ou uma barra de duas linhas, o medidor se redesenha na hora para se ajustar. Os círculos têm o tamanho de um ícone da bandeja, então ficam nítidos em monitores de alta resolução.

**Mostrar o medidor sempre que o PC liga**
Ligue **Iniciar com o Windows** na guia **Geral** das Configurações. O instalador já deixa ligado.

**Depois de entrar de novo no Claude Code, no Codex ou no Antigravity**
Não há nada a fazer no Aseul. A próxima verificação pega os novos valores e o medidor continua. Até lá, a janela de status mostra esmaecidos os últimos valores recebidos.

**Executar o Aseul antes de fazer login**
A janela de status se abre com "Nenhuma IA conectada. Adicione uma conta em Configurações." e o medidor mostra um círculo vazio. Entre por **Conta**, nas Configurações, e pronto. Para fazer isso depois, feche a janela de status e clique no círculo vazio para abri-la de novo.

**Encontrar de novo a janela de status**
A janela de status não cria um botão próprio na barra de tarefas. Clicar no medidor a abre no centro do monitor onde ele está na primeira vez e, depois, onde você a deixou por último, ou a traz para a frente se já estiver aberta. Executar o Aseul uma segunda vez também abre a janela de status, em vez de iniciar outra cópia.

**Usar o Aseul no macOS**
Clique no medidor na barra de menus para abrir a janela de status logo abaixo, e clique fora para fechá-la. O botão direito mostra o mesmo menu do Windows.

**Fechar o Aseul por completo**
Botão direito no medidor → **Sair**. Fechar só a janela de status não encerra o programa; o medidor continua.

## Configuração

Botão direito no medidor → **Configurações**, ou clique no botão de configurações na barra de título da janela de status. As mudanças valem na hora.

| Item | Opções | Valor inicial |
|---|---|---|
| Tema | Sistema, Claro, Escuro, Lavanda, Menta, Sépia, Rosa, Meia-noite, Floresta | Escuro |
| Idioma | Sistema, 22 idiomas | Sistema |
| Fundo do medidor (Windows) | Automático (conforme o tema da barra de tarefas), Nenhum, Escolher cor | Automático |
| Cantos arredondados do medidor (Windows) | Ligado, desligado | Desligado |
| Iniciar com o Windows | Ligado, desligado | Ligado com o instalador; senão, desligado |
| Contas | Adicionar, excluir, mostrar ou ocultar | Todas as contas conectadas |

A ordem das contas muda ao arrastá-las na janela de status. O tamanho do medidor se ajusta sozinho ao dos ícones da bandeja.

## Requisitos

- Windows 10 · Windows 11 (64 bits)
- macOS 13 ou posterior (Apple Silicon · Intel)
- É preciso estar conectado a pelo menos uma das IAs compatíveis.
  - Claude: entre com sua conta Claude no Aseul ou esteja conectado ao Claude Code
  - Codex: entre com sua conta ChatGPT no Aseul ou esteja conectado ao Codex com uma conta ChatGPT (o login por chave de API não tem dados de uso, por isso não aparece)
  - Gemini (Windows): Antigravity instalado e conectado com uma conta Google
  - GitHub Copilot: conectado ao GitHub CLI (`gh`)
  - Grok · Cursor · OpenCode Go · MiniMax Code: conectado ao aplicativo
- É preciso conexão com a internet para obter o uso.
- Nenhum runtime extra é necessário. O instalador usa permissões de administrador só durante a instalação.

## Atualizações

O Aseul **não** se atualiza sozinho. Ao iniciar, verifica se há uma versão nova e mostra um aviso; ao pressionar **Sim**, a página de download é aberta e o programa é encerrado. As novas versões são publicadas manualmente após verificação interna e anunciadas na [página do Aseul](https://kilho.net/aseul). Veja o [aviso sobre a política de atualização](https://en.kilho.net/archives/notice/2940).

## Licença

O Aseul é **freeware**. Pode ser usado em qualquer lugar — no escritório, em casa, em órgãos públicos ou na escola — gratuitamente e sem restrições, e pode ser redistribuído livremente.

## Links

- Site: <https://kilho.net/aseul>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
