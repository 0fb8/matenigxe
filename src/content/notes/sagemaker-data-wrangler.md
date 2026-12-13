---
title: "SageMaker Data Wrangler は S3・Redshift・Snowflake などから学習データを取り込み、画面操作で前処理して、その手順を学習の流れに書き出せる"
date: 2026-12-14
tags: [aws, ai, ml]
---

SageMaker Data Wrangler は、機械学習の学習データを準備するための機能である。データの取り込みから前処理までを1つの画面で行い、決めた手順を学習の流れにそのまま渡せる。

取り込める先は AWS の中にとどまらない。

- AWS のサービス: S3、Redshift、Athena、EMR など
- AWS の外のサービス: Snowflake、Databricks などのデータウェアハウスやデータ基盤

取り込んだあとは、画面操作で次のような前処理を進める。

- 欠損値の補完、重複や外れ値の除去
- カテゴリの one-hot 化、標準化などの特徴量の変換
- 組み込みの変換で足りないところは、pandas や PySpark、SQL のコードで書く

前処理の前に、データの品質をまとめたレポートも作れる。クラスの数の偏りや、正解ラベルの情報が特徴量に紛れ込んでいないか（ターゲットリーク）などを確かめられる。

決めた手順は、そのまま SageMaker の処理ジョブや Pipelines、Feature Store などに書き出せる。画面で一度作った前処理を、学習のたびに同じように繰り返せる。

データを整える AWS のサービスには Glue もあり、目的で使い分ける。

| サービス | 主な用途 |
| --- | --- |
| SageMaker Data Wrangler | 機械学習の学習データを準備する。前処理の結果を SageMaker の学習につなげる |
| Glue（ETL ジョブ） | 分析や連携のために、データを大量に抽出・変換・ロードする。処理はコードで書く |
| Glue DataBrew | 分析向けのデータを、コードを書かずに画面操作で整える |

Glue でも学習データは作れるが、機械学習のための前処理をして SageMaker の学習につなげるなら、Data Wrangler が向いている。

現在の Data Wrangler は、SageMaker Canvas の中の機能としても提供されている。
