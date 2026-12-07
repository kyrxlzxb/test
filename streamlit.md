# 12/7 部署排障复盘：Streamlit 容器转发异常

## 1. 发生了什么

需要将运行在 Linux 服务器 Docker 容器里的 Streamlit 应用开放给内网的 Windows 同事使用。第一天，通过 AI 在宿主机上写了一个 Python 端口转发脚本，测试运行正常。下班前手动重启了容器里的应用，并让 AI 重新启动转发。第二天，页面开始频繁卡死、操作无响应，浏览器开发者工具显示 WebSocket 连接（`101`）反复断开重连。

我在容器内部排查了好几个小时都没有定位到原因，最后才发现是宿主机上的转发脚本在重启后被 AI 加上了 5 秒超时限制。去掉超时限制后服务恢复正常。随后我多问了一句“这是常规做法吗”，才得知应该直接用 Docker 自带的端口映射功能。目前已经替换掉临时脚本，改用 Docker 原生端口映射稳定运行。

## 2. 为什么会发生

**直接原因**

* **连接被误杀：** 重启转发时，AI 为了防止容器里的应用还没启动好导致转发报错，在脚本里加了 5 秒超时。但 Streamlit 依赖 WebSocket 长连接通信，正常使用时只要超过 5 秒没有数据传输，脚本就会把连接强行关掉，导致页面卡死和反复重连。

* **排查走弯路：** 排查时用的 AI 运行在 DevContainer 容器内部，看不到宿主机上的转发脚本；加上宿主机这边没有记录改动、脚本也没有写日志，导致排查一直在容器和浏览器里打转，浪费了几个小时。

**根本原因**

* **AI 倾向于就地打补丁：** 在没有明确说明“可以重建容器”的情况下，AI 习惯顺着现状，用最快、最省事的方式解决眼前的问题（写一个临时转发脚本、加一个超时保护），而不会主动推荐长期更好维护的标准做法。

* **跨工具协作时缺少全局记录：** 我把同一个系统的部署和排查拆给了两个不同环境里的 AI（宿主机和容器内），自己又对部署不熟、没有记录宿主机上到底改了什么，导致排查时连外面多了一层转发都不知道。

## 3. 以后可以复用的经验

* **先问标准做法，明确告诉 AI 哪些前提可以改**
  遇到不熟悉的领域，不要直接让 AI 基于现状修修补补。可以先问：“如果不考虑保留现在的运行状态，常规的做法是什么？”同时明确告诉它哪些东西可以重来（比如容器可以重建），让它对比临时方案和标准方案的利弊。

* **优先用成熟工具的自带功能，少让 AI 随手写临时脚本**
  端口映射、代理、进程管理这类基础需求，尽量用 Docker、Nginx、systemd 等自带的功能。AI 几秒钟就能写一个几十行的 Python 脚本，但这种非标准脚本往往没有日志、不好维护，出问题时很难查。

* **用多个 AI 协作时，人要管住“改了哪里”**
  不同环境里的 AI 之间没有共享记忆。涉及多层环境（浏览器、宿主机、容器）时，人必须清楚每次改动落在哪一层、怎么启动的、日志在哪里。开始排障前，先确认手头这个 AI 能不能看到最关键的信息。

* **不用看懂每一行代码，但要搞清楚请求的整体路径**
  没必要把 AI 生成的每个参数都问一遍，但至少要理清数据是怎么走的（`浏览器 → 宿主机 → 容器 → 应用`），以及应用的基本特点（比如 Streamlit 用的是长连接）。清楚整体路径，就能快速判断 AI 的改动会不会影响正常使用。

* **跑通之后多问一句，把临时方案换成正式方案**
  这次如果停在“改完 Python 脚本能用了”，系统里就会一直挂着一个不稳定的临时脚本。每次问题解决后，最好多问一句“这是常规做法吗”，确认是临时办法还是长期方案，及时把临时方案换掉。

---

# 12/7 Post-Mortem: Streamlit Container Port Forwarding Issue

## 1. What Happened

We needed to expose a Streamlit app running inside a Docker container on a Linux server so colleagues on Windows could access it over the internal network. On day one, an AI wrote a Python port-forwarding script on the host machine, and everything worked fine. Before leaving work, I restarted the app inside the container and asked the AI to restart the forwarding. The next day, the page kept freezing and dropping actions, with browser DevTools showing WebSocket connections (`101`) repeatedly disconnecting and reconnecting.

I spent hours debugging inside the container with no luck. Eventually, we traced the issue to a 5-second timeout that the AI had added to the host's forwarding script during the restart. Removing the timeout fixed the issue. Afterward, I asked the AI if this was the standard approach and learned we should just use Docker's built-in port mapping. We have since replaced the temporary script with native Docker port mapping.

## 2. Why It Happened

**Direct Causes**

* **Idle connections were dropped:** When restarting the forwarding, the AI added a 5-second timeout to prevent the script from crashing if the app wasn't ready yet. However, Streamlit relies on long-lived WebSocket connections. During normal use, any 5-second pause in data transfer caused the script to kill the connection, leading to freezes and constant reconnects.

* **Debugging in the wrong place:** The AI used for debugging ran inside a DevContainer and could not see the custom script on the host. With no record of host-side changes and no logs from the forwarding script, debugging stayed stuck at the container and browser layers for hours.

**Root Causes**

* **AI defaults to quick patches:** Without being told the container could be recreated, the AI took the fastest path to satisfy the immediate request (writing a custom relay script and adding a timeout patch) instead of recommending a standard, maintainable setup.

* **Missing context across multiple AI tools:** Deployment and debugging were split between two separate AI tools (one on the host, one inside the container). Because I was unfamiliar with deployment and didn't track what was changed on the host, I didn't even realize there was an extra forwarding layer to check.

## 3. Takeaways for AI-Assisted Development

* **Ask for the standard approach first, and state what can be changed**
  In unfamiliar areas, don't ask the AI to patch things based on the current state. Ask: *"If we don't need to keep the current running state, what is the standard way to do this?"* Make it clear what can be reset (e.g., the container can be rebuilt) so the AI compares temporary workarounds against standard solutions.

* **Use built-in infrastructure features instead of quick AI scripts**
  For basics like port mapping, proxying, or process management, stick to standard tools like Docker, Nginx, or systemd. An AI can write a 50-line Python script in seconds, but custom glue code usually lacks logging and becomes hard to debug or hand over.

* **Keep track of changes when using multiple AI tools**
  AI tools in different environments don't share memory. When working across layers (browser, host, container), you need to track where each change lives, how it runs, and where its logs are. Before debugging, check whether the AI you're asking can actually see the relevant layer.

* **Understand the request path, not just individual parameters**
  You don't need to review every line of AI-generated code, but you should know the basic request flow (`Browser -> Host -> Container -> App`) and key app behaviors (such as long-lived WebSocket connections). Knowing the layers makes it much easier to spot risky changes.

* **Don't stop when it works—check if it's a temporary workaround**
  If we had stopped once the modified Python script worked, we would have left a fragile setup in place. After fixing an issue, always ask if the current setup is standard practice, and replace temporary workarounds with a proper solution as soon as possible.

---

# 12/7 障害振り返り：Streamlit コンテナのポート転送トラブル

## 1. 発生した事象

Linux サーバー上の Docker コンテナ内で稼働している Streamlit アプリを、社内ネットワークの Windows 端末から利用できるようにする必要がありました。初日は AI にホスト側で Python のポート転送スクリプトを書いてもらい、問題なく動作していました。退社前にコンテナ内のアプリを手動で再起動し、AI に転送の再開を依頼したところ、翌日から画面が頻繁にフリーズして操作を受け付けなくなりました。ブラウザの開発者ツールを確認すると、WebSocket 接続（`101`）が切断と再接続を繰り返している状態でした。

コンテナ内部で数時間かけて調査しましたが原因を特定できず、最終的にホスト側の転送スクリプトに、再起動時の対応として AI が「5 秒タイムアウト」を追加していたことが判明しました。タイムアウトを削除するとサービスは復旧しました。その後、「これは一般的なやり方か」と確認して初めて、Docker 標準のポートマッピングを使うべきだと分かりました。現在は一時的なスクリプトを廃止し、Docker 標準のポートマッピングに切り替えて安定稼働しています。

## 2. 原因

**直接原因**

* **正常な接続が強制切断された：** 転送の再開時、AI はコンテナ内のアプリが起動し切る前にエラーが出るのを防ぐため、スクリプトに 5 秒のタイムアウトを入れました。しかし、Streamlit は WebSocket の常時接続で通信するため、通常利用時に 5 秒以上データのやり取りがないだけで接続が強制切断され、画面のフリーズや再接続が頻発しました。

* **調査の対象範囲がずれていた：** 調査に使った AI は DevContainer 内で動いていたため、ホスト側にある転送スクリプトが見えていませんでした。さらにホスト側の変更履歴もスクリプトのログも残っていなかったため、コンテナ内とブラウザ側の調査に何時間も費やしてしまいました。

**根本原因**

* **AI が現状のまま応急処置をしがち：** 「コンテナを作り直してもよい」と明示していなかったため、AI は現状を保ったまま一番手っ取り早く動く方法（独自の転送スクリプト作成やタイムアウト追加）を選び、長期的に保守しやすい標準的な構成を自分からは提案しませんでした。

* **複数の AI を使う際の全体把握が抜けていた：** デプロイと調査を別々の環境にいる AI（ホスト側とコンテナ内）に分けて任せていました。自分自身もデプロイ周りに不慣れで、ホスト側に何を変更したかを記録していなかったため、外側に転送スクリプトが挟まっていることにすら気づけませんでした。

## 3. 今後の AI 開発に活かせる教訓

* **まず標準的なやり方を聞き、変えてよい前提を明確に伝える**
  不慣れな分野では、現状のまま直してもらうのではなく、最初に「今の稼働状態を維持しなくてよい場合、一般的なやり方は何か」と確認します。コンテナの再作成など、やり直してよい前提を伝えたうえで、一時的な対処と標準的な構成のメリット・デメリットを比較させます。

* **一時的なスクリプトを書かせるより、既存ツールの標準機能を使う**
  ポートマッピング、プロキシ、プロセス管理といった基本的な仕組みは、Docker や Nginx、systemd などの標準機能を優先して使います。AI は数十行の Python スクリプトを数秒で書けますが、独自のつなぎコードはログが不足しやすく、障害時の調査や引き継ぎが難しくなります。

* **複数の AI を使うときは、人間側が「どこを変えたか」を管理する**
  異なる環境で動く AI 同士は記憶を共有しません。ブラウザ・ホスト・コンテナのように層をまたぐ作業では、「どの層に何を変更したか」「どう起動しているか」「ログはどこにあるか」を人間が把握しておく必要があります。調査を始める前にも、その AI が必要な情報を見られる環境にいるかを確認します。

* **コードの細部より、リクエストの全体経路を把握する**
  AI が生成したパラメータをすべて追うのは現実的ではありませんが、通信の全体経路（`ブラウザ → ホスト → コンテナ → アプリ`）とアプリの基本特性（Streamlit が常時接続を使うことなど）は押さえておく必要があります。全体像が分かっていれば、変更が通常利用に影響するかどうかを判断しやすくなります。

* **動いた時点で終わりにせず、正式な構成に置き換える**
  今回、Python スクリプトを修正して復旧した時点で止めていたら、不安定な仕組みがそのまま残っていました。問題が解決したあとは「これは一般的なやり方か」と一歩踏み込んで確認し、一時的な対処であれば早めに標準的な構成へ切り替えることが大切です。