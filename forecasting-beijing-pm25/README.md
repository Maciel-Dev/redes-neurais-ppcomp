# Forecasting: temperatura em Pequim (Beijing PM2.5 Data)

Atividade de Redes Neurais: técnicas de forecasting da aula (`timeseries_dataset_from_array`, baseline Naïve, rede densa, Conv1D, LSTM e GRU com dropout recorrente) aplicadas a uma base diferente da Jena Climate.

* **Base:** Beijing PM2.5 Data (UCI), 43.824 medições horárias de 2010 a 2014 (PM2.5, ponto de orvalho, temperatura, pressão, vento, neve e chuva). Cópia em `data/pollution.csv`.
* **Tarefa:** prever a temperatura daqui a 24 h a partir das últimas 120 h (5 dias).
* **Notebook:** [`forecasting_beijing_pm25.ipynb`](forecasting_beijing_pm25.ipynb), executado com as saídas salvas.

| modelo | MAE teste |
|---|---|
| Naïve (último valor) | 2,69 °C |
| Densa | 2,72 °C |
| Conv1D | 2,86 °C |
| LSTM | 2,62 °C |
| LSTM + dropout recorrente | 2,36 °C |
| GRU empilhada + dropout | **2,34 °C** |

Para rodar: `pip install tensorflow pandas matplotlib` e executar o notebook nesta pasta.
