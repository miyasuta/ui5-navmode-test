## 検証結果: `sap-ushell-navmode` による explace 起動の設定

### 目的

SAP Fiori アプリを SAP Work Zone のタイルから開く際、`manifest.json` の `crossNavigation` に `sap-ushell-navmode` パラメータを設定することで、アプリを別タブ（explace）で開かせることができるかを検証した。

参考SAP Note: [3490558 - Navigation from Fiori Overview Page not work with explace mode](https://me.sap.com/notes/0003490558)

### 検証した設定

`webapp/manifest.json` の `sap.app.crossNavigation.inbounds` に以下を追加した。

```json
"signature": {
  "parameters": {
    "sap-ushell-navmode": {
      "defaultValue": {
        "value": "explace",
        "format": "plain"
      }
    }
  },
  "additionalParameters": "allowed"
}
```

### 結果

**この設定は有効である。**

アプリを SAP BTP の Work Zone にデプロイし、Site Manager の Content Manager で確認したところ、以下の状態が確認できた。

**Configuration タブ** の "Open App" は **"In place"** と表示される。

![Configuration - Open App: In place](docs/screenshots/configuration-inplace.png)

**Navigation タブ** の Parameters には `sap-ushell-navmode = explace` がデフォルト値として登録されている。

![Navigation - Parameters: sap-ushell-navmode = explace](docs/screenshots/navigation-parameters.png)

この状態で Launchpad のタイルをクリックしたところ、アプリは**別タブ（explace）で起動した**。

"Open App: In place" の表示はアプリ固有の上書き設定がない場合のデフォルト表示であり、`sap-ushell-navmode` パラメータがそれを上書きしている。

### 結論

`manifest.json` の `crossNavigation.inbounds.signature.parameters` に `sap-ushell-navmode` のデフォルト値として `explace` を設定することで、Work Zone のタイルからアプリを別タブで起動させることができる。

> **注意:** Site Manager の Configuration タブに "Open App: In place" と表示されていても、Navigation タブのパラメータ設定が優先されるため、表示だけで判断しないよう注意が必要。


