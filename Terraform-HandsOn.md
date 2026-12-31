# Terraform入門編

## 1 概要と目的
Terraformは、Azureなどのクラウド環境を、コードを使って自動構築・管理するためのツール。  
Azureの設計・構築業務をしているなら、Terraformは知っておくと今後のキャリアにも役立つ技術。  
そのため、今回はVSCodeでTerraformのコードを書き、Terraformを使ってAzureに実際のリソースを作成する。

<br>

## 2 ツールの説明
身近な例でいうと、家を建てることに例えると分かりやすい
![alt text](/image/image.png)

<br>

---
> ### Terraformを使った実際の作業の流れ  
**① VSCode**  
Terraformのコード（.tfファイル）を書く

**② Terraform**  
コードを読み込み、構築内容を確認・実行する

**③ Azure**    
VM・VNet・NSGなどが実際に構築される

---

<br>

## 2-1 Terraformについて
Terraformでよく使うコマンドは次の3つです。  
| コマンド | 役割 |  
| ---- | ---- |  
| terraform init | 初期化 |  
| terraform plan | 変更内容の確認 |  
| terraform apply | 実際に構築・変更 |  

特に plan は重要。実行すると、何が作成・変更・削除されるのかを事前に確認できる。

<br>

> ### ※AzureのARMテンプレートとは何が違うのか？
Azureの構築をコードで行う方法はTerraformだけではない。  
| 比較 | Terraform | ARMテンプレート |  
| ---- | ---- | ---- |
| 記述形式 | HCL | JSON |
| 対応クラウド | Azure、AWS、GCPなど | Azure中心 |
| 主な用途 | 複数クラウドの構築管理 | Azure環境の構築管理 |

<br>

AzureのARMテンプレートとTerraformは「同じようにコードでインフラを構築する仕組み」と考えると理解しやすい。

<br>

## 3 ハンズオンの手順
以下のリソースを作成する 
| リソースの種類 | リソース名 | 
| ---- | ---- |
| リソースグループ | RG-Terraform-HandsOn | 
| 仮想ネットワーク | VNet-Terraform（10.0.0.0/16）|  
| サブネット | Subnet-01（10.0.1.0/24） |  

<br>

## STEP 1. Terraformをインストールする
Terraform公式インストールページを開く。  
https://docs.hashicorp.com/terraform/install?utm_source=chatgpt.com  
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

<br>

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


※サブスクリプションを指定する場合以下のコマンドを使用する。
```
az account set --subscription "サブスクリプションID"
```

<br>

## STEP 3. Terraformが使用するサブスクリプションIDを環境変数に設定
```
$env:ARM_SUBSCRIPTION_ID = (az account show --query id -o tsv)
```
これで、TerraformがAzureに接続するための準備完了

<br>

## STEP 4. VSCodeでプロジェクトを作成する
1. ローカルPC内に今回の作業用フォルダを作成
2. VSCodeで、「ファイル」＞「フォルダーを開く」＞作成した作業用フォルダを選択
3. 以下の3つのファイルを作業用フォルダ配下に作成  
   ① main.tf  
   ② variables.tf  
   ③ outputs.tf  

<br>

> ### ファイルの役割

| ファイル | 役割 |
| ---- | ---- |
| main.tf | Azureに作成するリソースを定義 |
| variables.tf | リソース名などの変数を定義 |
| outputs.tf | 構築後に確認したい情報を出力 |

<br>

## STEP 5. Terraformのコードを書く
### ① main.tf
main.tf に以下のコードを貼り付けて、Ctrl＋S
```

terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 5.0"
    }
  }
}

provider "azurerm" {
  features {}
}

# リソースグループ
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}

# 仮想ネットワーク
resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

# サブネット
resource "azurerm_subnet" "subnet" {
  name                 = var.subnet_name
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```


- `resource`：Azureに作成するリソースを定義する  
- `azurerm_resource_group`：Azureのリソースグループを表す種類  
- `rg`：Terraform内部で使う識別名  
- `name`：Azure上で表示されるリソース名  
- `location`：作成するリージョン  
※azurerm_resource_group はリソースの種類、rg はTerraform内で参照するための名前。

<br>

### ② variables.tf
variables.tf に以下のコードを貼り付けて、Ctrl＋S
```

variable "resource_group_name" {
  description = "リソースグループ名"
  type        = string
  default     = "RG-Terraform-HandsOn"
}

variable "location" {
  description = "Azureリージョン"
  type        = string
  default     = "japaneast"
}

variable "vnet_name" {
  description = "仮想ネットワーク名"
  type        = string
  default     = "VNet-Terraform"
}

variable "subnet_name" {
  description = "サブネット名"
  type        = string
  default     = "Subnet-01"
}
```
これは、Terraformで使用する値をまとめて管理するファイル。  
例えば、リソースグループ名を変更したい場合、ここを変更すればOK。  
default は初期値を意味する。

<br>

### ③ outputs.tf
outputs.tf に以下のコードを貼り付けて、Ctrl＋S
```

output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "virtual_network_name" {
  value = azurerm_virtual_network.vnet.name
}

output "subnet_id" {
  value = azurerm_subnet.subnet.id
}
```
これは、Terraformで構築したリソースの情報を表示するためのもの。
例えば、構築後にVNetの名前やSubnetのIDを確認できる。

<br>

## STEP 6. Terraformを実行
実際にAzureに構築していく。  
※VSCodeのターミナルで、現在のフォルダが作業用フォルダになっていることを確認する※

### 事前準備
「・・・」＞ターミナル＞新しいターミナル
![alt text](/image/image4.png)

<br>

### ① terraform init
```
terraform init
```
必要なプロバイダーを準備する。  
TerraformがAzureと連携するためのAzureRMプロバイダーをダウンロードする。  
イメージとしては、TerraformをAzureで使える状態にする準備作業。  

<br>

### ② terraform validate
```
terraform validate
```

コードの書き方や設定に問題がないか確認する。  

成功すると次のように表示される。
```
Success! The configuration is valid.
```

<br>

### ③ terraform plan
```
terraform plan
```

実際にAzureへリソースを作る前に、どんな変更が行われるのかを確認。

今回であれば、  
- リソースグループを作成  
- VNetを作成  
- Subnetを作成  
という内容が表示される。  

最後に、
```
Plan: 3 to add, 0 to change, 0 to destroy.
```

と表示されれば、想定どおり。

<br>

### ④ terraform apply
構築する。
```
terraform apply
```

実行計画が表示されたら、内容を確認。  

問題がなければ、
```
Enter a value:
```

と表示されたところに 
```
yes
```
と入力。　　

これでTerraformがAzureにリソースを作成。

正常に完了すると、以下のような情報が表示される。
```
Apply complete!

Outputs:

resource_group_name = "RG-Terraform-HandsOn"
virtual_network_name = "VNet-Terraform"
subnet_id = "/subscriptions/..."
```

※Subnet IDは実際のサブスクリプションIDやリソースIDに応じて変わります。

<br>

## STEP 7. Azure Portalで構築結果を確認
> ### リソースグループ：RG-Terraform-HandsOn
![alt text](/image/image5.png)

> ### Vnet：VNet-Terraform
![alt text](/image/image6.png)

> ### サブネット：Subnet-01
![alt text](/image/image7.png)

<br>

## STEP 8. Terraformで作成した環境を削除
VSCodeのターミナルで次を実行します。
```
terraform destroy
```

削除対象が表示され、内容を確認して問題がなければ、
```
yes
```
と入力。

これでTerraformが管理しているリソースを削除。 
※NetworkWatcherのリソースは削除されない！ 


>重要： Terraformで作成したリソースをAzure Portalから直接削除すると、Terraformが管理している状態と実際のAzure環境に差が生じることがあります。基本的にはTerraformで作成したものはTerraformで削除するようにする。



