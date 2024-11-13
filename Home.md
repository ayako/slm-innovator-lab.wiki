Welcome to the slm-innovator-lab wiki!

# 本日の会議リンク
リンク
Microsoft Teams [Need help?](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Faka.ms%2FJoinTeamsMeeting%3Fomkt%3Den-US&data=05%7C02%7Cdaka%40microsoft.com%7Cbd28408b68354a7d781e08dcffbd3212%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638666435276094077%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=nU1sGR1aqh7PdQtCdi3t%2FxQNrixbYJV4KQ%2Fejxl9bDA%3D&reserved=0)
[Join the meeting now](https://nam06.safelinks.protection.outlook.com/ap/t-59584e83/?url=https%3A%2F%2Fteams.microsoft.com%2Fl%2Fmeetup-join%2F19%253ameeting_NjYzOTM4NmUtMDcxNS00YTQ4LWJlNzQtMmQxNTJhZTgzNmMx%2540thread.v2%2F0%3Fcontext%3D%257b%2522Tid%2522%253a%252272f988bf-86f1-41af-91ab-2d7cd011db47%2522%252c%2522Oid%2522%253a%2522977411a3-a8e0-4c3c-8082-45d04a738356%2522%257d&data=05%7C02%7Cdaka%40microsoft.com%7Cbd28408b68354a7d781e08dcffbd3212%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638666435276104335%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=UMTVbWTbFPX1x8UfAQCtn2O5jb81TlxewGqOQCLUoD8%3D&reserved=0)
Meeting ID: 262 873 679 93
Passcode: 4dd5E5

# 本日の資料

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


# Microsoft Learn

## Azure AI Studio

- [Azure AI Studio でモデルを微調整する](https://learn.microsoft.com/ja-jp/azure/ai-studio/concepts/fine-tuning-overview)

- [Training: 微調整された言語モデルを Azure AI Studio 内のコパイロットと統合する](https://learn.microsoft.com/ja-jp/training/modules/finetune-model-copilot-ai-studio/)

## Azure Machine Learning

- [Training: Azure Machine Learning の基盤モデルを微調整する](https://learn.microsoft.com/ja-jp/training/modules/finetune-foundation-model-with-azure-machine-learning/)
- [Training: 大規模言語モデル (LLM) アプリを開発するためのプロンプト フローの概要](https://learn.microsoft.com/ja-jp/training/modules/get-started-prompt-flow/)


##
[AI learning hub](https://learn.microsoft.com/en-us/ai/?tabs=business-technical-leader)