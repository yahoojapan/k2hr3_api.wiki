# K2HR3 REST API [![To English](../wiki/images/jp.png)](Home)

**K2HR3 REST API**は、データーサーバー（[K2HDKC](https://github.com/yahoojapan/k2hdkc)）に存在するロール（ROLE）、ポリシー/ルール（POLICY）、リソース（RESOURCE）、サービス（SERVICE）などのデータを操作するためのREST APIを提供します。  
このAPIサーバーを通して、[K2HR3 Webアプリケーション](https://k2hr3.antpick.ax/usage_appja.html)/Webサーバーとデーターサーバー（[K2HDKC](https://github.com/yahoojapan/k2hdkc)）が通信を行います。  
また、ユーザ（USER）やロール（ROLE）に登録されているホスト（HOST）が、このAPIサーバーのREST APIを直接呼出し、リソース（RESOURCE）などのデータを読み出し、書き込みを行います。  

_REST APIおよびAPIサーバーは、Server Side JavaScriptであり、[Node.js](https://nodejs.org/)を使って動作します。_  

APIサーバーおよび**K2HR3 REST API**については、[K2HR3 REST API](https://k2hr3.antpick.ax/apija.html)を参照してください。  

# AntPickaxについて
**K2HR3** は、Yahoo! JAPANがオープンソースとして公開する **AntPickax** プロダクトのひとつです。  
**AntPickax** については、[こちら](https://antpick.ax/indexja.html)を参照してください。
