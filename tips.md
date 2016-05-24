<div id="wide1">

<div id="header">

![](img/tepla002.png)
 

  ------------------------------ --------------------------------------- -------------------------------- ----------------------------------
  [Top](index.html)              [TEPLAについて](about.html)             [ダウンロード](download.html)    [マニュアルなど](documents.html)
  [インストール](install.html)   [メーリングリスト](mailinglists.html)   [ベンチマーク](benchmark.html)   [License](license.html)
  [Tips](tips.html)                                                                                       [English](index_e.html)
  ------------------------------ --------------------------------------- -------------------------------- ----------------------------------

</div>

<div id="wide2">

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
<div id="footer">

[Laboratory of Cryptography and Information Security, University of
Tsukuba, Japan](http://www.cipher.risk.tsukuba.ac.jp/)

</div>

</div>

</div>
