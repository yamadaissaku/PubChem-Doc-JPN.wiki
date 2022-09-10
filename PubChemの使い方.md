# データベースの使い方 〜PubChemを中心に〜

# 自己紹介

* 山田一作（やまだいっさく）
  * 公益財団法人野口研究所　研究部　糖鎖情報科学研究室
    * issaku@noguchi.or.jp
    * yamadaissaku@gmail.com
    * ORCiD: https://orcid.org/0000-0001-9504-189X

### [公益財団法人野口研究所とは？](https://www.noguchi.or.jp/aboutus_history.php?lang=ja)

* [野口研究所の組織](https://www.noguchi.or.jp/aboutus_presentstate.php?lang=ja)
  
## 研究について

### 研究のキーワード

* [糖鎖](https://ja.wikipedia.org/wiki/%E7%B3%96%E9%8E%96)

![image](https://user-images.githubusercontent.com/2530360/189465941-4189036c-0d00-4ca0-ad49-6d9f2928b977.png)


* [Web 2.0](https://ja.wikipedia.org/wiki/Web_2.0)「ドキュメントの網」　⇒　[Web3](https://ja.wikipedia.org/wiki/Web3)「**データの網**」

* [セマンティック・ウェブ](https://ja.wikipedia.org/wiki/%E3%82%BB%E3%83%9E%E3%83%B3%E3%83%86%E3%82%A3%E3%83%83%E3%82%AF%E3%83%BB%E3%82%A6%E3%82%A7%E3%83%96)

  * **ウェブページの意味を扱うことを可能とする標準やツール群の開発**によってワールド・ワイド・ウェブの利便性を向上させるプロジェクト(wikipedia)

* [Resource Description Framework (RDF)](https://ja.wikipedia.org/wiki/Resource_Description_Framework)

  * RDFでは、主語 述語 目的語 の3つの要素で[リソース](https://ja.wikipedia.org/wiki/%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9)を表現する。
![image](https://user-images.githubusercontent.com/2530360/189465874-bd8af216-fbdd-4600-8a88-2db9173c2183.png)


  * [オントロジー (情報科学)](https://ja.wikipedia.org/wiki/%E3%82%AA%E3%83%B3%E3%83%88%E3%83%AD%E3%82%B8%E3%83%BC_(%E6%83%85%E5%A0%B1%E7%A7%91%E5%AD%A6))

    * 知識をある領域（ドメイン）内の「概念」並びに「概念間の関係」のなす[順序組]とみなしたときの形式的表現であり、そのドメイン内のエンティティ（実体）を理由付けしたり、ドメインを記述するのに使われる。(wikipedia)

* [オープンサイエンス](https://ja.wikipedia.org/wiki/%E3%82%AA%E3%83%BC%E3%83%97%E3%83%B3%E3%82%B5%E3%82%A4%E3%82%A8%E3%83%B3%E3%82%B9)

* [データベース](https://ja.wikipedia.org/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9)

* [リポジトリ](https://ja.wikipedia.org/wiki/%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA)

### 表記法

* [Symbol Nomenclature For Glycans (SNFG)](https://www.ncbi.nlm.nih.gov/glycans/snfg.html)
   *  The Symbol Nomenclature For Glycans (SNFG) is a community-curated standard for the depiction of simple monosaccharides and complex carbohydrates (glycans) using various colored-coded, geometric shapes, along with defined text additions.

![image](https://user-images.githubusercontent.com/2530360/189464989-61a37b11-b387-40b1-98c2-277a70e618dd.png)


* [Web3 Unique Representation of Carbohydrate Structures (WURCS)](https://www.wurcs-wg.org/)
  * Web3 Unique Representation of Carbohydrate Structures (WURCS), a new linear notation for representing carbohydrates for the Semantic Web. In this new format, it is possible to represent any published carbohydrate structure as a linear string, which can be used as a unique identifier for the Semantic Web.


`WURCS=2.0/3,5,4/[a2122h-1b_1-5_2*NCC/3=O][a1122h-1b_1-5][a1122h-1a_1-5]/1-1-2-3-3/a4-b1_b4-c1_c3-d1_c6-e1`


### オントロジー

* [GlycoRDF](https://github.com/ReneRanzinger/GlycoRDF)
  * GlycoRDF is a standard representation for storing Glycomcis data (glycan structures, publication information, biological source information, experimental data) in RDF.

* [GlycoCoO](https://github.com/glycoinfo/GlycoCoO)
  * Glycoconjugate Ontology (GlycoCoO) is a standard ontology for glycoconjugate data (glycoprotein/glycolipid structures, publication information, biological source information, experimental data).



### ポータルサイト＆データベース

* [GlyCosmos Glycoscience Portal](https://glycosmos.org/)
   * 糖鎖科学のポータルサイト、日本糖質学会公認

* [International Glycan Structure Repository (GlyTouCan)](https://glytoucan.org/)

* [GlycoNAVI](https://glyconavi.org/)

### [Glycoinformatics Consortium (GLIC)](https://glic.glycoinfo.org/)

# はじめに

世界最大のフリーで利用可能な化合物データベースであるPubChemについて、その仕組みやデータベースにおける化合物などの記述方法について説明する。そして、化合物をはじめとした各種検索方法や薬理および毒性試験における化合物の構造と活性データ検索について説明する。また、PubChemと連携している各種データベースについて、生体分子との関係性について説明する。

# PubChemを中心としたデータベースの概要

## PubChemとは？

# PubChemの利用方法

## PubChemの使い方

### GUI

### CLI

# PubChemの利用方法と関連データベース

