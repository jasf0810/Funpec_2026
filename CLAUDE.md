# Funpec_2026 — Ficha digital de levantamento de acessibilidade

## Objetivo
App web offline para tablets Android, usado pela equipe do Projeto 125/2026
(FUNPEC/UFRN) no levantamento de acessibilidade de laboratórios da UFRN
(referência: ABNT NBR 9050:2020). Os dados são preenchidos em campo, ficam no
aparelho e saem como arquivo .zip, salvo pela equipe no Google Drive do projeto
(pasta "Visitas Realizadas"). Os relatórios são compilados fora do app a partir
desses arquivos.

## Papéis
- Claude Code (VS Code): implementa, testa, faz commits.
- Claude (chat): planeja, escreve os prompts de cada fase e revisa.
- Trabalho em fases curtas. Ao fim de cada fase: PARE, relate e aguarde revisão.
  Não comece a fase seguinte por conta própria.

## Estrutura
- index.html          página inicial pública (link + instruções)
- coleta/             o app: index.html (tudo), sw.js, manifest.webmanifest, ícones
- docs/               decisões, estudos, instalação, formato dos dados (Markdown)

## Decisões tomadas
- D1 Dados durante a vistoria: IndexedDB no aparelho, salvamento automático a
  cada alteração; visitas retomadas pela lista inicial; navigator.storage.persist().
- D2 Offline: PWA (manifest + service worker com cache). Instalação pelo Chrome
  ("Adicionar à tela inicial"). Ao mudar o app, alterar VERSAO em coleta/sw.js.
- D3 Saída: .zip por visita (dados.json com versão do formulário, itens.csv,
  ocorrencias.csv com ";" e BOM UTF-8, fotos/). Compartilhamento pelo Android
  (navigator.share) com download como alternativa. Formato em docs/formato-dos-dados.md.
- D4 Fotos: <input type=file capture=environment>; reduzidas a 1600 px, JPEG 0,82;
  nome automático ED<n>-LB<n>_Fnn.jpg; vinculadas a ocorrências e à planta.
- D5 Equipe: mínimo 2 pessoas; todos os membros respondem pelo levantamento.
- D6 Validação: pendências obrigatórias e avisos; exportar com pendências é
  permitido, e elas vão registradas no dados.json.
- D7 Documento da vistoria: uma "versão impressa" da ficha, no layout dos modelos
  (3_Ficha_do_Laboratorio, 5_Registro_de_Ocorrencias), é a fonte única para duas saídas:
  (a) ficha.html autocontida (fotos embutidas) incluída automaticamente em todo .zip,
  como backup legível; (b) botão "Gerar PDF" via impressão do Chrome ("Salvar como PDF").
  Se a impressão falhar no app instalado no Android, gerar o PDF em JavaScript puro
  usando o mesmo layout.
- D8 Entrega do .zip: o app baixa o arquivo para o tablet (download); a equipe envia
  ao Drive depois, pelo app Drive, com internet. O app não depende do compartilhamento
  do Android. Substitui o "navigator.share" da D3. O app não deve afirmar que o arquivo
  foi salvo no Drive nem marcar a visita como exportada sem ter certeza do download.
- D9 Ficha da edificação (ED): cadastro separado por prédio, preenchido uma vez e
  vinculado às visitas LB pelo número (ED-n). Exportada em .zip próprio
  (ED<n>_AAAA-MM-DD.zip, com fotos nomeadas ED<n>_Fnn.jpg), e não dentro do .zip dos
  laboratórios. Sanitários: inventário SA-1… e um bloco B-02 a B-11 por sanitário; o
  B-01 da ficha LB escolhe qual SA atende o laboratório.
- D10 Ficha fotográfica (modelo 6) descartada: a foto fica ligada à ocorrência e à planta.
  Sem fotos gerais (fachada, vista geral) por enquanto.

## Convenções
- HTML, CSS e JavaScript puros, sem build e sem dependências externas.
  O app inteiro fica em coleta/index.html enquanto for administrável.
- Interface e textos em português do Brasil.
- Mudança no formato do dados.json: incrementar VERSAO_FORM e registrar em
  docs/formato-dos-dados.md. Arquivos de versões anteriores devem continuar legíveis.
- Visitas já salvas nos tablets devem continuar abrindo após atualizações
  (migrar dados antigos, nunca descartar).
- Commits pequenos, mensagem em português, prefixo "Fase N:" quando for de fase.

## Regras
- O repositório e o GitHub Pages são PÚBLICOS. Nunca versionar dados de vistorias
  reais: exportações .zip, fotos, nomes, endereços, achados. Para testes use
  dados fictícios e não os commite.
- Nada específico de uma máquina (caminhos absolutos, credenciais, configurações
  locais) entra no repositório. Duas máquinas: git pull antes, commit e push ao fim.
- Não carregar scripts, fontes ou estilos de servidores externos.
- Antes de concluir uma fase, testar no navegador o que foi alterado.

## Em aberto
- Fotos vinculadas também a itens (não só a ocorrências)?
- Ficha da edificação (ED: grupos A, C, R, E, V, P): implementação planejada (D9); modelo em docs/referencias (não versionado), a ficha de 15/11/2026 está desatualizada em relação ao digital.
- Numeração fixa das ocorrências (anular em vez de excluir) — proposta para v0.2.
- Teste em tablet real e publicação no GitHub Pages.
- Ajustar o app à D8: mensagem pós-exportação e marcador "exportada" (ver achados em docs/teste-tablet.md).
