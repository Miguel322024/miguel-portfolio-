# RPA Corporativo: Relações Trabalhistas

Robôs em produção em uma empresa do varejo automotivo. Por confidencialidade, este repositório descreve as soluções e não contém código, credenciais nem dados da empresa.

**14 robôs em produção · ~557 h/mês liberadas (estimadas) · ~98% de redução de tempo**

## Padrão técnico dos robôs

- Python 3 (Playwright/Selenium, requests), Power Automate Cloud e Desktop
- Integração por API: Senior HCM (REST e SOAP), CSGR/GLPI, Microsoft Graph, V360, Digibee
- Log de cada execução e de cada item processado em Oracle
- Relatório por e-mail ao final da execução, com erros técnicos e de negócio separados
- Execução agendada em VM Windows; um robô em contêiner na AWS (ECS)
- Painel de monitoramento no Qlik, alimentado pelos logs
- Documentação com PDD e fluxo BPMN aprovados pela área

## Robôs

| Robô | O que faz | Frequência |
|---|---|---|
| Rescisão | Lê os chamados no CSGR, analisa no Senior os impedimentos (estabilidade, PCD) e gera os documentos rescisórios | Dias úteis, 4x/dia |
| Admissão | Lê os chamados, valida por OCR os documentos na Admissão Digital do Senior (API) e envia o contrato para assinatura | Dias úteis, 2x/dia |
| Férias | Busca os documentos de férias no Senior e envia para assinatura eletrônica no GED | Dias úteis |
| Espelhos de Ponto | Emite os espelhos de ponto da empresa, confere assinaturas e atualiza a planilha de controle | Dias úteis, 9h |
| Período de Experiência | Gera os relatórios de contratos a vencer e envia por e-mail para 39 filiais | Quinzenal/mensal |
| Advertência | Calcula intervalo de almoço, verifica reincidência e classifica em orientação ou advertência | Mensal |
| Faltas e Marcações Inválidas | Envia o relatório semanal de faltas e marcações inválidas | Semanal |
| Conciliação de pagamentos (Santander) | Cruza pagamentos do portal bancário com os líquidos do Senior (folha, adiantamento, férias, rescisão) e salva comprovantes | Diária, semanal e mensal |
| Comissões e Campanhas | Confere o arquivo de comissões do ERP com o Senior e aponta divergências | Mensal |
| Boletos Unimed | Baixa boletos e demonstrativos no portal e salva no SharePoint | Mensal |
| Notas Unimed (API V360) | Processa notas fiscais via API | Mensal |
| Convênio Farmácia | Baixa boleto, nota fiscal e demonstrativo de cada filial no portal e salva no SharePoint | Mensal |
| Criação de Pastas | Cria a estrutura de pastas no SharePoint (Power Automate Cloud) | Mensal |
| Aprovação de pedidos (Localiza) | Aprova pedidos no portal de fornecedores; roda em contêiner na AWS (ECS), com Playwright e APIs via Digibee | Diária |

## Impacto (estimativa mensal)

| Robô | Manual | Robô | Redução |
|---|---|---|---|
| Rescisão | ~180 h | ~3,7 h | ~98% |
| Admissão | ~140 h | ~0,5 h | ~99% |
| Santander | ~69 h | ~2 h | ~97% |
| Espelhos de Ponto | ~66 h | ~0,9 h | ~98% |
| Férias | ~44 h | ~0,5 h | ~99% |
| Demais robôs | ~68 h | ~2 h | ~97% |

Tempos manuais informados pela área. Um dia de trabalho equivale a 8 h e o mês tem 22 dias úteis.

## Monitoramento

Painel no Qlik lê apenas os logs do Oracle. Mostra execuções do dia, atrasos, erros e efetividade (itens processados com sucesso sobre o total) de cada robô.
