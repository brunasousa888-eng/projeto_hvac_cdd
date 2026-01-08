🌡️ Projeto Machine Learning – Otimização de Consumo de Ar-Condicionado
📌 Visão Geral

Este projeto tem como objetivo analisar, prever e otimizar o consumo energético de sistemas de ar-condicionado, utilizando técnicas de Machine Learning aplicadas a dados climáticos e operacionais.
A solução busca reduzir custos, aumentar eficiência energética e justificar decisões de negócio com base em dados, podendo ser aplicada em residências, empresas ou ambientes corporativos.

🎯 Objetivos do Projeto
Prever o consumo energético do ar-condicionado
Identificar padrões de uso ineficientes
Sugerir ajustes automáticos ou estratégicos de operação
Reduzir custos em tempo real
Apoiar decisões de negócio com métricas e previsões

🧠 Onde entra o Machine Learning?

O Machine Learning é utilizado para:
Modelar a relação entre clima, uso e consumo energético
Prever consumo futuro
Simular cenários de economia
Apoiar decisões automáticas ou recomendações ao usuário

Modelo utilizado:
Random Forest Regressor
Boa performance com dados não lineares
Robusto a ruído
Fácil interpretação de importância das variáveis
📊 Dados Utilizados

Dados climáticos públicos ( INMET)
Temperatura
Umidade
Sensação térmica
Dados simulados ou reais de uso do ar-condicionado
Horário de funcionamento
Tempo ligado
Consumo estimado (kWh)
⚙️ Arquitetura do Projeto
├── data/
│   ├── raw/            # Dados brutos
│   ├── processed/      # Dados tratados
│
├── notebooks/
│   ├── exploratory/    # Análises exploratórias
│   ├── modeling/       # Treinamento de modelos
│
├── src/
│   ├── preprocessing.py
│   ├── features.py
│   ├── model.py
│   └── evaluation.py
│
├── outputs/
│   ├── models/         # Modelos treinados
│   ├── metrics/        # Resultados e métricas
│
├── README.md
└── requirements.txt
🔄 Pipeline do Projeto

Coleta dos dados climáticos
Limpeza e tratamento
Engenharia de features
Treinamento do modelo
Avaliação de performance
Geração de insights e recomendações

📈 Métricas de Avaliação

MAE (Mean Absolute Error)
RMSE (Root Mean Squared Error)
R² Score

💡 Funcionalidades Pensadas

Previsão de consumo diário/mensal
Comparação entre consumo real vs otimizado
Simulação de economia financeira
Recomendações de horários mais eficientes
Base para um aplicativo de gestão de eficiência energética

🚀 Possíveis Aplicações

App para residências inteligentes
Dashboard corporativo de consumo energético
Apoio a decisões de sustentabilidade (ESG)
Otimização de custos para empresas
Integração com IoT (termostatos inteligentes)

🔮 Próximos Passos

Testar outros modelos (XGBoost, LightGBM)
Integração com dados em tempo real
Criação de API
Desenvolvimento de interface (dashboard ou app)
Deploy em nuvem (Azure)

🧑‍💻 Tecnologias Utilizadas

Python
Pandas / NumPy
Scikit-learn
Matplotlib / Seaborn
Jupyter Notebook
Azure (Blob Storage / VM)

📎 Observações

Este projeto foi desenvolvido com foco em aprendizado prático, aplicação real de Machine Learning e valor para o usuário final, indo além de um modelo acadêmico.
