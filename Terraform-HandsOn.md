# Terraform入門編

## 1-1. 概要と目的
Terraformは、Azureなどのクラウド環境を、コードを使って自動構築・管理するためのツール。  
Azureの設計・構築業務をしているなら、Terraformは知っておくと今後のキャリアにも役立つ技術。  
そのため、今回はVSCodeでTerraformのコードを書き、Terraformを使ってAzureに実際のリソースを作成する。

## 1-2. ツールの説明
身近な例でいうと、家を建てることに例えると分かりやすい
![alt text](/image/image.png)

Terraformを使った実際の作業の流れ
① VSCode  
Terraformのコード（.tfファイル）を書く

② Terraform  
コードを読み込み、構築内容を確認・実行する

③ Azure  
VM・VNet・NSGなどが実際に構築される

### 1-2-1 Terraformについて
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