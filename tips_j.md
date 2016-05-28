
![](img/tepla002.png tepla002.png)
  
 -------------------------------
| [Top](Home_j) | [TEPLAについて](about_j) | [ダウンロード](download_j) | [マニュアルなど](documents_j) | [インストール](install_j) |
|:-----------|:-----------|:-----------|:-----------|:-----------|
| [メーリングリスト](mailinglists_j) | [ベンチマーク](benchmark_j) | [License](license_j) | [Tips](tips_j) | [English](Home) |


Tips
====

Mac OS X : El Capitanについて (2015年12月15日)
----------------------------------------------

El
CapitanにアップデートするとTEPLAをインストールできなくなる件について.
/usr/local/にGMPライブラリやOpenSSLをインストールしていると,新しいOSではコンパイルの際includeファイルなど探索しなくなる.

  -----------------------------------------------
  **export C\_INCLUDE\_PATH=/usr/local/include**

  **export LIBRARY\_PATH=/usr/local/lib**
  -----------------------------------------------

上記を.bash\_profileに記述することで利用可能.

