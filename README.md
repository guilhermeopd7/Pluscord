# Pluscord

Catálogo público de plugins, temas, fontes, ícones e emojis em **português brasileiro** para o Discord Mobile rodando com **[Valenced](https://github.com/Valenced/valenced)**.

> Projeto independente e não oficial. Este repositório contém apenas os pacotes prontos para distribuição verificados por SHA-256.

---

## Link do catálogo (para colar no Valenced)

```text
https://raw.githubusercontent.com/guilhermeopd7/Pluscord/main/index.json
```

---

## O que é o Pluscord?

O **Pluscord** reúne ferramentas de personalização, produtividade e utilidades feitas especialmente para uso no celular, todas com interface em português brasileiro e armazenamento **100% local** no aparelho (sem enviar seus dados pessoais ou rascunhos para servidores externos).

Com ele você pode:
- Personalizar o visual do Discord com **20 temas degradê**, **editor de tema próprio**, **11 estilos de fonte**, **pacotes de ícones** e **emojis**.
- Criar e alternar **atividades personalizadas** no perfil com textos, fotos, cronômetro, botões e múltiplos perfis salvos.
- Adicionar **mascotes interativos** na tela, **tradutor de mensagens**, **notas pessoais**, **respostas rápidas**, **histórico de chamadas**, **modo foco por horário** e muito mais.

---

## Tutorial passo a passo: como instalar e usar

### 1. Instale o Valenced Manager no Android
1. Acesse o repositório oficial do [Valenced Manager no GitHub](https://github.com/Valenced/valenced-manager).
2. Baixe o APK mais recente na seção **Download / Releases**.
3. Instale o APK no seu Android (autorize a instalação de fontes desconhecidas se o sistema pedir).

### 2. Instale o Valenced no Discord
1. Abra o **Valenced Manager**.
2. Toque em **Instalar** e siga as instruções na tela para baixar/aplicar o Valenced no Discord.
3. Abra o Discord já com o Valenced ativo e faça login normalmente.

### 3. Adicione o catálogo do Pluscord
1. No Discord, abra **Configurações** (ícone do seu perfil → engrenagem).
2. Role até a seção **Valenced** e entre em **Plugins**.
3. Toque no botão de adicionar repositório (`+` / **Repositórios**).
4. Cole o link abaixo e confirme:

```text
https://raw.githubusercontent.com/guilhermeopd7/Pluscord/main/index.json
```

### 4. Instale e configure os plugins
1. Volte para a lista de plugins e procure os plugins do **Pluscord**.
2. Toque em **Instalar** nos que você quiser usar e ative a chavinha ao lado de cada um.
3. Se o Valenced pedir para reiniciar o aplicativo, toque em **Reiniciar**.
4. Para personalizar um plugin, toque no **ícone de engrenagem** dele na lista de plugins.

### 5. Como ativar os temas, fontes, ícones e emojis
- Instale **Pluscord Themes**, **Meu tema personalizado** e/ou **Pluscord Fontes & Emojis**.
- Reinicie o Discord uma vez para os pacotes serem registrados.
- Vá em **Configurações → Valenced → Aparência / Temas** (ou **Fontes / Ícones / Emojis**) e escolha o estilo que preferir.

### 6. Como atualizar os plugins
- O Valenced verifica atualizações automaticamente ao abrir o app (respeitando o cache temporário do GitHub, que costuma levar de 3 a 5 minutos após uma nova versão sair).
- Para atualizar na hora, entre em **Valenced → Plugins**, atualize a lista do catálogo e toque em atualizar nos plugins disponíveis.

---

## Plugins disponíveis no catálogo

### Personalização e Aparência
- **Pluscord Themes** — 20 temas degradê translúcido estilo Discord Nitro no grupo `pluscord-colors`.
- **Meu tema personalizado** — Editor de paleta de cores com prévia ao vivo, checagem de contraste e salvamento local.
- **Pluscord Fontes & Emojis** — 11 estilos de fonte (itálico, pixel art, manuscrita, cyberpunk e modernas), 4 pacotes de ícones e 3 pacotes de emojis.
- **Mascote interativo** — 9 mascotes (incluindo Nero/Secre em sprites 48×48) com ações temáticas, carinho a até 12 FPS e sobreposição na tela.

### Atividade e Presença
- **Atividade personalizada** — Personalize nome, tipo (Jogando, Ouvindo, Assistindo, Transmitindo, Competindo), descrição, fotos (inclusive com 1 toque segurando uma imagem no chat), cronômetro, botões e múltiplos perfis salvos.
- **Modo Foco por Horário** — Alterna seu status automaticamente para *Não Perturbe* ou *Invisível* por agenda ou temporizador rápido (30m / 1h / 2h).
- **Indicadores de plataforma** — Mostra os dispositivos ativos (PC, Celular, Web, Console) informados pela presença atual do Discord.
- **Alerta de amigos** — Avisa na tela quando amigos escolhidos ficarem online, mudarem de atividade, entrarem em call ou citarem palavras-chave.

### Utilidades e Produtividade
- **Limpar Minhas Mensagens** — Apaga automaticamente suas próprias mensagens em qualquer DM ou canal de servidor, com seletor de velocidade por risco de bloqueio, limite de quantidade e filtro opcional por palavra.
- **Busca Global de Mensagens** — Pesquisa uma palavra ou frase em todos os servidores em que você está de uma vez, com filtro opcional por autor e botão para ir direto à mensagem.
- **Tradutor Pluscord** — Tradução de mensagens ao segurar na mensagem, com glossário local, modo offline quando disponível e suporte a servidor HTTPS opcional.
- **Notas pessoais** — Bloco de anotações editável salvo localmente no aparelho.
- **Rascunhos salvos** — Recupera e protege rascunhos de mensagens no chat com backup local opcional.
- **Respostas rápidas** — Salva modelos de texto prontos para inserir no chat com um toque, sem enviar automaticamente.
- **Atalhos de Perfil & Snowflake** — Adiciona *Ver avatar em HD*, *Ver banner em HD* e *Perfil & Snowflake* no menu de perfil, além de inspetor offline de IDs.
- **Inspetor de Cargos & Tags** — Ao tocar em um cargo ou tag no perfil de alguém, permite copiar o ID ou listar os membros do servidor que possuem aquele cargo.
- **Canais Ocultos** — Exibe canais restritos do servidor na lista com tópico, última atividade, modo lento e cargos com acesso.

### Voz, Estatísticas e Diagnóstico
- **Fake Deafen & Mute** — Permite aparecer ensurdecido ou mutado em chamadas de voz enquanto continua ouvindo e falando normalmente.
- **Sons do Discord PC** — Toca no celular os sons clássicos do Discord de computador (notificação de mensagem, menção/DM, entrar/sair da call, mute/deafen e live).
- **Cronômetro de chamadas aprimorado** — Mostra o tempo mínimo observado da sua conexão no painel de voz.
- **Histórico da Call** — Registra localmente quem entrou, saiu, abriu live ou câmera na chamada, com tempo de permanência.
- **Meu Resumo no Discord** — Painel local estilo *Wrapped* com mensagens enviadas, tempo em call, canais mais ativos e DMs frequentes.
- **Caixa-Preta da Sessão** — Registra localmente motivos de desconexão, códigos do Gateway e falhas de plugins sem salvar tokens.
- **Pluscord Native Probe (experimental)** — Utilitário de diagnóstico local da ponte nativa.

---

## Dicas rápidas

- **Colocar foto da galeria na Atividade personalizada:** envie a foto em qualquer chat (por exemplo, um servidor privado seu), segure na mensagem e toque em **Usar foto na atividade** para definir como foto grande ou pequena em 1 toque.
- **Privacidade:** os plugins salvam preferências, notas e históricos apenas localmente no seu dispositivo.
- **Problemas após atualizar:** se alguma tela antiga ficar em cache, feche o Discord completamente nos apps recentes e abra novamente.

---

## Suporte e relato de erros

Encontrou algum erro, bug ou tem alguma sugestão para os plugins do Pluscord? Me chama direto no Discord: **`@sobrevoar`**
