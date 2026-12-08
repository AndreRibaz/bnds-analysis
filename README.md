Esta base reúne o histórico de financiamentos concedidos pelo BNDES para empresas e órgãos públicos no Brasil. Ela mostra quem pediu o recurso (nome_cliente), onde o projeto será feito (sigla_uf) e para qual setor ele se destina (setor_bndes). Na prática, funciona como um extrato transparente para acompanhar onde o dinheiro do banco está sendo investido.

- Base de Operações Não Automática: Concentra grandes projetos de infraestrutura, expansões industriais, financiamentos estruturados e operações estratégicas.
- Devido ao valor elevado, à complexidade técnica ou às exigências do programa, passa por análise e aprovação específica da equipe do BNDES.


# 1. Problema de negócio e objetivo do projeto

## 1.1 Qual é o problema de negócio?

- Um gestor financeiro do BNDES precisa melhorar o planejamento da demanda de crédito e a alocação de capital para operações não automáticas. Ele se beneficiaria muito se pudesse prever o valor total contratado (`valor_contratado`) de novos projetos com base no perfil do cliente, localização geográfica, permitindo otimizar a gestão de liquidez, avaliar riscos e identificar antecipadamente solicitações de crédito fora do padrão.

# 2. Escopo do projeto e metadados

## 2.1 Quais são os objetivos específicos do projeto?

- **i. Entender e preparar os dados:** Construir e consolidar as camadas bronze, silver e gold, bem como vefiricar e validar a qualidade dos dados, valores ausentes, inconsistências, outliers e categorias com baixa frequência.
    
- **ii. Análise Explanatória:** aplicar frequências, histogramas, média, mediana, quartis, percentis e desvio padrão para entender a distribuição e caracterizar valor_contratado, prazos, portes, setores, UFs e regiões do país.

- **iii. Aplicar regressão e modelos preditivos:** estimar modelos de regressão linear simples, múltipla, com avaliações, medir WAPE, RMSE, R² e erro por segmento; Avaliar variáveis explicativas da base.


## 2.2 Metadados e Fontes de Dados

- **Autor:** André Felipe Cicco Ribas
    
- **Data:** Agosto de 2026
    
- **Fonte dos Dados:** [Base dos Dados]([https://basedosdados.org/](https://basedosdados.org/dataset/2810837f-e52b-4da0-a4e9-e7ad4109ffe7?table=fde61c15-fffd-4de3-840d-bd6ba2c85d1d)) ( [Fonte primária](https://www.bndes.gov.br/wps/portal/site/home/transparencia/centraldedownloads/!ut/p/z1/jZBBC4JAEIV_jddmatfKbmuZlhsKEdpeYiVTwdzYtX5_Up2kpDkMvOF778GAgBREIx9VIdtKNbLu9FFMT9wJvYBGyHHvEmSr2cbmvoN0SyB5AfhjGIL4xz8AiOH4BESvgsRrZAEfH-jOxUlI-0C0IV4HLLlNvXDsO-QDDJRsQRS1yt7_YE1G5gUInV9ynevRXXfnsm1vZmGhhZk0-VmZs-zWSOnCwm-mUpkW0j4Lt-shxSq-JnPDnl8eC3E!/dz/d5/L2dBISEvZ0FBIS9nQSEh/#) )
  
- **Conjunto de Dados / Tabela:** `basedosdados.br_bndes_operacoes_contratadas.operacoes_nao_automaticas`
    
- **Provedor dos Dados:** Banco Nacional de Desenvolvimento Econômico e Social (BNDES)
    
- **Cobertura Temporal:** Janeiro de 2002 – Junho de 2026
    
- **Licença dos Dados:** Dados Abertos / Domínio Público (Lei de Acesso à Informação)
