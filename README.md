# Funpec_2026

Ficha digital de campo para o levantamento de acessibilidade dos laboratórios da UFRN (Projeto 125/2026 – FUNPEC/UFRN).

O formulário é um app web que roda no Chrome de tablets Android e funciona sem internet depois de instalado. Os dados ficam no próprio tablet e saem dele somente quando a equipe exporta a visita, num arquivo `.zip` salvo no Google Drive.

**Endereço do formulário:** `https://<usuario>.github.io/Funpec_2026/`
(substitua `<usuario>` pelo nome da conta do GitHub após ativar o GitHub Pages)

## Estrutura

```
Funpec_2026/
├── index.html            página inicial com o link e as instruções de instalação
├── icon-192.png
├── coleta/               o formulário (app)
│   ├── index.html        todo o app: ficha, itens, ocorrências, entrevista, exportação
│   ├── sw.js             guarda o app no tablet para uso sem internet
│   ├── manifest.webmanifest
│   ├── icon-192.png
│   └── icon-512.png
└── docs/
    ├── instalacao.md     publicação no GitHub Pages e instalação nos tablets
    └── formato-dos-dados.md   conteúdo do .zip exportado
```

## Versões

| Versão | Data | Alterações |
|---|---|---|
| 0.1 | 23/12/2026 | Protótipo: identificação, equipe (mín. 2), itens T/P/L/B/S, ocorrências com fotos, entrevista, verificação de pendências, exportação .zip |

Ao publicar uma nova versão, altere a constante `VERSAO` em `coleta/sw.js`; os tablets baixam a atualização na próxima vez que abrirem o app com internet.

## Atenção

Este repositório é público (exigência do GitHub Pages no plano gratuito). **Não envie para cá** arquivos exportados em campo, fotos ou dados de pessoas entrevistadas: eles vão para a pasta "Visitas Realizadas" no Drive do projeto.
