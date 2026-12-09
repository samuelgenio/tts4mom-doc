# Instalação e configuração do tts4mom 2

## 1. Baixar

Na página de [versões (releases)](https://github.com/samuelgenio/tts4mom-doc/releases), baixe
o arquivo **`tts4mom-<versão>-setup.exe`** (cerca de 65 MB).

## 2. Instalar

1. Dê dois cliques no instalador.
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois
   em **Executar assim mesmo**. O aviso do SmartScreen aparece em programas sem assinatura
   digital paga; o tts4mom é de código aberto.
3. Escolha o idioma do instalador e siga as telas:
   - **Pasta**: o padrão é `C:\Users\<você>\AppData\Local\Programs\tts4mom`. Não precisa de
     administrador.
   - **Tarefas adicionais** (opcionais): *Criar atalho na área de trabalho* e *Iniciar o
     tts4mom junto com o Windows*.
4. Na última tela, deixe marcado **Executar tts4mom** e clique em **Concluir**.

Para atualizar, basta instalar a versão nova por cima. O instalador fecha o app sozinho, e
as suas configurações e vozes baixadas são mantidas.

## 3. Primeiro uso

1. Com o tts4mom aberto, abra o jogo: *Mansions of Madness* ou *Jornadas na Terra Média*.
2. No **Painel**, o indicador muda para **"Mansions of Madness detectado"** (ou Jornadas).
3. Quando aparecer um texto no jogo, aperte **F8**. Para o app narrar sozinho cada texto
   novo, aperte **F11** (ou **Ligar automático** no Painel).

Fechar a janela (X) apenas esconde o tts4mom na **bandeja do sistema**, perto do relógio.
Clique com o botão direito no ícone para *Ler agora*, *Parar*, *Leitura automática*,
*Pausar* ou *Sair*.

## 4. Configurações

### Vozes e narrador

| Opção | O que faz |
|---|---|
| **Estilo do narrador** | *Narrador Sombrio*, *Contador de Histórias*, *Neutro* ou *Personalizado* |
| **Voz base → Online** | Antonio, Francisca, Thalita. Muito naturais, precisam de internet |
| **Voz base → Offline** | Faber, Cadu, Jeff, Edresson. Clique em **Baixar** (cerca de 60 MB, uma vez só) |
| **Ajuste fino** | Velocidade, tom, eco do ambiente e graves (muda o estilo para Personalizado) |
| **Ouvir prévia / Usar esta voz** | Testa com a frase de exemplo e salva a escolha |

### Jogos e calibração

**Capturar agora** mostra a imagem do jogo com a caixa de texto destacada e o texto que foi
reconhecido. Use quando a leitura não sair como esperado.

### Atalhos e configurações

- **Atalhos**: clique no atalho e pressione a nova tecla. Teclas sozinhas só podem ser
  F1–F12, Pause ou Insert (para não disparar enquanto você digita); as outras precisam de
  Ctrl, Alt ou Shift junto. Evite o **F12**, que é a captura de tela da Steam.
- **Leitura automática**: narra cada texto novo sem apertar nada.
- **Som ao capturar**: um "bip" curto confirma que o atalho funcionou.
- **Fechar para a bandeja**: o X não encerra o app.
- **Idioma do texto do jogo**: Português, English ou Español (precisa do idioma instalado
  no Windows).
- **Verificar atualizações** e **Exportar diagnóstico**.

A configuração fica em `%APPDATA%\tts4mom\settings.json`, junto com os logs e as vozes
baixadas.

## 5. Solução de problemas

### O texto não é reconhecido

O tts4mom usa o reconhecimento de texto do Windows, que depende do pacote de idioma:

1. Abra **Configurações do Windows → Hora e idioma → Idioma e região**.
2. Em **Idiomas preferidos**, clique em **Adicionar um idioma** e escolha **Português
   (Brasil)**.
3. Reinicie o tts4mom.

Depois, use **Jogos e calibração → Capturar agora** com um texto aberto no jogo para
conferir.

### O jogo não é detectado

- Deixe o jogo em **janela** ou **tela cheia sem bordas**. Algumas placas de vídeo não
  deixam capturar a tela cheia exclusiva.
- O tts4mom reconhece as janelas *"Mansions of Madness"* e *"Journeys in Middle-earth"*.

### As teclas não funcionam

- Confira se o narrador não está **pausado** (F7).
- Se outro programa usa a mesma tecla (por exemplo, gravação do Discord, OBS ou
  overlays), troque o atalho em **Atalhos e configurações**.

### A voz online não fala

Sem internet, o tts4mom usa uma **voz offline**, se você tiver baixado alguma. Baixe uma em
**Vozes e narrador → Offline**.

### Relatar um problema

Em **Atalhos e configurações → Exportar diagnóstico**, o app gera um `.zip` com o log, a
configuração e as últimas capturas. Anexe esse arquivo numa
[issue](https://github.com/samuelgenio/tts4mom-doc/issues).

## 6. Desinstalar

**Configurações do Windows → Aplicativos → Aplicativos instalados → tts4mom →
Desinstalar**. A pasta `%APPDATA%\tts4mom` (configurações e vozes) é mantida; apague-a à
mão se quiser remover tudo.
