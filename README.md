<p align="center"><img src="docs/img/logo-nome.png" alt="tts4mom — Narrador de mesa" width="480"></p>

**tts4mom** narra em voz alta os textos dos apps de **Mansions of Madness (2ª edição)** e
**O Senhor dos Anéis: Jornadas na Terra Média**. Ele lê a caixa de texto do jogo na tela e
fala com voz natural, com direito a um "Narrador Sombrio".

*English: tts4mom reads the on-screen text of the Mansions of Madness and Journeys in
Middle-earth companion apps aloud with a natural voice. Windows 10/11.*

<p align="center"><img src="docs/img/painel.png" alt="Painel do tts4mom" width="820"></p>

## Como funciona

[![Vídeo de demonstração](https://img.youtube.com/vi/ThmzyHfFC8I/hqdefault.jpg)](https://youtu.be/ThmzyHfFC8I)

*(vídeo da versão anterior; o da versão 2 entra em breve)*

- **Não é um mod**: o jogo não é alterado. O tts4mom só olha a tela, como você.
- **Um toque**: aperte **F8** quando aparecer um texto, ou ligue a **leitura automática**
  (**F11**) e ele narra sozinho cada texto novo.
- **Detecta o jogo sozinho**: funciona com os dois jogos, no mesmo app.
- **Nada para instalar além dele**: usa o reconhecimento de texto do próprio Windows.
- **Vozes naturais em português**, online ou offline, com estilos de narrador.

## Instalação

1. Baixe o instalador `tts4mom-…-setup.exe` na página de
   [**versões (releases)**](https://github.com/samuelgenio/tts4mom/releases).
2. Abra o instalador. Ele **não pede senha de administrador**.
   - Se o Windows mostrar *"O Windows protegeu o computador"* (SmartScreen), clique em
     **Mais informações → Executar assim mesmo**. O aviso aparece porque o app ainda não tem
     assinatura digital paga; o código é aberto.
3. Escolha as opções:
   - **Criar atalho na área de trabalho** (opcional).
   - **Iniciar o tts4mom junto com o Windows** (opcional).
4. Ao terminar, o tts4mom abre sozinho. Pronto.

Guia detalhado, com solução de problemas: [docs/INSTALACAO.md](docs/INSTALACAO.md).

## Uso rápido

1. Abra o tts4mom e depois o jogo (Mansions ou Jornadas).
2. O Painel mostra **"… detectado"** quando reconhece o jogo.
3. Quando aparecer um texto no jogo, aperte **F8**.

| Tecla | Ação |
|---|---|
| **F8** | Ler o texto da tela agora |
| **F9** | Parar a narração |
| **F10** | Repetir a última narração |
| **F11** | Ligar/desligar a leitura automática |
| **F7** | Pausar o narrador (desliga as outras teclas) |

As teclas podem ser trocadas em **Atalhos e configurações**.

## Vozes e narrador

Em **Vozes e narrador** você escolhe:

- **Estilo**: *Narrador Sombrio* (grave, com eco de salão), *Contador de Histórias*
  (quente, próximo), *Neutro* ou *Personalizado* (velocidade, tom, eco e graves).
- **Voz online** (Antonio, Francisca, Thalita): gratuitas e muito naturais; precisam de
  internet.
- **Voz offline** (Faber, Cadu, Jeff…): baixadas pelo próprio app (cerca de 60 MB) e usadas
  sem internet. Também servem de reserva automática se a voz online falhar.

Use **Ouvir prévia** para testar antes de clicar em **Usar esta voz**.

## Requisitos

- Windows 10 (1809 ou mais novo) ou Windows 11, 64 bits.
- Idioma **Português (Brasil)** instalado no Windows (já vem num Windows em português). Veja
  [como adicionar](docs/INSTALACAO.md#o-texto-não-é-reconhecido).
- O jogo em **janela** ou **tela cheia sem bordas** (recomendado).

## Problemas e sugestões

Abra uma [issue](https://github.com/samuelgenio/tts4mom/issues). Ajuda muito anexar o
arquivo de **Atalhos e configurações → Exportar diagnóstico**.

Código-fonte: [samuelgenio/tts4mom](https://github.com/samuelgenio/tts4mom).

## Me pague um café

Gostou? [Apoie o projeto no Ko-fi](https://ko-fi.com/samuelgenio).

## Histórico de versões

### 2.0.0 (alfa) — dezembro de 2026
* Aplicativo reescrito, com **interface visual** (Painel, Vozes, Jogos, Configurações) e
  ícone na bandeja.
* **Instalador** de um clique, sem precisar instalar o Tesseract nem configurar arquivos.
* Reconhecimento de texto do **próprio Windows**, que funciona em qualquer resolução.
* Suporte a **O Senhor dos Anéis: Jornadas na Terra Média**, além de Mansions of Madness.
* **Leitura automática** de cada texto novo.
* Vozes **naturais** online e offline, com **estilos de narrador**.
* Atalhos de **uma tecla** (F8 a F11), com **parar** e **repetir**.
* Verificação de atualização e exportação de diagnóstico.

### 26/07/2025
* Lançamento do MVP para testes beta.
