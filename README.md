# Modelo de GMUD que passa no CAB

Modelo gratuito de Gestão de Mudança (GMUD) em Markdown, com as seções que o CAB costuma cobrar: escopo, riscos com mitigação, execução passo a passo, validação e rollback com critério objetivo.

> A maioria das GMUDs reprovadas cai em três pontos: rollback genérico, falta de teste em homologação e riscos sem mitigação. Este modelo obriga você a responder os três.

## Como usar

1. Baixe [GMUD-Modelo.md](GMUD-Modelo.md).
2. Preencha no editor que preferir (VS Code, Obsidian, Typora) ou cole na sua ferramenta de ITSM.
3. Para gerar Word: `pandoc GMUD-Modelo.md -o GMUD.docx`

## Seções do modelo

| # | Seção | O que o CAB procura |
| --- | --- | --- |
| 1 | Identificação | Tipo, risco, janela e aprovadores |
| 2 | Descrição | O que muda, por que agora e o custo de não fazer |
| 3 | Escopo | O que está dentro e, principalmente, o que está fora |
| 4 | Impacto e risco | Riscos com probabilidade, impacto e mitigação |
| 5 | Pré-requisitos | Evidência de teste, backup e comunicação |
| 6 | Execução | Passos numerados com responsável e validação |
| 7 | Validação | Como provar que deu certo |
| 8 | Rollback | Critério de acionamento, quem decide e passos de reversão |
| 9 | Comunicação | Público, canal e momento |
| 10 | Aprovações | Registro das decisões |
| 11 | Encerramento | Resultado real e lições aprendidas |

## Free x Kit GMUD completo

| Recurso | Free | Completo |
| --- | :---: | :---: |
| Modelo de GMUD em Markdown | ✅ | ✅ |
| Modelos em Word (DOCX) formatados e editáveis | — | ✅ |
| GMUD de exemplo preenchida (MFA via Acesso Condicional) | — | ✅ |
| Plano de rollback detalhado | — | ✅ |
| Modelo de runbook operacional | — | ✅ |
| Matriz RACI da mudança | — | ✅ |
| Checklists antes de submeter, antes e depois de executar | — | ✅ |
| Modelos de comunicado (aviso, início, conclusão, rollback) | — | ✅ |
| Atualizações por 12 meses | — | ✅ |

**[Conheça o Kit GMUD completo →](https://andre0silva.github.io/kits/gmud/)**

## Sobre o autor

André Ferreira, especialista em infraestrutura e segurança de identidade com mais de 15 anos em TI e anos levando mudanças críticas ao CAB em ambientes de grande porte.

[LinkedIn](https://www.linkedin.com/in/andreferreira-infrati/) · [Portfólio e guias](https://andre0silva.github.io)

## Licença

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR): use e adapte livremente, citando a fonte.
