## Basic Knowledge

### Model

ベイズ推定>ナイーブベイズ>トピックモデル、というのが大きな流れ。
モデルの解説については、こちらが分かりやすい(PyStanベースだがあまり関係ない)。

* [トピックモデルシリーズ 1 概要](http://heartruptcy.blog.fc2.com/blog-entry-94.html)

ポイントとなる事前/事後分布の考え方については、以下が分かりやすい

* [ベイズ統計ってなに？ 第3回「ベイズの定理　ここが始まり」](http://blog.jma-net.jp/article/178869644.html)

そもそもなんでMCMCで推定できるのか、については以下が分かりやすい。あと、共役分布についても。

* [ベイズ統計ってなに？ 第5回　「ベイズを理解するための難所」](http://blog.jma-net.jp/article/186511758.html)

それと、トピックモデル全般についてはこちら

* [トピックモデル (機械学習プロフェッショナルシリーズ)](http://www.amazon.co.jp/dp/4061529048)

これらを読むことで、パラメーターを分布に当てはめることでモデルを設計し、パラメーターをMCMCによって推定する、という流れがつかめるようになる、はず。

### Implementation

トピックモデル(LDA)を直接実装しているのはgensim。MCMCサンプラーであるPyStan/PyMCでも実装することができる。
手軽に使うならgensimだが、PyStan/PyMCは理論的な背景を確認しながら作れるので、勉強には良い。それと、複雑なモデルを組むことができる(ただ、PyMCはデータ量が多いとメモリが飛んだりする)。

* gensim
 * トピックモデルを直接利用可能なライブラリ
 * ワンライナーでLDAを実行可能。その分、汎用性は低い
 * [online trainingの実装](https://radimrehurek.com/gensim/models/ldamodel.html)など、実務的な内容も組み込んでいる
 * Windowsでも動作可能(condaで入るみたい)

* PyStan
 * モデルを一旦C++ソースに変換し実行するため、高速に動作する
 * 多数の言語から使用可能(R/Pythonなど。元はC++)
 * ただ、そのためかモデルの記述はテキストベースで、宣言的ではない
 * Windows/Python3で動かすのはほぼ不可能

* PyMC
 * Pythonで実装されたMCMCサンプラー
 * モデルが宣言的に書ける
 * 研究用途っぽく、アプリに組み込むような機能には弱い印象。[online training](http://stackoverflow.com/questions/19439892/online-bayesian-learning-in-pymcupdating-posterior-beliefs-repeatedly)は、モデルを作り直してパラメーターの初期値セットみたいな感じになるよう。
 * PyMC3という次期バージョンを作成中(2015/8現在ではまだベータ版)
 * Windowsでも動作可能

PyMCベースでのチュートリアル

* [PyMC Tutorial #1: Bayesian Parameter Estimation for Bernoulli Distribution](http://alfan-farizki.blogspot.jp/2015/07/pymc-tutorial-bayesian-parameter.html)
* [PyMC Tutorial #2: Estimating the Parameters of A Naïve Bayes (NB) Model](http://alfan-farizki.blogspot.jp/2015/07/pymc-tutorial-2-estimating-parameters.html)
* [PyMC Tutorial #3: Latent Dirichlet Allocation (LDA) using PyMC](http://alfan-farizki.blogspot.jp/2015/07/pymc-tutorial-3-latent-dirichlet.html)

全体の流れとしては、以下が参考になる。

* Gensimでの解説 [Topic Modeling for Fun and Profit](http://radimrehurek.com/topic_modeling_tutorial/2%20-%20Topic%20Modeling.html)
* PyMCでの解説 [PyMCによるLDAの実装](https://github.com/napsternxg/ipython-notebooks/blob/master/PyMC_LDA.ipynb)

### Evaluation

トピックモデルにおける精度の指標については、パープレキシティという指標がある。

* パープレキシティについて: [LDA のパープレキシティを使うとき](http://d.hatena.ne.jp/n_shuyo/20120321/perplexity)
 * [Perplexity To Evaluate Topic Models](http://qpleple.com/perplexity-to-evaluate-topic-models/)

[gensimでは簡単に算出できる](http://stackoverflow.com/questions/19615951/topic-models-evaluation-in-gensim)。

カルバック・ライブラー・ダイバージェンス(KLdiv)という指標もある。こちらは分布同士の近さの指標で、一般的にはトピック間のKLdivが離れている方がよく分類できているということになる。

### Visualize

 * [Visualizing topic models](https://de.dariah.eu/tatom/topic_model_visualization.html)
 * [Document Clustering with Python](http://brandonrose.org/clustering)

## Advanced Article

* [Supervised LDA](http://www.ism.ac.jp/~daichi/lectures/H24-TopicModel/ISM-2012-TopicModels_day2_4_supervised.pdf)
 * Amazonのレビューのような連続値の補助情報を、LDAから予測させるモデル。
* [PLSAとLDAの違い](http://www2.deloitte.com/jp/ja/pages/deloitte-analytics/articles/analytics-plsa.html)
* [Self-disclosure topic model for Twitter conversations](http://uilab.kaist.ac.kr/research/ACLJWSDPA14/ACLWorkshop_bak_lin_oh.pdf)
 * 自己開示の度合い(信頼感ともいえる？)をTopic Modelから推定する
