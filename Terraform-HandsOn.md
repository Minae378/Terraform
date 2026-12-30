# Terraform入門編

## 1 概要と目的
Terraformは、Azureなどのクラウド環境を、コードを使って自動構築・管理するためのツール。  
Azureの設計・構築業務をしているなら、Terraformは知っておくと今後のキャリアにも役立つ技術。  
そのため、今回はVSCodeでTerraformのコードを書き、Terraformを使ってAzureに実際のリソースを作成する。

## 2 ツールの説明
身近な例でいうと、家を建てることに例えると分かりやすい
![alt text](/image/image.png)

Terraformを使った実際の作業の流れ
① VSCode  
Terraformのコード（.tfファイル）を書く

② Terraform  
コードを読み込み、構築内容を確認・実行する

③ Azure  
VM・VNet・NSGなどが実際に構築される

### 2-1 Terraformについて
Terraformでよく使うコマンドは次の3つです。
| コマンド | 役割 |
| terraform init | 初期化 |
| terraform plan | 変更内容の確認 |
| terraform apply | 実際に構築・変更 |
特に plan は重要。実行すると、何が作成・変更・削除されるのかを事前に確認できる。

### ※AzureのARMテンプレートとは何が違うのか？
Azureの構築をコードで行う方法はTerraformだけではない。  
| 比較 | Terraform | ARMテンプレート |
| 記述形式 | HCL | JSON |
| 対応クラウド | Azure、AWS、GCPなど | Azure中心 |
| 主な用途 | 複数クラウドの構築管理 | Azure環境の構築管理 |
AzureのARMテンプレートとTerraformは「同じようにコードでインフラを構築する仕組み」と考えると理解しやすい。

## 3 ハンズオンの手順
以下のリソースを作成する  
| リソースグループ | RG-Terraform-HandsOn |
| 仮想ネットワーク | VNet-Terraform（10.0.0.0/16）|
| サブネット | Subnet-01（10.0.1.0/24） |

## STEP 1. Terraformをインストールする
Terraform公式インストールページ（https://docs.hashicorp.com/terraform/install?utm_source=chatgpt.com）を開く。
1. Windowsを選択＞AMD64版をダウンロード
2. ZIPファイルを展開
3. terraform.exe を任意の場所に配置
4. Windowsの検索欄で「システム環境変数の編集」を開く
5. 「環境変数」を選択
![alt text](/image/image2.png)

6. Path＞編集
![alt text](/image/image3.png)

7. 新規 をクリックし、Terraformを配置した任意の場所のパスを追加

8. PowerShellで次のコマンドを実行。
```
terraform -version
```

以下のようにバージョンが表示されれば成功。
```
Terraform v1.x.x
```

## STEP 2. Azure CLIをインストールする
以下のページを参考にインストールする
https://learn.microsoft.com/ja-jp/cli/azure/install-azure-cli-windows?view=azure-cli-latest&utm_source=chatgpt.com&pivots=winget

1. PowerShellからデバイスコード認証でログインする
```
az login --use-device-code
```

PowerShellに以下のような案内が表示される。
```
To sign in, use a web browser to open
https://microsoft.com/devicelogin

and enter the code XXXXXXXX
```

2. ブラウザで認証するため、シークレットウィンドウ（InPrivate）で表示されたURLを開く。
3. PowerShellに表示されたコードを入力する。
4. Azureに使用しているアカウントでログインする。
5. ログイン状態を確認する
```
az account show
```

正常にログインできていれば、以下のように表示される！

```
{
  "environmentName": "AzureCloud",
  "id": "サブスクリプションID",
  "isDefault": true,
  "name": "サブスクリプション名",
  "state": "Enabled",
  "tenantId": "テナントID"
}
```


