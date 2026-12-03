# CNN no MNIST a partir dos arquivos originais

Notebook: [`cnn_mnist_original.ipynb`](cnn_mnist_original.ipynb)

A base MNIST é baixada nos quatro arquivos IDX originais (`train-images-idx3-ubyte.gz`, `train-labels-idx1-ubyte.gz`, `t10k-images-idx3-ubyte.gz`, `t10k-labels-idx1-ubyte.gz`), com conferência de MD5, sem usar `keras.datasets`. O notebook lê o formato IDX com `gzip` + `struct` + NumPy, normaliza os pixels, faz o reshape para `(N, 28, 28, 1)`, gera o one-hot dos rótulos e separa 5.000 imagens para validação.

A CNN (2 blocos Conv-BatchNorm-ReLU + MaxPool + Dropout, seguidos de Dense 128 e softmax) foi treinada com Keras e atingiu **99,49% de acurácia no teste**.

Para executar: `pip install tensorflow numpy matplotlib scikit-learn jupyter`. Os arquivos baixados ficam em `mnist_raw/` (ignorada pelo git).
