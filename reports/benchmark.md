# Benchmark de latence — german-credit, modèle v10

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 5.075 | 9.989 | 17.563 |
| onnx_python | 0.097 | 0.256 | 0.513 |
| onnx_batch_100 | 0.453 | 1.115 | 2.692 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x52.1
