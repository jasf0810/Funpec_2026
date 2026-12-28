# Conteúdo do arquivo exportado

Cada visita gera um arquivo `ED<n>-LB<n>_AAAA-MM-DD.zip`, por exemplo `ED1-LB1_2026-12-23.zip`.

| Arquivo | Conteúdo |
|---|---|
| `dados.json` | Registro completo da visita (base para compilar os relatórios) |
| `itens.csv` | Uma linha por item da ficha: código, item, situação (C/NC/NA/ND), observação, flexibilização |
| `ocorrencias.csv` | Uma linha por ocorrência: nº, código, local, valor medido, observação, fotos |
| `fotos/` | Fotos em JPEG (lado maior de 1600 px), nomeadas `ED1-LB1_F01.jpg`, `F02`… |

Os `.csv` usam `;` como separador e codificação UTF-8, e abrem direto no Excel.

**Fonte oficial.** O `dados.json` é a fonte oficial da visita: contém tudo o que foi registrado (identificação, equipe, entrevista, fotos da planta, pendências etc.). `itens.csv` e `ocorrencias.csv` são cópias derivadas dele, geradas no momento da exportação, só para facilitar a abertura no Excel; a única coluna a mais é "Ficha" (o LB- da visita). Em caso de divergência, vale o `dados.json`. Não edite os CSVs à mão para corrigir dados: corrija na visita e exporte de novo.

## Estrutura do `dados.json`

```
formulario            versão da ficha (ex.: "ficha-laboratorio/0.1")
exportado             data e hora da exportação
visita_id             identificador interno da visita
identificacao         ed, edNome, lb, nome, resp, projetos, pav, ambientes,
                      data, ini, fim, equipe[], acomp, uso[], usuarios, planta
sanitarios            sanitário(s) acessível(is) que atendem o laboratório (B-01)
itens[]               codigo, item, situacao, observacao, flexibilizacao_possivel
ocorrencias[]         numero, codigo, local, valor, observacao, fotos[]
planta_fotos[]        fotos da planta ou croqui
entrevista            entrevistado, data, respostas[{pergunta, resposta}], observacoes_equipe
pendencias            erros[] (obrigatórias) e avisos[] no momento da exportação
```

Uma visita pode ser exportada com pendências; elas ficam registradas em `pendencias.erros` para serem resolvidas antes do relatório.
