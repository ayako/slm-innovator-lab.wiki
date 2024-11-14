Welcome to the slm-innovator-lab wiki!

# Fine Tuning 解説

[SLM_Innov_lab_SLM & Fine-Tuning_jp.pdf](https://github.com/ayako/slm-innovator-lab/blob/main/SLM_Innov_lab_SLM%20%26%20Fine-Tuning_jp.pdf)

# Troubleshooting

## 2.1: Fine-tune したモデルがダウンロードできない

Azure ML Studio で利用しているユーザーに Azure Storage の以下のアクセス権を直接追加してください。
- "Storage Blob Data Contributor (ストレージ BLOB データ共同作成者)"
- "Storage File Data Privileged Contributor"

## 3: Fine-tune したモデルの代わりに Azure でホストされているモデルを利用したい

Azure ML Studio > (Workspace を選択) > エンドポイント を開き、**サーバレスエンドポイント** タブを開きます。

**＋作成** から Phi3.5-mini-instruct などを選択して作成します。

Azure ML Studio > (Workspace を選択) > 接続 を開き、カスタムキーを作成、エンドポイントおよびキーを登録します。

詳しい手順は [lab3.2.1_promptflow_en.md](https://github.com/ayako/slm-innovator-lab/blob/main/3_llmops-aistudio/3_2_prototyping/lab3.2.1_promptflow_en.md) 2️⃣ をご覧ください。

# Clean-up

不要な課金を避けるため、以下をご確認いただき、必要に応じて削除をお願いいたします。

- Azure ML Studio から 
  - コンピューティングインスタンス(Standard_DS11_v2) の停止: デフォルトではアイドル状態1時間ののち自動停止となっていますが、設定を変更した場合などご注意ください
  - コンピューティングクラスター(Standard_NC24ads_A100_v4): エラーを起こしてノードが停止されないケースがあるので、処理中(稼働中)のノードが残っていないか確認 
  - エンドポイントで Serving しているコンピューティングインスタンス(Standard_NC6v3)の停止、削除

- Azure Portal から
(Optional)今回作成した Resource Group ごとリソースを削除いただいても構いません。

# Microsoft Learn

## Azure AI Studio

- [Azure AI Studio でモデルを微調整する](https://learn.microsoft.com/ja-jp/azure/ai-studio/concepts/fine-tuning-overview)

- [Training: 微調整された言語モデルを Azure AI Studio 内のコパイロットと統合する](https://learn.microsoft.com/ja-jp/training/modules/finetune-model-copilot-ai-studio/)

## Azure Machine Learning

- [Training: Azure Machine Learning の基盤モデルを微調整する](https://learn.microsoft.com/ja-jp/training/modules/finetune-foundation-model-with-azure-machine-learning/)
- [Training: 大規模言語モデル (LLM) アプリを開発するためのプロンプト フローの概要](https://learn.microsoft.com/ja-jp/training/modules/get-started-prompt-flow/)


##
[AI learning hub](https://learn.microsoft.com/en-us/ai/?tabs=business-technical-leader)