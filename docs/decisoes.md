# Decisões do projeto

| Nº | Data | Decisão | Motivo |
|---|---|---|---|
| D1 | 23/12/2026 | Dados durante a vistoria ficam em IndexedDB no aparelho, com salvamento automático a cada alteração; visitas retomadas pela lista inicial; uso de navigator.storage.persist(). | Não perder dados em campo, sem depender de internet nem de ação manual de salvar. |
| D2 | 23/12/2026 | Offline via PWA (manifest + service worker com cache), instalada pelo Chrome ("Adicionar à tela inicial"). Ao mudar o app, alterar VERSAO em coleta/sw.js. | O app precisa funcionar sem internet nos tablets; a troca de VERSAO força a atualização do cache. |
| D3 | 23/12/2026 | Saída em .zip por visita (dados.json com versão do formulário, itens.csv, ocorrencias.csv com ";" e BOM UTF-8, fotos/), compartilhado pelo Android (navigator.share) com download como alternativa. | Um arquivo único e autocontido por visita, fácil de salvar no Drive e de compilar fora do app; CSV com ";" e BOM abre corretamente no Excel em pt-BR. |
| D4 | 23/12/2026 | Fotos por <input type=file capture=environment>, reduzidas a 1600 px, JPEG 0,82, nome automático ED<n>-LB<n>_Fnn.jpg, vinculadas a ocorrências e à planta. | Reduzir o tamanho dos arquivos mantendo legibilidade, e identificar cada foto sem digitação em campo. |
| D5 | 23/12/2026 | Equipe com no mínimo 2 pessoas; todos os membros respondem pelo levantamento. | Garantir dupla de verificação e responsabilidade compartilhada pelos dados. |
| D6 | 23/12/2026 | Validação com pendências obrigatórias e avisos; exportar com pendências é permitido, e elas são registradas no dados.json. | Não bloquear a entrega dos dados em campo, mantendo rastreável o que ficou incompleto. |
