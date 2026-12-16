# Hyago Cardeal Santos

**Sistemas, suporte técnico e operações digitais** · São Bernardo do Campo, SP

[Portfólio interativo](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/hyago-cardeal-santos-ab200832/) · [Currículo público](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site/Hyago_Cardeal_Portfolio.pdf)

Sou formado em Gestão da Tecnologia da Informação. Minha experiência com suporte a usuários, treinamento e marketplaces orienta o que desenvolvo. Começo pelo trabalho da equipe, mapeio as decisões e testo os pontos em que um erro muda o resultado.

## Projetos

| Projeto | O que desenvolvi | Teste a demonstração |
| --- | --- | --- |
| [ANHUR](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site/#anhur) | Cadastros, pendências, relatórios e histórico de alterações para um fluxo antes distribuído entre três livros e quatro documentos digitais. | Finalize um registro e confira o total pendente. |
| [CFRR Championship](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site/#cfrr) | Inscrições, registro de tempos e publicação de rankings em um telão. | Mude o tempo de uma equipe e publique a classificação. |
| [Achados Prime](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site/#achados) | Coleta e revisão de ofertas de e-commerce. A automação da publicação está em desenvolvimento. | Compare o preço da oferta com o anterior. |

As simulações usam dados fictícios. Os repositórios de produção permanecem privados.

## Arquitetura e validação

```mermaid
flowchart TD
 A[Interface HTML e JavaScript] --> B[Google Apps Script]
 B --> C{Dados válidos?}
 C -->|Não| D[Revisão pelo usuário]
 D --> A
 C -->|Sim| E[Registro no Google Sheets]
 E --> F[Relatórios ou resultados]
```

O diagrama resume o padrão usado nos sistemas de gestão. No ANHUR, verifico permissões e transições de status. No CFRR, testo a separação entre resultados provisórios e publicados. No Achados Prime, verifico preços ausentes e duplicidade de links.

**Ferramentas** · JavaScript, HTML, CSS, Google Apps Script, Sheets, Excel, SQL e GitHub Actions. Uso IA como apoio à implementação, à documentação e aos testes.

## English

I work in IT support and digital operations in São Bernardo do Campo, Brazil. I have a degree in IT Management and hands-on experience training users and supporting e-commerce operations.

I built **ANHUR** to centralize administrative records and **CFRR Championship** to manage registrations, timing and published rankings. I am developing **Achados Prime** to validate product offers before publication. The [interactive portfolio](https://hyago-cardeal.nutty-lotus-2033.chatgpt.site) uses fictional data and keeps production code private.
