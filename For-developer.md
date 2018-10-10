# Git branching model
+ master  
プロダクトとしてリリースするためのブランチ．  
タグ付け．  
オートデプロイ．

+ develop  
開発ブランチ．  
リリース準備ができたらmasterへマージ．

+ feature  
機能追加ブランチ． 
developから分岐しdevelopにマージ．

# Issue
+ 設計はIssueを立て，レビュー後に実装

# 
VideoSocialBookmarkFrontendをSubmodule