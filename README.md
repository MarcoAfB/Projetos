# Marco Antonio França Benjamim — Projects & Open Source

Computer Science undergraduate at UTFPR working across software engineering,
machine learning, time-series forecasting, computer vision, and applied research.

My current work includes open-source robotics contributions, tested ML research
pipelines, multimodal physiological-data analysis, and computer vision.

---

## Featured Projects

### [Futsal Match Analysis from Video — Undergraduate Thesis](https://github.com/MarcoAfB/futsal-vision-pipeline)

**Python · YOLO26 · BoT-SORT · Homography · SigLIP · pytest**



https://github.com/user-attachments/assets/4dfed12b-5cea-4bde-be10-2976387b3e83



Pipeline that turns ordinary futsal video, filmed by a single camera, into match
statistics: ball possession, the areas each team occupies, and how far players
move. The goal is a cheaper alternative to the expensive sensors used by
professional teams.

Separate models find the ball, the players, and the court reference points. The
players are then followed through the video, placed on a map of the court, and
sorted into teams by the look of their shirts. Everything drawn on the video is
automatic, and this match is not among the 14 annotated matches used to train,
validate, and test the system.

**Work in progress.** So far, the focus has been on choosing the model size,
dividing the tasks, and finding better ways to solve each one, such as sorting
players into teams in a later step instead of asking one detector to do it all.
Model optimization is still to come, so the video shows some mistakes.

### [ReSeq ROS2 — Open-Source Contribution](https://github.com/Team-Isaac-Polito/reseq_ros2/pull/120)

**Python · ROS2 · OpenCV · Git/GitHub**

Contributed to Team ISAAC's ROS2 robotics stack by implementing class-label
visualization for YOLO detection bounding boxes.

The contribution included readable text backgrounds, edge-of-frame handling,
Git submodule debugging, and documentation updates. The implementation was
submitted through **Pull Request #120**, addressing **Issue #113**.

**[View Pull Request #120](https://github.com/Team-Isaac-Polito/reseq_ros2/pull/120)**

---

### [Soybean Price Forecasting — Hybrid LSTM+LLM](https://github.com/MarcoAfB/soybean-price-forecasting-lstm-llm)

**Python · PyTorch · Transformers · pytest · Optuna**

End-to-end research pipeline for next-day soybean price forecasting using
historical prices and sentiment extracted from more than **27,000 Brazilian
agribusiness news articles**.

The repository implements data acquisition, preprocessing, sentiment inference,
forecasting, statistical and economic evaluation, and regression tests designed
to protect causal alignment, prevent data leakage, and improve reproducibility.

The strongest hybrid trading strategy achieved **58.27% cumulative return** and
statistically significant excess return over the buy-and-hold benchmark
(**p ≈ 0.003**). In predictive performance, the hybrid model and naive benchmark
remained statistically equivalent in the 90% Model Confidence Set.

---

### [Multi-Horizon Corn Price Forecasting](https://github.com/MarcoAfB/previsao-preco-milho-multihorizonte)

**Python · PyTorch · Optuna · Time-Series Forecasting**

Configurable forecasting framework for Brazilian monthly corn prices at
**t+1, t+2, and t+3** horizons.

The project compares LSTM and Transformer architectures with ARIMAX,
persistence, and moving-average baselines under strict temporal validation.
It includes Bayesian hyperparameter optimization, expanding-window backtesting,
reproducible experiment configurations, checkpoints, multiple evaluation
metrics, and statistical model comparison using the Model Confidence Set.

The framework evaluates different representations of the target series and the
effect of exogenous market variables such as the USD/BRL exchange rate and
CBOT corn prices.

---

### [ECG Heartbeat Classification with LSTMs and Bayesian Optimization](https://github.com/MarcoAfB/ECG-Heartbeat-Classification)

**Python · LSTM · Bayesian Optimization · Time Series**

This end-to-end project develops a heartbeat classifier (MIT-BIH dataset) that
corrects flawed methodologies frequently seen in public solutions. The objective
was to create a model that is not only accurate but also reliable and
generalizable.

The solution is built on three pillars: the use of an LSTM network to model the
sequential nature of the data; the choice of the F1-Score as the primary metric
to handle severe class imbalance; and the application of Bayesian Optimization
(Ray Tune/Optuna) for an efficient and intelligent hyperparameter search.

A key engineering decision was the management of computational cost: the
optimization was performed on a smaller, pragmatically balanced dataset, and
only the champion configuration was trained on the ideal dataset (balanced with
over-sampling). This approach allowed for a robust exploration of the search
space within resource constraints. The final model achieved an F1-Score of
**0.925** on the test set, demonstrating high effectiveness in detecting all
arrhythmia classes.

---

## Additional Projects

### [Sistema de Recomendação de Produtos](https://github.com/MarcoAfB/Sistema_de_Recomendacao_de_Produtos)

Com os dados obtidos, será levado em consideração que são pertencentes a um
único e-commerce e o algoritmo utilizado para recomendações tem como objetivo
converter o número de interações com o produto em maior número de compras
possível, por isso serão tomadas decisões em busca disso, como por exemplo, não
iremos recomendar produtos que não são das medidas do cliente.

Exemplos do Resultado do algoritmo:

![1](https://user-images.githubusercontent.com/118749134/205461727-468ca975-e1ab-4f94-b4e8-3fc11decdc7d.png)
![2](https://user-images.githubusercontent.com/118749134/205461729-9341971e-c49d-4247-b3cb-74837369cac6.png)

---

### [Cliente Churn com PySpark](https://github.com/MarcoAfB/Cliente_churn-Pyspark-)

O objetivo do projeto é criar um modelo que possa identificar, pelas atitudes
dos usuários, um possível cancelamento na inscrição do serviço. Nele, além das
bibliotecas que normalmente utilizo (pandas, numpy, scikit-learn, etc.), foi
usado pyspark, a intenção era ganhar mais familiaridade com a tecnologia e
poder aplicar o que vem sendo estudado.

---

### [Previsão de Sucesso de Startups](https://github.com/MarcoAfB/Prevendo_Sucesso_de_Start_Ups)

O projeto irá buscar analisar e melhor prever o futuro de uma start-up, se
baseando nos dados coletados em Kicksatarter que, segundo eles, são: "As
campanhas do Kickstarter transformam ideias em realidade. É onde os criadores
compartilham novas visões para o trabalho criativo com as comunidades que se
reunirão para financiá-los".

---

### [Compactação de Imagem com K-Means](https://github.com/MarcoAfB/KMeans_Compactacao_de_Imagem)

Projeto de compactação de imagem, o objetivo é diminuir a quantia de espaço
necessário para armazenar uma imagem tendo ainda uma qualidade aceitável.

O método utilizado assume que pixels próximos tendem a ter a mesma cor. Iremos
então juntar pixels em quadrados, assim, não passamos a considerar apenas 1
pixel individualmente e sim um grupo (isso não ocorre se o agrupamento for
1x1). Esse agrupamento de pixel é transformado em uma fileira em um conjunto de
dados 2D, que então irá passar por um algoritmo de cluster, sendo o usado
K-means, para poder identificar os grupos que são similares para então
representá-los com apenas uma cor ao invés de várias cores muito parecidas.
Isso tende a reduzir o espaço de armazenamento, pois é tirado proveito dessa
característica que vários pixels terão a mesma cor.

---

### [Classificação de Plantas com CNN](https://github.com/MarcoAfB/CNN_Network_Classificando_Plantas)

Comecei a estudar um pouco sobre como A CNN funciona, e então, com imagens
retiradas da internet, testei e coloquei em prática o que vinha sendo estudado.

---

### [Inteligência Artificial — Artificial Intelligence: A Modern Approach](https://github.com/MarcoAfB/Inteligencia_Artifical)

A principal intenção é colocar em prática os conhecimentos adquiridos do livro
artificial intelligence approach, sendo por projetos de estudo indicados por
ele, como também alguns em situações mais práticas às quais eu entendo se
encaixar.
