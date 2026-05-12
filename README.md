# Cosmica

<p align="center">
  <img src="assets/preview.png" alt="Cosmica — A Markdown Note for AI Native" width="100%" />
</p>

<p align="center">
  <b>AI NATIVE · MARKDOWN · LOCAL-FIRST</b><br/>
  <i>AI Native Notepad. Scattered thoughts become stars.</i>
</p>

<p align="center">
  <a href="https://www.cosmica.ink/">Website</a> ·
  <a href="https://github.com/empty-user77/cosmica-releases/releases">Download</a> ·
  <a href="#english">English</a> ·
  <a href="#한국어">한국어</a> ·
  <a href="#中文-简体">中文</a>
</p>

---

## English

### A Markdown Note for AI Native

The format AI reads best and understands best — **plain Markdown**. Voice memos, messenger pings, meeting notes, stray ideas — all pile into one file tree and become your personal knowledge base.

Cosmica is an AI-native notepad designed for the era of large language models. Claude, GPT, Gemini — every modern LLM was trained on more Markdown than any other structured format. Headings, lists, code blocks, links all carry meaning natively. Cosmica leaves every input as a plain `.md` file, so your thinking accumulates in a format that models read directly.

> Obsidian's data sovereignty, Notion's smooth editor, Claude's reasoning — all of it, none of it forced.

### One Format, Many Sources

Voice, messenger, meetings, manual — however a thought enters, it lands in the same tree and the same tag graph.

- **Files are the source.** Markdown files are the source of truth; the DB is only a cache. Storing everything in an AI-readable format is the core principle.
- **Files are the data.** Delete the app — your `.md` notes stay. Every note is a plain text file that opens identically in Obsidian, VS Code, or any tool you prefer.
- **Read natively by Claude.** Instead of HTML or proprietary blobs, Markdown is what LLMs parse cleanest token-for-token. Zero noise when injected as prompt context.
- **Reusable as prompt context.** Inject any file straight into the Claude CLI with a single command — no conversion, no scrubbing.

### Notes and AI, fused from day one

On launch, Cosmica auto-detects your installed **Claude Code CLI** and **Codex CLI**. No extra API keys, no extra subscription — keep the AI setup you already use. Output streams in over SSE and lands straight into the note.

- **CLI auto-detection + priority** — Claude → Codex → API fallback. Reorder in settings.
- **Local AI on your machine** — Cosmica uses the local Claude CLI as its backend to deliver an AI notes environment without cloud dependencies.
- **Built-in AI actions** — Summarize · suggest tags · find related notes · expand ideas · generate Q&A.
- **Customizable summary prompts** — Edit the template to match your project, team, or personal voice.

### Voice memos — captured as you speak

Record → STT → AI summary → tag extraction → Markdown save. The whole pipeline runs from a single click. The transcript is always preserved; extracted tags can be edited anytime.

- **Whisper.cpp · Web Speech API** — Defaults to the Web Speech API; switch to local Whisper when you need offline and higher accuracy.
- **Auto-summarize on receive** — Trigger AI summary + tag extraction on ingestion so notes arrive already tidy.
- **Offline-capable** — Whisper + local Claude CLI keep the core features working without internet.

### Inbox · Bot Collector — messages sent on the go

Send via Slack, Telegram, or Discord and Cosmica receives and records it as a note. Attachments and images are organized under `~/CosmicaNotes/Attachments` by date. Notes can be sent back to channels, too.

- **Incoming from Telegram · Slack · Discord** — one bridge, three channels.
- **Per-message or daily digest** — one file per message or one rolling file per day, your choice.
- **Auto-bootstrap GitHub repos** — browse and pick from your `gh`-authorised repos. Empty repos get a README and a sync marker committed automatically; non-Cosmica repos are safely refused.

### Editor — Milkdown WYSIWYG + Markdown compatible

A WYSIWYG experience powered by Milkdown, but what gets saved is plain Markdown. Open the same file in VS Code, Obsidian, or anywhere else — it just works.

- **Milkdown WYSIWYG + CodeMirror source mode** — toggle freely; files are the source of truth.
- **`#tag` recognition propagates to the graph view** — inline tags are extracted automatically; sidebar, graph, and export stay in sync.
- **`[[wiki-link]]` auto-complete** — type double brackets to link notes. Indexes refresh on save and propagate to the graph.

### Search — Full-text + AI semantic

A MiniSearch-powered index targets sub-100ms responses on 10,000 notes. When keywords fall short, AI semantic search understands the intent and finds related notes.

- **Full-text search (⌘K)** — SQLite FTS5 with tag · folder · source filters and a `⇧⌘K` command palette.
- **Compound queries** — `#AI folder:dev source:voice` are first-class.
- **Token-thrifty indexing** — tag and backlink indexes refresh incrementally on save, so it stays fast at any scale.
- **n-gram Korean tokenizer** — partial matches on Korean text work naturally without a morphological analyzer.
- **AI semantic search** — when hits are thin, Cosmica offers Claude-powered semantic search automatically.

### Graph View — your own constellation

A D3 force-directed graph surfaces the relationships across your notes at a glance. Node size scales with connections; colors group by tag.

- **Backlink and tag graphs in one view** — D3 force-directed, up to 500 nodes.
- **Tag · folder · source filters** — narrow the view to a subset of tags to zoom into a topic.
- **Click-to-navigate** — click a node to jump straight into that note.

### Export to NotebookLM — bundle by tag, split at 200,000 chars

Merge a tag's notes into a single Markdown, and auto-split into 200,000-character chunks. Cuts happen only at note boundaries so context never breaks.

- **Pick `#AI`, `#architecture`, or any combination** to build the bundle.
- **Note-boundary splitting** — files split only at natural boundaries so no note is cut mid-sentence.
- **Markdown / PDF export** — the same pipeline handles sharing and backup.

### Sync — through your cloud, no relay

Cosmica has no account and no middleman. Sync happens only through **your** Google Drive or **your** GitHub repo. Desk and laptop, studio and home — the same Markdown tree flows only inside the cloud you control.

- **Google Drive · GitHub Repo · no relay** — pick the Google Drive API (OAuth) or any GitHub repo authenticated through the `gh` CLI. Multi-device sync follows the same rules either way.
- **MD5 incremental + conflict keep-both** — only changed bytes leave the machine. When both sides changed, Cosmica keeps both copies so you merge deliberately.
- **Granular toggles** — flip Markdown, attachments, and audio independently. Keep raw audio local, sync only the notes — up to you.

### Desktop ↔ Mobile (Coming Soon) — scan the QR, talk straight to desktop

Cosmica is built as a **multi-device knowledge system**. The desktop app ships today on macOS; the mobile companion app is on the way.

- **Desktop app (macOS — available now)** — the main workspace for writing, organizing, and connecting your notes.
- **Mobile app (iOS / Android — coming soon)** — capture thoughts on the go, review your knowledge base anywhere, and pick up exactly where you left off on desktop.
- **One QR, direct pairing** — scan one QR and your phone is wired directly to the desktop over the same Wi-Fi or Tailscale. No new subscription, no cloud relay.
- **Desktop AI from mobile** — run summarize, suggest tags, related notes from your phone; the desktop Claude CLI answers and streams the tokens back via SSE.
- **Tailscale · LAN auto-detection** — CGNAT (`100.64/10`), RFC1918, and link-local are all detected so the phone connects over whichever path is available. No external servers.
- **Polling by default** — works on laptops without public IPs out of the box.
- **Security-first pairing** — the QR only ever mints a 256-bit bearer token once and is burned on first use. A photo of it cannot be replayed.
- **Token-thrifty bridge** — sends title + tags + first 200 chars over the wire, not the full body — cheap, fast, and private.

### Your data, your files

No signup, no Cosmica account. The source is always a Markdown file in your home directory. Sync is opt-in, and when you turn it on, your data only moves through your own Google Drive or a GitHub repo you own.

- **We do not collect any of the following:** the contents of your notes, voice memos, or any other user-generated content; names, email addresses, phone numbers, or other contact information; IP addresses, device identifiers, or location data tied to identity; account credentials (we do not have accounts or sign-in); behavioral analytics or usage tracking.

### Getting Started

- **Download** — Grab the latest `.dmg` from [Releases](https://github.com/empty-user77/cosmica-releases/releases), drag `Cosmica.app` into `/Applications`, and you're done. Apple Silicon builds for macOS — install, launch, done.
- **Auto-update** — Once installed, Cosmica checks for new versions in the background every few hours. When a new build is ready, a banner appears in the top-right corner; one click and the app restarts on the new version.
- **Requirements** — macOS 11 Big Sur or later, Apple Silicon (M1/M2/M3/M4).
- **Support** — Send feedback to `yongyongdev@gmail.com`.

---

## 한국어

### AI 네이티브를 위한 마크다운 노트

AI가 가장 잘 읽고 가장 잘 이해하는 형식 — **순수 마크다운**. 음성 메모, 메신저 알림, 회의록, 스쳐 가는 아이디어까지 — 모든 단편이 하나의 파일 트리에 쌓여 당신만의 개인 지식 기반이 됩니다.

Cosmica는 거대 언어 모델 시대를 위해 설계된 AI 네이티브 노트패드입니다. Claude, GPT, Gemini — 모든 최신 LLM이 학습 단계에서 가장 많이 본 구조화 포맷은 마크다운입니다. 제목·목록·코드블록·링크가 그대로 의미로 전달됩니다. Cosmica는 어떤 입력이든 결국 `.md` 파일로 남겨, 당신의 생각이 모델에게 바로 읽히는 포맷으로 축적되게 합니다.

> Obsidian의 파일 주권, Notion의 매끈한 에디터, Claude의 추론 — 필요한 건 모두, 강요는 없이.

### 하나의 포맷, 여러 입력

음성·메신저·회의·수동 작성 — 입력 경로가 달라도 같은 파일 트리, 같은 태그 그래프에 쌓입니다.

- **파일이 원본입니다.** 마크다운 파일이 source of truth이고 DB는 캐시일 뿐입니다. AI가 바로 읽는 포맷으로 쌓는 것이 핵심 원칙입니다.
- **파일이 곧 데이터입니다.** 앱을 지워도 `.md` 노트는 그대로 남습니다. 모든 노트는 운영체제의 평범한 텍스트 파일이라, Obsidian·VS Code·다른 어떤 도구로도 그대로 열립니다.
- **Claude가 그대로 읽습니다.** HTML·독점 포맷 대신 LLM이 토큰 단위로 가장 깔끔하게 파싱하는 마크다운만 씁니다. 프롬프트 컨텍스트 주입 시 잡음이 없습니다.
- **Claude CLI에 바로 컨텍스트로 주입.** 변환·전처리 없이 명령어 한 줄로 파일을 컨텍스트로 넘깁니다.

### 노트와 AI, 처음부터 하나로

앱을 실행하면 시스템에서 **Claude Code CLI**, **Codex CLI**를 자동 감지합니다. 새 API 키도, 별도 구독도 필요 없습니다. 출력은 SSE로 실시간 스트리밍되어 노트에 바로 쌓입니다.

- **CLI 자동 감지 + 우선순위** — Claude → Codex → API 순으로 폴백. 설정에서 변경 가능.
- **로컬 AI 환경** — Cosmica는 로컬 Claude CLI를 백엔드로 삼아 클라우드 의존 없는 AI 노트 환경을 제공합니다.
- **내장 AI 액션** — 요약 · 태그 추천 · 관련 노트 · 아이디어 확장 · Q&A 생성.
- **요약 프롬프트 커스터마이즈** — 템플릿을 프로젝트 맥락에 맞게 수정해 팀/개인 스타일을 반영합니다.

### 음성 메모 — 말하는 그대로 잡힙니다

녹음 → STT → AI 요약 → 태그 추출 → 마크다운 저장. 한 번의 클릭으로 전체 파이프라인이 흐릅니다. 원문 텍스트는 항상 보존되고, 추출된 태그는 언제든 수정할 수 있습니다.

- **Whisper.cpp · Web Speech API** — 기본은 Web Speech API, 오프라인과 정확도가 필요하면 로컬 Whisper로 전환.
- **수신 즉시 요약** — 수신 즉시 AI 요약 + 태그 추출까지 실행해 정리된 상태로 저장.
- **오프라인 동작** — Whisper + 로컬 Claude CLI로 인터넷 없이도 핵심 기능이 동작합니다.

### Inbox · Bot Collector — 이동 중 보낸 메시지가 노트로

Slack, Telegram, Discord 봇으로 보낸 메시지를 Cosmica가 자동 수신해 노트로 기록합니다. 첨부 파일과 이미지는 `~/CosmicaNotes/Attachments`에 날짜별로 정리됩니다. 노트를 채널로 보낼 수도 있습니다.

- **Telegram · Slack · Discord에서 수신** — 하나의 브릿지, 세 개 채널.
- **메시지당 파일 또는 일자별 누적** — 설정에서 선택.
- **GitHub 저장소 자동 초기화** — `gh` CLI로 본인 저장소 목록을 드롭다운에서 골라 연결. 비어있으면 README와 동기화 마커를 자동 커밋해 초기화하고, 다른 프로젝트 저장소는 안전하게 거절합니다.

### 에디터 — Milkdown WYSIWYG + 마크다운 호환

Milkdown 기반 WYSIWYG 에디터지만, 저장되는 건 평범한 마크다운 파일입니다. VS Code, Obsidian, 다른 어떤 편집기에서 열어도 동일하게 동작합니다.

- **Milkdown WYSIWYG + CodeMirror 소스 모드** — 자유롭게 전환. 파일이 원본이라 외부 에디터와 충돌이 없습니다.
- **`#태그` 자동 인식 → 그래프 뷰로 전파** — 본문 안의 태그를 자동 추출하고, 사이드바·그래프·내보내기가 즉시 동기화됩니다.
- **`[[위키 링크]]` 자동 완성** — 대괄호 두 번이면 노트 링크가 열립니다. 저장 시 인덱스가 갱신돼 그래프에 반영됩니다.

### 검색 — 전문 검색 + AI 시맨틱

MiniSearch 기반 전문 검색 엔진으로 10,000개 노트에서도 100ms 이내 응답을 목표로 합니다. 키워드로 부족하면 AI 시맨틱 검색이 맥락을 이해해 관련 노트를 찾아줍니다.

- **전문 검색 (⌘K)** — SQLite FTS5 기반. 태그·폴더·소스 필터와 커맨드 팔레트(`⇧⌘K`)까지.
- **복합 쿼리** — `#AI folder:dev source:voice` 같은 조합 쿼리를 1급 시민으로 지원.
- **토큰 절약형 인덱싱** — 태그·백링크 인덱스는 저장 시에만 증분 갱신되어 규모에 관계없이 빠릅니다.
- **n-gram 한글 토크나이저** — 형태소 분석 없이도 한글 부분 일치가 자연스럽게 동작합니다.
- **AI 시맨틱 검색** — 결과가 부족하면 Claude CLI로 의미 기반 검색을 자동 제안.

### 그래프 뷰 — 당신만의 별자리

D3 force-directed 그래프로 노트 간 관계를 한눈에 봅니다. 노드 크기는 연결 수에 비례하고, 태그별로 색상이 묶입니다.

- **백링크 · 태그 그래프 두 뷰** — D3 force-directed로 500 노드까지 탐색합니다.
- **태그 · 폴더 · 소스 필터** — 특정 태그만 남겨 탐색 범위를 좁힙니다.
- **클릭 한 번으로 이동** — 노드를 클릭하면 해당 노트로 즉시 이동합니다.

### NotebookLM 내보내기 — 태그별 묶음, 200,000자 분할

특정 태그로 묶인 노트들을 하나의 마크다운으로 병합하고, NotebookLM 제한에 맞춰 200,000자 단위로 자동 분할합니다. 노트 경계에서만 잘려 맥락이 깨지지 않습니다.

- **태그 조합 선택** — `#AI`, `#architecture` 등 원하는 조합으로 묶음 구성.
- **노트 경계 분할** — 노트 중간에서 잘리지 않도록 자연 경계에서만 파일을 나눕니다.
- **마크다운 / PDF 내보내기** — 공유·백업 용도로도 동일한 내보내기 파이프라인을 재사용.

### 동기화 — 당신의 클라우드를 통해, 중계 서버 없음

Cosmica에는 계정도, 중계 서버도 없습니다. 동기화는 **당신의** Google Drive 또는 **당신의** GitHub 저장소를 통해서만 일어납니다. 데스크탑과 노트북, 작업실과 집 — 같은 마크다운 트리가 당신이 직접 통제하는 클라우드 안에서만 흐릅니다.

- **Google Drive · GitHub Repo · 중계 서버 없음** — Google OAuth 기반 Drive API, 또는 `gh` CLI로 인증된 GitHub 저장소 중 편한 쪽을 고릅니다. 같은 규칙으로 다중 기기 동기화가 동작합니다.
- **MD5 증분 + 충돌 시 양쪽 보존** — 변경분만 전송하고, 양쪽이 동시에 바뀌었으면 양쪽 사본을 남겨 수동으로 병합할 수 있게 합니다.
- **세부 토글** — 마크다운·첨부·오디오를 각각 ON/OFF. 음성 원본은 로컬에만 두고 메타만 동기화도 가능합니다.

### 데스크탑 ↔ 모바일 (커밍순) — QR 한 번이면 데스크탑에 직결

Cosmica는 **멀티 디바이스 지식 시스템**으로 설계되었습니다. 데스크탑 앱은 macOS에서 이미 사용 가능하며, 모바일 컴패니언 앱이 곧 출시됩니다.

- **데스크탑 앱 (macOS — 사용 가능)** — 노트를 작성하고, 정리하고, 연결하는 메인 워크스페이스.
- **모바일 앱 (iOS / Android — 커밍순)** — 이동 중에도 생각을 즉시 캡처하고, 어디서든 지식 기반을 열람하며, 데스크탑에서 멈춘 지점에서 그대로 이어가세요.
- **QR 한 번으로 직결** — QR 한 번이면 같은 Wi-Fi나 Tailscale 안에서 폰이 데스크탑에 직결됩니다. 새 구독도, 클라우드 중계도 없습니다.
- **모바일에서 데스크탑 AI 호출** — 폰에서 요약·태그·관련 노트 액션을 실행하면 데스크탑의 Claude Code가 받아서 처리하고 SSE로 스트리밍합니다.
- **Tailscale · LAN 자동 감지** — CGNAT(`100.64/10`)·RFC1918·link-local을 모두 감지해 가능한 경로로 붙습니다. 외부 서버를 거치지 않습니다.
- **기본은 폴링** — 공용 IP 없는 노트북에서도 바로 동작합니다.
- **보안 우선 페어링** — QR은 256비트 bearer 토큰을 발급받는 용도로만 한 번 쓰이고 즉시 폐기됩니다. 스샷 찍혀도 재사용 불가.
- **토큰 절약형 브릿지** — 전체 본문이 아닌 제목 + 태그 + 첫 200자만 전달해 비용·지연·노출을 최소화합니다.

### 당신의 데이터, 당신의 파일

가입도, Cosmica 계정도 없습니다. 원본은 언제나 당신의 홈 디렉터리 안 마크다운 파일. 동기화는 켤 때만 켜고, 그때도 데이터는 당신의 Google Drive 또는 GitHub 저장소에만 머뭅니다.

- **다음 정보는 일절 수집하지 않습니다:** 귀하의 노트·음성 메모 등 사용자 생성 콘텐츠의 내용, 이름·이메일·전화번호 등 연락처 정보, 신원과 연결된 IP 주소·기기 식별자·위치 정보, 계정 자격 증명(계정·로그인 기능 자체가 없음), 행동 분석 또는 사용성 추적.

### 시작하기

- **다운로드** — [Releases](https://github.com/empty-user77/cosmica-releases/releases) 페이지에서 최신 `.dmg`를 받아 `Cosmica.app`을 `/응용 프로그램`으로 드래그하면 끝입니다. macOS Apple Silicon 빌드를 제공합니다.
- **자동 업데이트** — 설치 후에는 앱이 백그라운드에서 주기적으로 새 버전을 확인합니다. 업데이트가 준비되면 우상단에 배너가 떠서, 한 번 클릭으로 새 버전으로 재시작됩니다.
- **시스템 요구사항** — macOS 11 Big Sur 이상, Apple Silicon (M1/M2/M3/M4).
- **문의** — `yongyongdev@gmail.com`로 피드백을 보내주세요.

---

## 中文 (简体)

### 为 AI 原生而生的 Markdown 笔记

AI 最易读、最易理解的格式 —— **纯 Markdown**。语音备忘、消息提醒、会议记录、稍纵即逝的灵感 —— 所有碎片汇入同一棵文件树，沉淀为你的个人知识库。

Cosmica 是为大语言模型时代设计的 AI 原生记事本。Claude、GPT、Gemini —— 当今所有主流 LLM 在训练阶段接触最多的结构化格式正是 Markdown。标题、列表、代码块、链接都能原生承载语义。Cosmica 让任何输入最终都以 `.md` 文件留存，让你的思考以「模型直接可读」的格式累积。

> Obsidian 的数据主权、Notion 的丝滑编辑器、Claude 的推理能力 —— 所需皆备，无一强求。

### 同一格式，多种来源

语音、消息、会议、手写 —— 无论从哪条路径进入，都会落入同一棵文件树和同一张标签图谱。

- **文件即真实来源。** Markdown 文件是 source of truth，数据库仅作缓存。「以 AI 可读格式累积」是核心原则。
- **文件即数据。** 卸载应用 —— 你的 `.md` 笔记依然在。每条笔记都是操作系统的普通文本文件，Obsidian、VS Code 或任何工具都能等价打开。
- **Claude 原生阅读。** 不用 HTML 或专有格式，只用 LLM 按 token 解析最干净的 Markdown。注入为 prompt 上下文时零噪音。
- **可作为 prompt 上下文复用。** 一行命令即可将任意文件作为上下文注入 Claude CLI，无需转换、无需清洗。

### 笔记与 AI，自第一天起就融为一体

启动时，Cosmica 自动检测系统中已安装的 **Claude Code CLI** 和 **Codex CLI**。无需额外 API Key，无需额外订阅 —— 继续使用你已在用的 AI 环境。输出通过 SSE 实时流入笔记。

- **CLI 自动检测 + 优先级** —— Claude → Codex → API 顺序降级。可在设置中调整。
- **本地 AI 环境** —— Cosmica 以本地 Claude CLI 为后端，提供无云依赖的 AI 笔记体验。
- **内置 AI 动作** —— 摘要 · 推荐标签 · 关联笔记 · 拓展想法 · 生成 Q&A。
- **可自定义摘要 prompt** —— 修改模板，让摘要贴合你的项目、团队或个人语气。

### 语音备忘 —— 说出来即留存

录音 → STT → AI 摘要 → 标签提取 → Markdown 保存。整条流水线一键运转。原始文字稿始终保留，提取出的标签可随时编辑。

- **Whisper.cpp · Web Speech API** —— 默认使用 Web Speech API；需要离线与更高准确度时切换至本地 Whisper。
- **接收即摘要** —— 接收瞬间触发 AI 摘要 + 标签提取，笔记落地即整洁。
- **离线可用** —— Whisper + 本地 Claude CLI 让核心功能脱离网络也能运行。

### Inbox · Bot Collector —— 路上的消息自动入库

通过 Slack、Telegram、Discord 发出的消息，Cosmica 会自动接收并记录为笔记。附件与图片按日期归入 `~/CosmicaNotes/Attachments`。笔记也能反向发送回频道。

- **来自 Telegram · Slack · Discord** —— 一座桥，三条通道。
- **逐条文件或按日聚合** —— 每条一文件，或每日滚动文件，由你选择。
- **GitHub 仓库自动引导** —— 通过 `gh` CLI 列出你授权的仓库，下拉直选。空仓库会自动提交 README 与同步标记完成初始化，非 Cosmica 仓库会被安全拒绝。

### 编辑器 —— Milkdown 所见即所得 + Markdown 兼容

基于 Milkdown 的所见即所得体验，但保存下来的就是纯 Markdown。同一个文件在 VS Code、Obsidian 或任何编辑器中打开 —— 行为完全一致。

- **Milkdown WYSIWYG + CodeMirror 源码模式** —— 自由切换；文件即真实来源。
- **`#标签` 自动识别 → 传播至图谱视图** —— 自动从正文抽取行内标签，侧栏、图谱、导出实时同步。
- **`[[wiki 链接]]` 自动补全** —— 输入双方括号即可链入笔记。保存时索引刷新并传播至图谱。

### 搜索 —— 全文检索 + AI 语义

基于 MiniSearch 的全文索引，目标是在 10,000 条笔记上 100ms 内响应。当关键词不足以表达意图时，AI 语义搜索能理解意图，找出相关笔记。

- **全文搜索 (⌘K)** —— SQLite FTS5 引擎，支持标签 · 文件夹 · 来源过滤与命令面板（`⇧⌘K`）。
- **组合查询** —— `#AI folder:dev source:voice` 一类的组合查询是一等公民。
- **省 token 索引** —— 标签与反向链接索引仅在保存时增量刷新，规模再大也保持轻快。
- **n-gram 中文分词** —— 无需形态学分析器，中文部分匹配也自然奏效。
- **AI 语义搜索** —— 命中过少时，Cosmica 自动建议基于 Claude 的语义检索。

### 图谱视图 —— 你自己的星座

D3 力导向图谱让笔记间的关系一目了然。节点大小随连接数变化，颜色按标签分组。

- **反向链接与标签两种图谱** —— D3 力导向，可探索最多 500 个节点。
- **标签 · 文件夹 · 来源过滤** —— 收窄至某些标签，聚焦到一个主题。
- **点击即跳转** —— 点击节点直接跳入对应笔记。

### 导出至 NotebookLM —— 按标签合并，按 20 万字切分

将带某标签的笔记合并为单个 Markdown，并按 NotebookLM 上限自动切分为 20 万字片段。切分仅发生在笔记边界处，上下文绝不断裂。

- **任意标签组合** —— `#AI`、`#architecture` 或任意组合，自由构建合并包。
- **笔记边界切分** —— 文件只在自然边界处切，绝不在笔记中段截断。
- **Markdown / PDF 导出** —— 同一套导出流水线服务于共享与备份。

### 同步 —— 经由你自己的云，无中继

Cosmica 没有账户，也没有中间人。同步只通过**你自己的** Google Drive 或 **你自己的** GitHub 仓库进行。桌面与笔记本、工作室与家 —— 同一棵 Markdown 树只在你掌控的云中流动。

- **Google Drive · GitHub Repo · 无中继** —— 选用基于 Google OAuth 的 Drive API，或通过 `gh` CLI 认证的任意 GitHub 仓库。无论选哪种，多设备同步遵循同一套规则。
- **MD5 增量 + 冲突双留** —— 仅上传变更字节。两边都改动时，Cosmica 保留双份，让你刻意地合并。
- **细粒度开关** —— Markdown、附件、音频可独立开关。原始音频留本地、只同步笔记 —— 由你决定。

### 桌面端 ↔ 移动端（即将推出）—— 扫一次 QR 直连桌面

Cosmica 被设计为**多设备知识系统**。桌面端 macOS 应用已发布，移动端伴侣应用即将到来。

- **桌面应用（macOS —— 现已可用）** —— 撰写、整理、串联笔记的主要工作空间。
- **移动应用（iOS / Android —— 即将推出）** —— 在路上即刻捕捉灵感，随时随地浏览知识库，从桌面停下的地方无缝继续。
- **一次扫码，直接配对** —— 扫一次 QR，手机即在同一 Wi-Fi 或 Tailscale 中直连桌面。无新订阅，无云中继。
- **从手机调用桌面 AI** —— 在手机上触发摘要、推荐标签、关联笔记，桌面 Claude CLI 接管处理并通过 SSE 流式回传。
- **Tailscale · 局域网自动探测** —— CGNAT(`100.64/10`)、RFC1918、link-local 均会被识别，自动走可达的最佳路径。无外部服务器。
- **默认轮询模式** —— 即便笔记本没有公网 IP 也开箱即用。
- **安全优先的配对** —— QR 仅一次性签发 256 位 bearer token，首次使用即作废。截图也无法重放。
- **省 token 桥接** —— 仅传送标题 + 标签 + 前 200 字，而非全文 —— 既便宜、又快、又私密。

### 你的数据，你的文件

无注册，无 Cosmica 账号。源头永远是你主目录里的 Markdown 文件。同步是「按需开启」，开启后数据也仅流经你自己的 Google Drive 或你拥有的 GitHub 仓库。

- **以下信息我们一概不收集：** 笔记、语音备忘等用户生成内容；姓名、邮箱、电话等联系方式；与身份关联的 IP、设备标识或位置信息；账户凭证（本应用没有账户与登录）；行为分析或使用埋点。

### 开始使用

- **下载** —— 在 [Releases](https://github.com/empty-user77/cosmica-releases/releases) 页面获取最新 `.dmg`，将 `Cosmica.app` 拖入 `/应用程序` 即可。提供 macOS Apple Silicon 构建版本。
- **自动更新** —— 安装后，应用程序在后台定期检查新版本。新版本准备就绪时，右上角会出现横幅，点击即可重启并加载新版本。
- **系统要求** —— macOS 11 Big Sur 或更高版本，Apple Silicon (M1/M2/M3/M4)。
- **反馈** —— 请发送邮件至 `yongyongdev@gmail.com`。

---

<p align="center">
  <a href="https://www.cosmica.ink/">cosmica.ink</a> ·
  <a href="https://github.com/empty-user77">GitHub</a> ·
  <a href="https://www.linkedin.com/in/yongyonglee">LinkedIn</a>
</p>
