# いままでの知見を貯める場所

## feature selection
- null importance
- 変動係数
- plasticc の onodera-san method
    - (normed-gain + normed-split) で rank をつけ、top-10 + %3 番目の feature を使って作った３つの models を混ぜる

## NN architecture
- LGBM の importance に応じて embedding layer の unit_num を変える
- FC の代わりに GRU を適用 (talking data の bestfitting)
    - LSTM の方が良かった
- SE は計算量増えないし毎回強いので入れるべき
- shake-shake regularization (効いてる...？)
- 大きい network の方が学習回数が少ない -> GPU 使用率的に増やすという選択...？

## Categorical features
#### Count Vectorizer での categorical vectorizer
LDA は効くが NMF は効かないことが多いらしい  
https://www.kaggle.com/c/talkingdata-adtracking-fraud-detection/discussion/56475
https://www.slideshare.net/TakanoriHayashi3/talkingdata-adtracking-fraud-detection-challenge-1st-place-solution

#### ☆ ２段階 target encoding
category A, B, ...、 target と相関の高い category Z、 target がある時、category Z を target encoding した値に対して category A, B, ... を encoding する。