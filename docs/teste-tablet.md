# Roteiro de teste no tablet (viabilidade do app)

Objetivo: verificar se a ficha do laboratório (protótipo v0.1) é utilizável em campo no tablet Android.
Use **somente dados fictícios** (nomes, laboratório, fotos de objetos quaisquer). Não envie nada disso ao repositório.

Endereço: https://jasf0810.github.io/Funpec_2026/

Anote o modelo do tablet, a versão do Android e a do Chrome: ____________________

Para cada passo marque OK, FALHOU ou OBS e escreva o que viu.

## 1. Instalação (com internet)
1. No Chrome do tablet, abra o endereço. A página inicial carrega? 
2. Toque em "Abrir o formulário". O app abre?
3. **Só agora**, já dentro do formulário (endereço terminado em `/coleta/`), abra o menu ⋮ → "Instalar app" (ou "Instalar e criar atalho" / "Adicionar à tela inicial"). A opção aparece? Na página inicial a instalação não funciona: ela não é o app.
4. Abra pelo ícone criado. Abre em tela cheia, sem barra do navegador? O ícone e o nome estão corretos?
5. Gire o tablet (retrato e paisagem). O layout continua utilizável?

## 2. Funcionamento offline
1. Com o app já aberto uma vez com internet, ative o modo avião (e desligue o Wi-Fi).
2. Feche o app totalmente e abra de novo pelo ícone. Carrega sem internet?
3. Faça os passos 3 e 4 abaixo ainda em modo avião.

## 3. Preenchimento de uma visita fictícia
1. Crie uma visita. Preencha a identificação (ED-1, LB-1, nome fictício, data, horários, uso, planta).
2. Adicione 2 pessoas na equipe. Os botões são fáceis de tocar? O teclado atrapalha a tela?
3. Aba Itens: marque C, NC, NA e ND em vários itens. Os textos de parâmetro são legíveis?
4. Marque 3 itens como NC e crie ocorrências (local, valor medido, observação).
5. Em cada ocorrência, tire uma foto com a câmera do tablet. A câmera abre? A foto aparece na ocorrência? Anote o nome gerado (esperado: ED1-LB1_F01.jpg).
6. Fotografe a planta ou croqui (qualquer papel).
7. Aba Entrevista: responda duas perguntas.
8. Cronometre: quanto tempo levou para preencher cerca de 10 itens com 3 ocorrências e fotos? ______ min
9. Percebeu lentidão, travamento ou fotos muito pesadas?

## 4. Salvamento e retomada
1. Feche o app no meio do preenchimento (sem tocar em nada de "salvar").
2. Abra de novo. A visita aparece na lista inicial com tudo o que foi digitado, inclusive as fotos?
3. Reinicie o tablet e repita. Os dados continuam lá?
4. Deixe o app em segundo plano por alguns minutos, volte. Os dados continuam lá?

## 5. Verificar e exportar

### 5A. Sem internet (modo avião)
(Versão do app com a D8: o app só baixa o arquivo, nunca abre a tela de compartilhamento.)
1. Aba "Verificar e exportar". As pendências e avisos aparecem de forma compreensível?
2. Exporte com pendências (deixe algo faltando de propósito). Permite exportar?
3. Corrija e exporte de novo, ainda sem internet. O arquivo é baixado e aparece o aviso "gerado… baixado para o tablet"?
4. Anote onde o arquivo ficou (por exemplo, pasta Downloads) e o nome. Esperado: ED1-LB1_AAAA-MM-DD.zip.
5. Reabra o app. A visita aparece como "arquivo gerado em …"? (Cancele o seletor do Chrome uma vez: o aviso deve dizer que, se você cancelou, o arquivo não foi salvo.)

### 5B. Com internet
1. Com internet, abra o app Drive, toque em "+" e "Fazer upload" e envie o .zip gerado em 5A para a pasta de testes (não use "Visitas Realizadas"). Funcionou?
2. Ao tentar excluir a visita, o aviso pede para conferir o Drive antes?
3. Na aba Itens, a seção "Notas sobre os parâmetros (N3 a N7)" abre e é legível?

## 6. Conferência do .zip (no computador)
1. Baixe o .zip do Drive e abra.
2. Contém dados.json, itens.csv, ocorrencias.csv e a pasta fotos/?
3. Abra os CSV no Excel. Acentos corretos? Colunas separadas?
4. As fotos abrem e têm tamanho razoável (lado maior de 1600 px)?
5. O dados.json lista as pendências na exportação feita com pendências?

## 7. Atualização do app
Só depois que eu publicar uma nova versão: abra o app com internet, feche, abra de novo. A versão nova aparece? As visitas antigas continuam abrindo?

## 8. Impressão (ligada à D7)
No app instalado, tente a impressão do Chrome (menu ⋮ → Imprimir → Salvar como PDF) em qualquer tela. A opção existe no app instalado ou só no Chrome comum? 

## Achados do teste (28/12/2026)

### Exportação com internet: aviso incorreto e Drive ausente
- **Observado:** com o tablet online, a tela de compartilhamento do Android não abriu e a opção Drive não apareceu. O Chrome mostrou só o seletor de salvamento (Downloads ou Cartão SD) e o arquivo foi baixado para transferência manual.
- **Defeito:** mesmo cancelando o seletor de salvamento, o app mostra "Arquivo ... gerado ... Confira se foi salvo no Drive" e marca a visita como exportada. No download alternativo o app não tem como saber se o arquivo foi salvo, e a mensagem cita o Drive mesmo quando ele não foi usado. Risco: a equipe pode achar que a visita foi exportada sem ter o arquivo.
- **Causa provável da falta do Drive (não confirmada):** o `navigator.share` com arquivo falhou e o app caiu em silêncio no download (só o cancelamento é tratado). Verificado: o app Drive está instalado e logado no tablet, o que descarta a ausência do Drive. Compartilhar uma foto pela Galeria mostra o Drive, então o aparelho e o Drive funcionam; e a visita testada tinha só 1 e depois 2 fotos, o que torna improvável a perda do prazo do toque. Hipótese principal (não confirmada): o Chrome do Android só deixa compartilhar certos tipos de arquivo (lista permitida de extensões), e o `canShare` pode estar recusando o `.zip`, o que faz o app cair no download. Falta testar `navigator.canShare` com um `.zip` no tablet.
- **Correção proposta (próxima fase, depende de aprovação):** botões separados "Compartilhar" e "Baixar .zip"; .zip montado antes do toque; mostrar o motivo quando o compartilhamento falhar; marcar "exportada" só com confirmação (compartilhamento concluído); no download, dizer apenas que o arquivo foi gerado e que a pasta de destino deve ser conferida.
- **Contorno enquanto não for corrigido:** conferir sempre o arquivo na pasta de destino do tablet e enviar ao Drive manualmente; não confiar no marcador "exportada" nem na mensagem do app.

## Resultado
Pontos que impedem o uso em campo: 

Pontos incômodos, mas aceitáveis: 

Sugestões: 
