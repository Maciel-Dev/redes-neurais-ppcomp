# Análise de sentimento da base IMDB com a `pipeline` do Hugging Face

Notebook: [`imdb_pipeline_sentimento.ipynb`](imdb_pipeline_sentimento.ipynb)

Classificação das 25.000 reviews do conjunto de teste da base IMDB ([aclImdb_v1](https://ai.stanford.edu/~amaas/data/sentiment/)) com `pipeline("sentiment-analysis")` da biblioteca `transformers` (modelo padrão `distilbert-base-uncased-finetuned-sst-2-english`, sem treino adicional). O notebook também reproduz manualmente as etapas da seção *Behind the pipeline* do Hugging Face NLP Course (tokenizador → modelo → softmax) e compara as predições com os rótulos reais.

| Métrica | Valor |
|---|---|
| Acurácia | 0,8922 |
| F1 macro | 0,8922 |
| ROC AUC | 0,9594 |
| Acurácia em reviews > 512 tokens (truncadas) | 0,8308 |

Para executar: `pip install transformers torch pandas scikit-learn matplotlib jupyter`. A base (~80 MB) e o modelo são baixados automaticamente.
