## Objective

* 観光地について自動的に特徴づけを行い、分類する
* 分類結果を用い、話者の嗜好に合った観光地の推薦を可能にする
* 話者の嗜好はあいまいであることを前提とし、対話は「提案」、「応答」、その評価により次の提案内容を切り替える、というスタイルとする

※応答の評価については、話者の表情・応答の音響的/言語的性質により行う。これについては、別途の研究に委譲する。

## Theme

* マルチモーダルな特徴づけを行う。即ち、観光地の情報は解説だけでなく写真などの映像的コンテンツもあるため、これらを含めたうえで特徴づけを行いたい

## Implementations

### make topic model

* PyMCを使用
* 映像とテキスト、双方からtopic modelを作成する
 * 文書・映像双方を合わせたtopic modelの構築としては、image annotationの論文が参考になる
 * [Topic Models for Image Annotation and Text Illustration](http://www.aclweb.org/anthology/N10-1125)
 * [Simultaneous Image Classification and Annotation](http://www.cs.cmu.edu/~chongw/papers/WangBleiFeiFei2009.pdf)
 * [Researchers Announce Advance in Image-Recognition Software](http://www.nytimes.com/2014/11/18/science/researchers-announce-breakthrough-in-content-recognition-software.html?_r=0)
   * [Deep Visual-Semantic Alignments for Generating Image Descriptions](http://cs.stanford.edu/people/karpathy/cvpr2015.pdf)
* 観光スポットの特徴をテキストと映像に分け、これをjoint topic modelにて表現する
* 映像については、今回はそこの特徴抽出までやっていると日が暮れるので、[Microsoft Project Oxford](https://www.projectoxford.ai/vision)の画像認識を使用し、物探認識を行いそれを画像へのタグとみなす(Referencesの論文参考)。

### calculate distances between topics

* 提案した観光スポットに対し、ユーザーからは肯定/否定の反応が返却される。肯定の場合似ている、否定の場合対極のスポットの提案を行うというスタイルになる
* この移動のため、トピック間の距離の算出が必要になる(観光スポット間の距離算出は、その組み合わせの多さからして現実的でない、と思われる)
* トピック分布の性質はphiで表現されるため、このKLDivを計算することで距離を算出する(※観光地の場合はthetaになる)->[参考](https://github.com/napsternxg/ipython-notebooks/blob/master/PyMC_LDA.ipynb)
* 結合トピックの場合はphiに加えpsiが加わる。phi/psiによる二次元軸の移動量を計算する必要があるが、ここは簡略化のため二乗距離に当てはめ計算する

### topic to spot/spot to topic

* topic to spotは推定結果としての`w`と`x`が利用できるのでこちらから推定(round robinで`w`/`x`からそれぞれ採用)
* spot to topicは上記同様推定結果を基に算出可能、なはず。

## References

* [Travel Recommendation via Author Topic Model Based Collaborative Filtering](http://link.springer.com/chapter/10.1007%2F978-3-319-14442-9_45)
 * [部分部分読める](https://books.google.co.jp/books?id=EkbyBQAAQBAJ&pg=PA392&lpg=PA392&dq=Travel+Recommendation+via+Author+Topic+Model+Based+Collaborative+Filtering&source=bl&ots=1qiVU3UH1i&sig=gqfw6JUle8JD__TIYbQB1_XGwKw&hl=ja&sa=X&ved=0CFcQ6AEwB2oVChMI-7i_t4r_xgIVAeKmCh0_igES#v=onepage&q&f=false)
 * 旅行の提案を行う際、既存の協調フィルタリングを利用するとデータが非常に疎なため正確にできない(旅行の頻度が低いため)
 * この研究ではユーザーの取った写真、そこに着けられたタグに注目した。写真のタグにトピックモデルを適用しユーザーの属性を推定し、それを元に協調フィルタリングを行った
* [実践 機械学習システム 4章 トピックモデル](http://www.amazon.co.jp/dp/4873116988)
 * トピックモデルを利用した類似度の判定についての解説有り。
 * gensimによりトピックモデルを作成し、各トピックにおける単語(corpus)の出現確率によりトピック間の距離を推定、それを元に似た文書の推定を行っていた
