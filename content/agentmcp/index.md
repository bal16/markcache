---
title: "Agent & MCP"
description: "Registry dan server MCP untuk coding agent, plus koleksi skill. Dipilih dari alat yang benar-benar dipakai harian dan sudah dicoba sendiri."
category: "agentmcp"
domain: dev
icon: "puzzle"
tags: ["mcp", "agent", "ai"]
updated: "2026-11-25"
created: "2026-11-06"
draft: false
featured: true
order: 9
---

# Agent & MCP

> Isi untuk coding agent kamu: MCP server dan koleksi skill yang berguna, plus registry resmi.
> Fokus yang benar-benar dipakai harian, bukan daftar 500 server tanpa review.

## Registry & Direktori

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — direktori MCP terbesar (97 ribu+ bintang), dikelompokkan per kategori. `mcp` ⭐
- [MCP Registry Resmi](https://registry.modelcontextprotocol.io/) — registry resmi protokol MCP untuk memeriksa server mana saja yang terdaftar. `mcp` ⭐
- [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients/) — daftar client MCP untuk beragam host agent. `mcp`
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — direktori skill agent terkurasi, dibagi per topik. `skill` ⭐
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) — direktori skill agent terbesar (1.000+ skill) dari tim dev resmi maupun komunitas, kompatibel lintas agent. `skill` ⭐
- [glama.ai MCP Directory](https://glama.ai/mcp/servers) — indeks MCP dengan rating dan status pemasangan. `mcp`

## MCP Harian

- [Context7](https://context7.com/) — arahkan docs library terkini langsung ke LLM; versi terbaru, bukan data latihan. `docs` ⭐
- [Claude Mem](https://github.com/thedotmack/claude-mem) — lapis memori antarsesi untuk coding agent: keputusan, konteks, riwayat. `memori` ⭐
- [Browser Use](https://github.com/browser-use/browser-use) — kendalikan browser lewat agent untuk navigasi dan scraping, termasuk mengisi form. `browser` ⭐
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — automasi browser resmi Microsoft; testing & QA yang bisa diaudit. `browser`
- [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) — tarik lalu ekstrak data web terstruktur untuk agent. `scrape`
- [FigCraft](https://github.com/storytold/figcraft) — aplikasi desain UI open-source berbasis Rust dengan MCP server bawaan untuk manipulasi canvas dan auto-layout komponen lokal. `desain` `mcp` ⭐

## Klien Agent

- [OpenCode](https://opencode.ai/) — coding agent open-source: CLI/TUI lintas provider, bukan terkunci di satu vendor. `agent` ⭐
- [Oh My Pi](https://github.com/can1357/oh-my-pi) — coding agent terminal dengan LSP terintegrasi, *hash-anchored patching*, subagent paralel di worktree, dan REPL multi-bahasa. `agent` ⭐
- [Antigravity CLI (agy)](https://github.com/google-antigravity/antigravity-cli) — CLI/TUI coding agent Google Antigravity dengan orkestrasi multi-step dan subagent, ringan untuk sesi SSH. `agent` ⭐

## Metodologi & Framework Agent

Superpowers mengambil alih alur kerja agent dari pembuatan spec sampai review. Matt Pocock dan pstack menyerahkan kendali prosesnya ke engineer: skillnya kecil dan bisa dipilih satu-satu.

- [Superpowers](https://github.com/obra/superpowers) — metodologi dev lengkap untuk agent: TDD, debugging, git worktree, penyelesaian konflik merge. `skill` ⭐
- [mattpocock/skills](https://github.com/mattpocock/skills) — skill kecil untuk rekayasa sehari-hari: TDD, review kode, diagnosis bug, prototipe, handoff. Pilih sendiri yang mau dipasang; proses kerja tetap di tangan engineer. `skill` ⭐
- [pstack](https://github.com/backnotprop/pstack) — prinsip dan skill rekayasa AI yang ketat dari Poteto, awalnya plugin Cursor. Kebanyakan skillnya berdiri sendiri dan bisa dipakai tanpa skill pstack lain. `skill` ⭐

## Skills UI & Desain

- [rossark-motion-skill](https://github.com/rossark0/rossark-motion-skill) — ubah SVG statis jadi animasi 60 fps yang natural untuk React Native & SwiftUI. `animasi` ⭐
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — panduan *design engineering* & mikro-animasi UI agar komponen tidak terasa generik. `ui` ⭐
- [impeccable](https://github.com/pbakaus/impeccable) — panduan tipografi dan kosakata desain, dengan detektor *AI slop* supaya UI tidak terlihat generik. `ui` `desain` ⭐
- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — koleksi *design intelligence* lokal (palet warna, pasangan font, layout, chart) untuk agent UI/UX. `ui` `ux` ⭐
- [taste-skill](https://github.com/Leonxlnx/taste-skill) — kerangka *anti-slop* untuk frontend dengan variasi gaya visual dan *gate* verifikasi hasil. `ui` `desain`
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — kumpulan skill resmi Vercel termasuk *Web Design Guidelines* (100+ aturan UX & pola komponen). `ui` `ux` ⭐
- [oil-ui](https://github.com/oil-oil/oil-ui) — dorong agent mengeksplorasi beberapa arah visual UI secara paralel dan menyempurnakannya lewat inspeksi visual. `ui` `desain`
- [ux-ui-agent-skills](https://github.com/plugin87/ux-ui-agent-skills) — skill *design system* dengan token DTCG dan standar aksesibilitas WCAG 2.2 (AA–AAA). `ui` `a11y`
- [uxuiprinciples/agent-skills](https://github.com/uxuiprinciples/agent-skills) — prinsip UX fundamental lengkap dengan protokol evaluasi dan checklist audit antarmuka dalam format `SKILL.md`. `ux` `desain`
- [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) — panduan & skill resmi Figma MCP (`design-to-code`, `generate-design`); alurnya mudah diporting ke Figcraft MCP. `figma` `desain`
- [openai/skills](https://github.com/openai/skills) — katalog skill terstruktur (`figma-generate-design`, `figma-generate-library`) untuk variabel desain dan library komponen, sampai ke verifikasi visual. `figma` `desain`
- [figma-console-mcp-skills](https://github.com/southleft/figma-console-mcp-skills) — kumpulan `SKILL.md` untuk ekspor token, audit aksesibilitas, dan analisis komponen berbasis MCP. `figma` `ui`
- [figma-to-code-skill](https://github.com/applyagency/figma-to-code-skill) — konversi desain ke kode dengan loop validasi visual berulang hingga presisi piksel. `figma` `ui`
- [heydamir/unslop](https://github.com/heydamir/unslop) — rapikan UI hasil *vibecoding* secara bertahap, dari gradasi ungu generik sampai label emoji. `ui` ⭐
- [nutlope/hallmark](https://github.com/nutlope/hallmark) — skill review desain anti-slop dengan pengecekan lintas *viewport* dan perbandingan *before/after*. `ui`
- [logo-design](https://github.com/kaankiziltug/logo-design-skill) — pandu agent mendesain logo dari brief sampai berkas produksi. Mencakup konsep SVG geometris, pengujian di ukuran 16 px dan satu warna, varian ekspor, dan pustaka 1.400+ logo rujukan yang bisa dicari. `ui` `desain` ⭐
- [web-asset-generator](https://github.com/alonw0/web-asset-generator) — buat favicon dan ikon aplikasi PWA dari logo atau teks slogan, lengkap dengan gambar Open Graph untuk berbagi ke media sosial. Tag meta HTML dan pemasangan ke framework web ikut disiapkan. `ui` `desain` ⭐

## Skills Menulis & Anti-Slop

- [bahasa-skills](https://github.com/alvinindra/bahasa-skills) — panduan menulis bahasa Indonesia sesuai EYD V & KBBI, bebas gaya AI kaku. `menulis` ⭐
- [blader/humanizer](https://github.com/blader/humanizer) — bersihkan pola tulisan khas AI agar teks bahasa Inggris terdengar natural. `menulis`
- [theclaymethod/unslop](https://github.com/theclaymethod/unslop) — audit & tulis ulang teks buatan AI agar terdengar manusiawi, lengkap dengan profil gaya tulisan sendiri. `menulis` ⭐
- [peteromallet/desloppify](https://github.com/peteromallet/desloppify) — scanner & skill refactoring untuk membersihkan *dead code*, duplikasi, dan *bloat* di repo hasil AI. `kode` ⭐
- [dharmawan-id/anti-ai-slop](https://github.com/dharmawan-id/anti-ai-slop) — standar anti-slop dwibahasa (Inggris & Indonesia) dalam format skill, CLI, dan server MCP. `menulis`
- [antislop](https://github.com/miqdadbadjuber/anti-slop) — buku aturan anti-slop untuk agent coding: 40 aturan bertingkat plus enam skill domain (UI, copywriting, aksesibilitas, layout mobile, piksel, kode) yang dimuat sesuai tugas. `ui` `menulis` `kode` ⭐

## Skills Domain & Tooling

- [anthropics/skills](https://github.com/anthropics/skills) — skill resmi Anthropic: dokumen, komponen, hingga otomasi kantor. `skill` ⭐
- [agentskills.io](https://agentskills.io/) — standar terbuka Agent Skills; format yang dibaca Claude Code dan OpenCode. `standar`
- [marketingskills](https://github.com/coreyhaines31/marketingskills) — playbook SEO teknis, CRO, dan *copywriting* siap pakai untuk agent. `marketing`
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — CLI terbuka (`npx skills`) untuk mencari dan memasang skill lintas agent. `tooling`
- [find-skills](https://skills.sh/vercel-labs/skills/find-skills) — pandu agent mencari skill yang relevan di skills.sh, menilai kandidat dari jumlah pemasangan, lalu menyiapkan perintah pasangnya. `tooling` `skill` ⭐
- [supabase/agent-skills](https://github.com/supabase/agent-skills) — best practice resmi Postgres, desain skema, dan SQL aman untuk Supabase. `database`
- [cloudflare/skills](https://github.com/cloudflare/skills) — skill resmi untuk membangun di Cloudflare Workers & Agents SDK. `infra`
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — koleksi skill gamedev lintas engine (Godot, Unity, Three.js, Phaser) dan QA aset 2D. `gamedev` ⭐
- [agent-skill-pixel-art](https://github.com/ervareza/agent-skill-pixel-art) — buat & audit pixel art *engine-ready* (grid, palet retro, sprite sheet). `gamedev` `pixel-art`
- [pixel-art (ARIS)](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/tree/main/skills/pixel-art) — buat ilustrasi pixel art berbasis vektor SVG murni tanpa API eksternal. `svg` `pixel-art`

## Ekosistem & Subagent

- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — kurasi lengkap ekosistem Claude Code: hooks, slash-command, status line, plugin, dan orchestrator. `kurasi` `claude-code` ⭐
- [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — 100+ subagent spesialis siap pakai untuk Claude Code (arsitektur, keamanan, debugging, infra). `subagent` `claude-code` ⭐
- [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) — koleksi file `.cursorrules` per bahasa dan framework untuk mengarahkan perilaku coding agent. `rules` `cursor` ⭐
- [awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) — daftar kurasi resmi komunitas untuk OpenCode: plugin, tema, agent, dan integrasi. `kurasi` `opencode` ⭐
- [awesome-opencode-subagents](https://github.com/ankitmundada/awesome-opencode-subagents) — koleksi 100+ definisi subagent siap pakai khusus untuk OpenCode CLI. `subagent` `opencode`
- [awesome-agy-subagents](https://github.com/Cid-oe/awesome-agy-subagents) — agregasi 4.250 subagent tervalidasi (Markdown + YAML frontmatter) untuk Antigravity CLI (`.gemini/agents/`). `subagent` `agy`
- [awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) — daftar kurasi ekstensi, tool, dan antarmuka tambahan untuk Gemini CLI. `kurasi` `gemini-cli`

## Optimasi Token & Konteks

- [ponytail](https://github.com/DietrichGebert/ponytail) — ruleset & skill anti *over-engineering* ("the best code is the code you never wrote"); memangkas boilerplate dan output kode berlebih. `optimasi` `skill` ⭐
- [caveman](https://github.com/JuliusBrussee/caveman) — skill & proxy lokal gaya bahasa ultra-ringkas untuk memangkas token output tanpa mengubah blok kode, path, dan error. `optimasi` `skill` ⭐
- [rtk](https://github.com/rtk-ai/rtk) — proxy CLI berbasis Rust tanpa dependensi yang meringkas output perintah terminal (`git`, `cargo`, `npm`, `docker`) hingga 60–90% sebelum masuk ke konteks LLM. `optimasi` `cli` ⭐
- [headroom](https://github.com/headroomlabs-ai/headroom) — lapisan kompresi (CLI wrapper, proxy, SDK, MCP) untuk mengecilkan tool output, JSON, log, dan RAG dengan mekanisme ambil-ulang payload asli berbasis hash. `optimasi` `proxy` ⭐
- [context-mode](https://github.com/mksglu/context-mode) — plugin & MCP lokal yang menahan tool output besar di sandbox dan indeks SQLite FTS5 agar context window tidak cepat penuh. `optimasi` `mcp` ⭐
- [repomix](https://github.com/yamadashy/repomix) — kemas seluruh repo jadi satu file ramah-LLM lengkap dengan penghitung token dan kompresi kode berbasis Tree-sitter. `optimasi` `cli` `mcp` ⭐
- [token-optimizer](https://github.com/alexgreensh/token-optimizer) — toolkit & hooks untuk mendeteksi *ghost tokens*, menjaga konteks tetap tajam setelah *compaction*, dan mencegah penurunan kualitas sesi panjang. `optimasi` `plugin`
- [jCodeMunch MCP](https://github.com/jgravelle/jcodemunch-mcp) — server MCP berbasis Tree-sitter untuk mengambil kode per simbol (fungsi/class) alih-alih membaca satu file penuh; gratis untuk non-komersial. `optimasi` `mcp`
- [Terse](https://github.com/inth3shadows/terse) — proxy kompresi output tool MCP; merapikan konteks dari keluaran tool yang panjang. `optimasi` `mcp`

## Server Resmi (modelcontextprotocol)

Repositori resmi proyek protokol MCP, titik awal sebelum mencari server dari komunitas.

- [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) — operasi file lokal dengan kontrol akses. `fs` ⭐
- [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) — ambil konten web dan konversi untuk konsumsi LLM. `web`
- [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) — baca, cari, dan manipulasi repo Git via agent. `git`
- [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) — graf pengetahuan persist untuk context jangka panjang. `memori`
- [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) — tool problem-solving bertahap untuk reasoning agent. `pikir`

## Komunitas

- [r/mcp](https://www.reddit.com/r/mcp/) — subreddit diskusi server & client MCP, aktif tiap minggu. `komunitas`
