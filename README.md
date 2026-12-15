# SIFT + NBNN の画像分類

2014 年の実験です。Naive Bayes Nearest Neighbor で SIFT 記述子をクラスに割り当てます。眼画像専用の `SIFT_Feature_for_eye_images` と処理は近く、こちらは一般の good / bad ディレクトリを入力にします。保守していません。

## 使い方

```bash
sh ex_file.sh good_data bad_data
```

- 第 1 引数が一方のクラス、第 2 引数がもう一方
- テストディレクトリはシェルスクリプト内のパス
- `sift_sh_NBNN.py` の先頭引数は前処理済み画像

## 主なファイル

- `sift_sh_NBNN.py` `sift_sh_NBNN_file.py` 分類
- `get_desc.cpp` `get_descriptor.py` `get_all_desc.sh` 記述子
- `nbnn.cpp` `k-nn1.hpp` 近傍
- `each_experiment.sh` `experiment_calc.py` `make_test_data.py` 実験の繰り返し
- `draw.py` `draw_file.py` 結果の図

ビルド成果物 `a.out` は削除しました。
