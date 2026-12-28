# Publicação e instalação

## 1. Ativar o GitHub Pages (uma vez)

1. No repositório, abra **Settings > Pages**.
2. Em **Build and deployment > Source**, escolha **Deploy from a branch**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`. Clique em **Save**.
4. Aguarde um ou dois minutos. O endereço aparece no topo da mesma página: `https://<usuario>.github.io/Funpec_2026/`.

## 2. Instalar em cada tablet Android

1. Abra o endereço no **Chrome** do tablet (com internet).
2. Toque em **Abrir o formulário**.
3. Menu **⋮ > Adicionar à tela inicial** (ou **Instalar app**).
4. Abra o app pelo ícone. Para confirmar que funciona sem internet, ative o modo avião e abra de novo.

## 3. Atualizar o app

1. Substitua os arquivos em `coleta/` e altere `VERSAO` em `coleta/sw.js` (ex.: `levantamento-v0.2.0`).
2. Nos tablets, abra o app com internet uma vez e depois feche e abra de novo.

As visitas já registradas no tablet não são apagadas pela atualização.

## 4. Exportar a visita e enviar ao Drive

A exportação funciona sem internet: o .zip é montado no próprio tablet. O que depende de internet é só o envio ao Drive.

1. **Com internet:** em "Verificar e exportar", toque em "Exportar", escolha "Drive" e salve na pasta "Visitas Realizadas".
2. **Sem internet:** exporte do mesmo jeito. O Drive não aparece como opção, e o arquivo fica salvo no tablet (normalmente na pasta Downloads, ou no destino que você escolher na tela de compartilhamento). Anote o nome do arquivo.
3. **Quando houver internet:** envie o .zip ao Drive, pelo app Drive (botão +, Fazer upload) ou pelo compartilhamento de arquivos do Android, na pasta "Visitas Realizadas".
4. Só apague a visita do tablet depois de conferir o arquivo no Drive.

## 5. Testar no computador

Abra `coleta/index.html` direto no Chrome. A câmera vira seleção de arquivo e o `.zip` vai para Downloads. Para simular a tela do tablet: F12 e depois Ctrl+Shift+M.
