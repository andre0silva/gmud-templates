---
title: "Gestão de Mudança (GMUD)"
subtitle: "Modelo para submissão ao CAB"
---

# 1. Identificação

| Campo | Preenchimento |
| --- | --- |
| Número da GMUD | |
| Título | _Verbo + objeto + escopo. Ex.: "Habilitar MFA obrigatório para usuários do Financeiro"_ |
| Tipo | ( ) Normal  ( ) Padrão (pré-aprovada)  ( ) Emergencial |
| Categoria de risco | ( ) Baixo  ( ) Médio  ( ) Alto |
| Solicitante | |
| Executor | |
| Aprovador técnico | |
| Aprovador de negócio | |
| Data de submissão | |
| Janela de execução | Início: ____/____/______ ____:____  Fim: ____/____/______ ____:____ |
| Chamados relacionados | |

# 2. Descrição da mudança

## 2.1 O que será feito

_Descreva em 3 a 5 frases, sem jargão desnecessário. O CAB precisa entender o que muda sem ler o anexo técnico._

## 2.2 Justificativa

_Por que agora? Qual problema, risco, exigência de auditoria ou ganho de negócio motiva a mudança?_

## 2.3 O que acontece se não for feita

_Consequência de adiar ou não executar._

# 3. Escopo

| Item | Detalhe |
| --- | --- |
| Sistemas e serviços afetados | |
| Ambientes | ( ) Produção  ( ) Homologação  ( ) DR |
| Usuários ou áreas impactadas | |
| Quantidade aproximada de usuários | |
| Fora do escopo | |

# 4. Análise de impacto e risco

## 4.1 Impacto durante a execução

| Pergunta | Resposta |
| --- | --- |
| Há indisponibilidade? Por quanto tempo? | |
| Usuários precisam fazer algo? | |
| Afeta integrações ou outros sistemas? | |

## 4.2 Riscos

| # | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| R1 | | Baixa / Média / Alta | Baixo / Médio / Alto | |
| R2 | | | | |
| R3 | | | | |

# 5. Pré-requisitos

- [ ] Teste executado em homologação (evidência anexada)
- [ ] Backup ou exportação da configuração atual
- [ ] Acessos e permissões confirmados para o executor
- [ ] Comunicado enviado aos usuários impactados
- [ ] Suporte (Service Desk) avisado
- [ ] Plano de rollback revisado pelo aprovador técnico

# 6. Plano de execução

| Passo | Ação | Responsável | Duração estimada | Validação |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |

# 7. Plano de validação (pós-mudança)

| # | Teste | Resultado esperado | Responsável |
| --- | --- | --- | --- |
| V1 | | | |
| V2 | | | |
| V3 | | | |

# 8. Plano de rollback

| Item | Detalhe |
| --- | --- |
| Critério para acionar o rollback | _Ex.: falha em qualquer validação V1 a V3, ou mais de X chamados em 30 minutos_ |
| Quem decide | |
| Tempo máximo para decidir | |
| Tempo estimado do rollback | |

| Passo | Ação de reversão | Responsável |
| --- | --- | --- |
| 1 | | |
| 2 | | |
| 3 | | |

# 9. Comunicação

| Momento | Público | Canal | Responsável |
| --- | --- | --- | --- |
| Antes (D-2) | | | |
| Início da janela | | | |
| Conclusão | | | |
| Em caso de rollback | | | |

# 10. Aprovações

| Papel | Nome | Decisão | Data |
| --- | --- | --- | --- |
| Aprovador técnico | | ( ) Aprovado ( ) Reprovado | |
| Aprovador de negócio | | ( ) Aprovado ( ) Reprovado | |
| Segurança da informação | | ( ) Aprovado ( ) Reprovado | |
| CAB | | ( ) Aprovado ( ) Reprovado | |

# 11. Encerramento

| Campo | Preenchimento |
| --- | --- |
| Resultado | ( ) Sucesso  ( ) Sucesso com ressalvas  ( ) Rollback executado |
| Início e fim reais | |
| Incidentes gerados | |
| Lições aprendidas | |
