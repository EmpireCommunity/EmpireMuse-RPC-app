# EmpireMuse RPC App

Aplicativo de desktop que mostra no seu perfil do Discord (Rich Presence) a música que o bot [EmpireMuse](https://github.com/EmpireCommunity/EmpireMuse) está tocando. É um fork do [MuseHeart-MusicBot-RPC-app](https://github.com/zRitsu/MuseHeart-MusicBot-RPC-app), de zRitsu.

### Prévia da presença
[![](https://i.ibb.co/6tVbfFH/image.png)](https://i.ibb.co/6tVbfFH/image.png)

### Prévia do aplicativo
[![](https://i.ibb.co/4RmDwS1G/image.png)](https://i.ibb.co/4RmDwS1G/image.png)

---

## Requisitos

- Discord aberto no seu PC
- EmpireMuse, ou outro bot de música baseado no [MuseHeart-MusicBot](https://github.com/zRitsu/MuseHeart-MusicBot)
- Python 3.10 ou mais novo (só para rodar pelo código-fonte)

---

## Instalação

### Opção 1: executável pronto (só Windows)

Baixe o `musicbot_rpc.zip` na [página de releases](https://github.com/EmpireCommunity/EmpireMuse-RPC-app/releases), confira o arquivo com o `SHA256SUMS.txt`, extraia e abra o `musicbot_rpc.exe`.

### Opção 2: pelo código-fonte

1. Baixe este repositório em ZIP (**Code → Download ZIP**) e extraia, ou clone:
   ```
   git clone https://github.com/EmpireCommunity/EmpireMuse-RPC-app
   ```
2. Instale as dependências:
   ```
   python -m pip install -r requirements.txt
   ```
3. Abra o aplicativo:
   ```
   python rpc_client.py
   ```

### Opção 3: gere o seu executável

Dê dois cliques no `build.bat` (recomendado) ou rode:
```
pyinstaller rpc_client.py
```
O executável fica na pasta `builds/`.

---

## Configuração

### 1. Endereço do WebSocket

Você precisa do endereço WebSocket do servidor em que o bot está rodando.

- **Bot local** (`.env` padrão):
  ```
  ws://localhost/ws
  ```
- **Bot hospedado** (por exemplo, numa VPS ou na nuvem): o endereço aparece na página web do bot.

  [![](https://i.ibb.co/n80PT0L/image.png)](https://i.ibb.co/n80PT0L/image.png)

Adicione o endereço na aba **Socket Settings**.

### 2. Token de acesso

Pegue o seu token de RPC com o comando `/rich_presence` do bot (ou mencionando o bot: `@bot richpresence`) e cole na aba **Socket Settings**. O token é pessoal: não o compartilhe.

### 3. Iniciar

Clique em **Iniciar Presence**. A sua atividade no Discord passa a acompanhar a música que estiver tocando.

---

## Início automático

Use `-autostart <segundos>` para iniciar a presença sozinha ao abrir o aplicativo (mínimo de 15 segundos):
```
python rpc_client.py -autostart 15
```
A janela é minimizada para a bandeja do sistema, e a presença começa depois desse tempo.

---

## Personalização

As configurações ficam no `config.json` e podem ser mudadas pela interface:

- **Exibição:** tipo de atividade (jogando, ouvindo, assistindo ou competindo), campo mostrado no status, miniatura, ícone da plataforma, nome do servidor e texto da fila
- **Botões:** ouvir, playlist, álbum, Last.FM, ouvir junto e convite do bot; arraste para mudar a prioridade
- **Blacklists:** esconde a presença para certos títulos, autores ou nomes de playlist (separe com `||`)
- **Assets:** troca os endereços dos ícones de repetição, pausa, reprodução, transmissão e espera
- **ID do aplicativo:** troca, se você quiser, o ID da aplicação do Discord usada na presença

### Adicionar idiomas

Crie um arquivo JSON numa pasta `langs/`, ao lado do script, com o código do idioma no nome (por exemplo, `es.json`). As chaves definidas nele substituem ou completam as traduções que já vêm no aplicativo.

---

## Problemas

Se algo der errado, peça ajuda no [servidor EmpireHUB no Discord](https://empirecommunity.org/discord), com a descrição do problema e os registros do aplicativo. Apague o token dos registros antes de enviar.
