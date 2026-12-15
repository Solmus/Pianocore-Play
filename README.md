# Pianocore Play

**Pianocore Play** é um aplicativo web de piano digital completo, projetado para computadores desktop e dispositivos móveis. Toca, grava e exporte performances MIDI com visualização de teclas caindo, partitura interativa e suporte a VST/SoundFonts.

<img width="2560" height="1325" alt="image" src="https://github.com/user-attachments/assets/f00384f1-2d2a-48bb-8b6d-9ef19892d93f" />

## 🎹 Funcionalidades Principais

- **Teclado Piano Interativo** – 88, 76, 61 ou 48 teclas responsivas com feedback visual
- **Visualização de Teclas Caindo** – Modo estilo Guitar Hero para aprendizado e performance
- **Partitura Musical** – Canvas de notação com claves de Sol e Fá
- **Gravação e Exportação** – Grave performances como MIDI ou áudio (WAV/MP3)
- **Suporte a VST e SoundFonts** – Rack de plugins .sf2, .sfz e VST nativo
- **Conectividade USB MIDI** – Detecte e use teclados digitais via Web MIDI API
- **Metrônomo** – Controle de BPM com indicação visual
- **Modos de Rótulo** – Cifras (ABC) ou Solfejo (Dó Ré Mi)
- **Troca de Tonalidade** – Selecione entre 12 tons com acidentes
- **Temas Escuro/Claro** – Interface adaptável às suas preferências
- **Mapeamento de Teclado PC** – Use seu teclado QWERTY para tocar

## 🚀 Como Usar

### Controles Básicos

| Ação | Atalho / Controle |
|------|-------------------|
| **Tocar** | Clique no teclado ou use teclas do teclado QWERTY |
| **Play/Pausa** | Espaço ou botão ▶️/⏸️ |
| **Parar** | Botão ⏹️ |
| **Rewind** | Botão ⏪ |
| **Volume** | Use o controle deslizante ou botões ± |
| **BPM/Métronomo** | Ajuste o número BPM ou arraste o slider vermelho |

### Menus

- **Arquivo** – Novo projeto, carregar MIDI, exportar MIDI/WAV/MP3
- **Editar** – Limpar notas, quantizar, transpor, silenciar todas as notas
- **Exibir** – Mostrar/ocultar partitura, teclas caindo, barras de ferramentas
- **Plugins** – Carregar VSTs, SoundFonts, mudar presets
- **Conexões** – Gerenciar dispositivos USB MIDI
- **Ajuda** – Sobre e instruções

### Modais Abertos com F11 ou botões de menu

- **Rack de Plugins VST** – Carregue e troque entre instrumentos
- **Gerenciador USB MIDI** – Conecte teclados digitais
- **Edição de Dedilhado** – Configure fingerings para cada tecla

## ⌨️ Mapeamento de Teclado QWERTY

| Tecla do Piano | Tecla QWERTY |
| -------------- | ------------ |
| **C4 (Dó central)** | **A** |
| **C#4 / Db4** | **W** |
| **D4 (Ré)** | **S** |
| **D#4 / Eb4** | **E** |
| **E4 (Mi)** | **D** |
| **F4 (Fá)** | **F** |
| **F#4 / Fb4** | **G** |
| **G5 (Sol)** | **H** |
| **Ab4 / G#4** | **J** |
| **A4 (Lá)** | **K** |
| **Bb4 / A#4** | **L** |
| **B4 (Si)** | **;** (pontos) |

As oitavas seguintes/precedentes seguem o padrão correspondente nas linhas de teclas superiores.

## 📁 Formatos Suportados

### Importar
- **MIDI** – arquivos `.mid` e `.midi`
- **SoundFonts** – `.sf2` (SoundFont 2.x)
- **SFZ** – `.sfz` (SoftSynth instrument definitions)
- **VST** – plugins VST2/VST3 (compatível com host)

### Exportar
- **MIDI** – `.mid` / `.midi` (salva notas, tempos, controle)
- **Áudio WAV** – PCM 16-bit (qualidade studio)
- **Áudio MP3** – 320 kbps (via LameJS no cliente)

## 🛠️ Requisitos do Sistema

- Navegador moderno Chrome, Firefox, Edge ou Safari (versão recente)
- Web MIDI API suportado para conexão USB de teclados digitais
- 1GB+ RAM recomendado para múltiplos VSTs
- Resolução mínima 1024×600 pixels

## 📦 Instalação

Como aplicativo web standalone:

1. Abra `Pianocore Play.html` em qualquer navegador moderno
2. Ou hospede os arquivos em um servidor web local
3. Para instalação como PWA, use a funcionalidade "Instalar" do navegador

## 🎛️ Configurações Avançadas

### Troca de Tonalidade

Pressione o botão `#` na barra de ferramentas para abrir o seletor de 12 tons. Isso ajusta:
- A armadura de clave na partitura
- Os acidentes nas notas do teclado
- A transposição global da música

### Tamanho do Teclado

No menu **Exibir → Tamanho do Teclado**, escolha entre:
- **88 teclas** – Padrão completo (A0 a C8)
- **76 teclas** – E1 a G7
- **61 teclas** – C2 a C7
- **48 teclas** – C2 a B5

## 🐛 Solução de Problemas

### Web MIDI não detecta meu teclado

1. Certifique-se de que o cabo USB está conectado firmemente
2. Clique em **Conexões → Escanear Portas USB MIDI** no menu
3. Alguns navegadores exigem permissão explícita – procure o prompt de autorização
4. Tente uma porta USB diferente ou cabo alternativo

### Áudio com atraso (latência)

- Use o modo "Tela Cheia" (F11) para desempenho otimizado
- Feche outras abas que utilizem áudio
- Em dispositivos móveis, conecte fones de ouvido para reduzir feedback

### VSTs não carregam

- Verifique se o arquivo do plugin tem extensão `.vst`, `.vst3` ou `.component`
- Certifique-se de que o navegador tem permissão para carregar recursos externos
- Alguns VSTs podem exigir arquivos de licença (.eLicenser, iLok, etc.)

## 📄 Licença

Este projeto é de código aberto. Consulte o arquivo de licença para mais detalhes.

## 🙏 Créditos

- **LameJS** – Encoding de áudio MP3 client-side
- **Bravura** – Fontes de notação musical SMuFL
- **Noto Music** – Fontes de símbolos musicais
- **Web MIDI API** – Para integração com dispositivos hardware

---

**Pianocore Play** – Toche seu coração. 🎹✨
