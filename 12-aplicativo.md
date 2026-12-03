# Aplicativo (`/u`)

Um só aplicativo para quatro públicos, cada um com o que precisa:

| Quem | Cai em | O que faz |
|---|---|---|
| Usuário | `/u` | Abre e acompanha chamados, conversa, aprova ou recusa a solução, cancela |
| Gerente da unidade | `/u` | O mesmo, para todos os chamados da unidade; pedidos de mudança de pessoas; aprovar ou contestar as vistorias |
| Técnico, Triagem, Líder técnico e Gestor de TI | `/u/t` | Mesa (meus, fila, hoje), ficha com todas as ações, chegada e saída na unidade, vistorias, estoque no chamado; o Gestor de TI e o Líder têm também a aba **Todos** (toda a TI, ou os grupos do alcance do líder) |
| Fornecedor externo | `/u/f` | Só os acionamentos do fornecedor dele: registrar, agendar, avisar a TI, solucionar |

É um aplicativo web instalável (PWA): funciona no navegador e pode ir para a tela inicial do celular, sem loja de
aplicativos e sem Telegram. Quem pode entrar é marcado em Usuários ("acesso ao aplicativo"); usuário e
senha são entregues pelo [Acesso em lote](04-manual-painel.md#acesso-em-lote).

**Tema** (5.1.0-rc5): o botão **Claro / Escuro** no topo troca o tema. Sem escolha, o aplicativo segue o tema do
celular; a escolha fica guardada naquele aparelho.

## Instalar na tela inicial

Enquanto o aplicativo não está instalado, o alto da tela mostra a faixa **📲 Instale o aplicativo neste celular**
(5.7.3). No Android ela traz o botão **Instalar**, que aparece quando o Chrome permite a instalação; no iPhone, ela ensina
o caminho do Safari. O **×** esconde a faixa naquele aparelho. Sem a faixa, o caminho do menu do navegador continua
valendo:

**Android (Chrome):** abra o endereço, toque no menu **⋮** › **Instalar aplicativo** (ou **Adicionar à tela
inicial**). O ícone aparece como um aplicativo comum.

**iPhone (Safari):** abra o endereço no **Safari**, toque em **Compartilhar** (o quadrado com a seta) › **Adicionar à
Tela de Início**. Os avisos no iPhone só funcionam assim, instalado, e no iOS 16.4 ou mais novo.

## Avisos no celular

Dentro do aplicativo, **🔔 Receber avisos neste celular** e permita. Os avisos chegam mesmo com o aplicativo fechado
(Android) ou instalado na tela inicial (iPhone). Na tela bloqueada, o aviso não mostra o título do chamado (só que há
novidade). Se o celular não recebe avisos, o e-mail reserva (se a TI configurou) cobre os casos importantes.

## Sem sinal e o envio confirmado (5.17.0)

Tudo o que se envia nas fichas (técnico, usuário e fornecedor) e na abertura de chamado passa pelo **envio confirmado**:

- O que foi preenchido é **guardado no celular antes de sair** (com as fotos) e só sai de lá quando a Central responde
  que gravou. A ficha mostra **"✅ Salvo na Central às 14:32"**.
- Sem resposta da Central (sem sinal, sinal fraco, Central fora do ar), a ficha mostra **"📱 Guardado no celular"** e a
  faixa no alto lista o que está esperando, com o texto de cada envio. Vai sozinho: ao abrir o aplicativo, quando o
  sinal volta e a cada 30 s. **Tentar agora** força o envio.
- **Sessão encerrada:** a faixa pede usuário e senha ali mesmo, sem sair da tela; depois de entrar, o que estava
  guardado vai sozinho.
- **Recusa da regra** (ex.: outro técnico já solucionou): a ficha mostra o motivo e o texto continua no campo. Envio
  recusado que estava guardado aparece na faixa com o motivo e o botão **Descartar**.
- **Não duplica:** cada envio leva um código; se o sinal cair depois de a Central gravar, o reenvio não grava de novo.
- **A tela aberta desde ontem funciona:** o código de segurança é pedido na hora do envio (o da tela vence com 12 h).
- **Sem sinal, a ficha já visitada abre a cópia guardada**, com o aviso "esta é a cópia guardada no celular (de
  dd/mm hh:mm)". Com sinal fraco, a rede tem 10 s antes de a cópia aparecer.
- "Assumir" e "Iniciar" também ficam guardados; quando chegam, vale a situação do chamado naquela hora (se outro
  técnico chegou antes, a recusa aparece com o motivo).
- A vistoria tem o próprio salvamento na Central desde a 5.11.0 (Vistoria).

## Fora da rede da empresa

Pelo **gateway** (veja Gateway): o aplicativo funciona pela internet (4G), e só ele passa; o painel
continua só na rede interna. Se a Central estiver fora do ar, o gateway guarda os envios que podem esperar e os
entrega quando ela voltar (em até 48 horas).

## Sair e tirar alguém do aplicativo

**Sair** apaga a sessão e os dados guardados no celular. Para tirar alguém do aplicativo, a TI desmarca o acesso ao
aplicativo ou troca a senha da pessoa: a sessão deixa de valer na hora. A sessão dura 30 dias de uso.
