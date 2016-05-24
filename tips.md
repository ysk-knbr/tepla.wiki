
![](img/tepla002.png)
 

  ------------------------------ --------------------------------------- -------------------------------- ----------------------------------
  [Top](index.md)              [TEPLAについて](about.md)             [ダウンロード](download.md)    [マニュアルなど](documents.md)
  [インストール](install.md)   [メーリングリスト](mailinglists.md)   [ベンチマーク](benchmark.md)   [License](license.md)
  [Tips](tips.md)                                                                                       [English](index_e.md)
  ------------------------------ --------------------------------------- -------------------------------- ----------------------------------


Tips
====

Mac OS X : El Capitanについて (2015年12月15日)
----------------------------------------------

El
CapitanにアップデートするとTEPLAをインストールできなくなる件について.\
/usr/local/にGMPライブラリやOpenSSLをインストールしていると,新しいOSではコンパイルの際includeファイルなど探索しなくなる.

  -----------------------------------------------
  **export C\_INCLUDE\_PATH=/usr/local/include\
  export LIBRARY\_PATH=/usr/local/lib**
  -----------------------------------------------

上記を.bash\_profileに記述することで利用可能.\

[Laboratory of Cryptography and Information Security, University of
Tsukuba, Japan](http://www.cipher.risk.tsukuba.ac.jp/)



</div>
