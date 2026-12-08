## 事業に使うOS を　[FreeBSD](https://www.freebsd.org) に統一
* Linux(slackwareその他)のセキュリティと信頼性（特に継続的運用のサポート）が度々失われることがあったため、BSD系への移行を決定。
* NetBSD/OpenBSD なども併用していたが、FreeBSD に決定した理由は以下の通り
1. インストールが容易である
1. セキュリティが担保されている
1. 利用者数が比較的多い

* 最近の動向

- Python のプラットフォームとしては Tier 1 扱いがされていない。
- Linuxプロパーなアプライアンスに bhyve / VirtualBox を利用してアプローチできる(eg: WifiBOX/claude-code) が、ネイティブ FreeBSD でのセキュリティポリシに穴を開ける可能性があるので、注意が必要である。
- 長期的サポートに軸足を置く限りは外れないが、OpenZFS/OpenSSH/OpenSSLなどの 外部プロジェクト・Contrib による地殻変動をどうクリアしていくかの課題がある。
- php2shell/nginx2shell などで 公式 pkg の展開時間は Linux-distroに比べて遅れることがあるが、概ね良好である。
- 2026年の FreeBSD SA の数は100を超えておりQ4からパッチ当て再起動・対応時間の捻出が問題(パッチ配布のタイミングでリスクのHigh/Low混在するためCVSSスコアでのトリアージは機能せず毎回緊急対応となった）

