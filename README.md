# Phamicha Reports / Báo cáo Phamicha

## 🌐 Open the report / Mở trang báo cáo

**[https://phamicha.github.io/phamicha-reports/](https://phamicha.github.io/phamicha-reports/)**

This is the rendered website. The repository below stores the source files. You can also find the live URL in **Settings → Pages → Visit site**.

Đây là trang web hiển thị báo cáo. Kho GitHub bên dưới chứa các file mã nguồn. Bạn cũng có thể tìm đường link ở **Settings → Pages → Visit site**.

## 🤖 Tutorial Claude — team weekly progress (English video + subtitles)

[Watch the tutorial](https://phamicha.github.io/phamicha-reports/guides/team-weekly/) · [Download MP4](guides/team-weekly/team-weekly-tutorial-en.mp4) · [Slides (English)](guides/team-weekly/AI_Team_Weekly_Progress_EN.pptx) · [Slides (Tiếng Việt)](guides/team-weekly/AI_Team_Weekly_Progress_VN.pptx)

Every member gets tasks, shared or individual, and updates their own GitHub page with Claude every Friday. The leader's AI reads each member's page to see the team's progress. The guide covers creating the report folder, publishing it on GitHub Pages, the weekly prompts, and the leader roll-up.

Mỗi thành viên được giao nhiệm vụ (chung hoặc riêng) và dùng Claude cập nhật trang GitHub cá nhân mỗi thứ Sáu. Leader chỉ cần dùng AI đọc trang của từng người là biết tiến độ nhóm. Video tiếng Anh có phụ đề, kèm slide EN/VN.

## 🎬 Video hướng dẫn ChatGPT và GUI — giọng đọc tiếng Việt

[Xem video và hướng dẫn từng bước](https://phamicha.github.io/phamicha-reports/guides/chatgpt-github/) · [Tải video MP4](guides/chatgpt-github/video-vi.mp4) · [Bộ prompt thực hành](guides/chatgpt-github/prompts-vi.txt)

Hướng dẫn tạo trang cá nhân và cập nhật mỗi thứ Sáu: nghiên cứu Top repo, hội thảo, việc làm bằng ChatGPT; lưu HTML đúng mẫu; GUI Process; kiểm tra rồi GitHub Upload. Video có giọng AI tiếng Việt, mục chọn theo thời gian và lời hướng dẫn. Ảnh dùng bản báo cáo đã lưu, không phải dữ liệu mới được xác minh.

## 📘 Create your own reports / Tự tạo báo cáo cho ngành khác

**[English step-by-step guide](docs/CREATE_YOUR_REPORTS_EN.md)** · **[Hướng dẫn tiếng Việt](docs/CREATE_YOUR_REPORTS_VI.md)**

Follow the Biomedical / Life Sciences example from choosing your scope and verifying official sources to generating bilingual conference/job reports, publishing on your own GitHub Pages, and making cumulative weekly updates.

Làm theo ví dụ Y sinh / Life Sciences: chọn phạm vi, xác minh nguồn, tạo báo cáo hội thảo và tuyển dụng EN/VN, đăng lên GitHub cá nhân và cập nhật tích lũy hằng tuần.

- **[Empty working starter / Bản mẫu có thể mở ngay](examples/biomedical-life-sciences/)** — separate from the current reports; no real opportunities are preloaded.
- **[English prompts](docs/PROMPTS_EN.md)** · **[Prompt tiếng Việt](docs/PROMPTS_VI.md)** — conference research, job search, weekly updates and HTML generation.
- **[JSON format + labelled practice data / Định dạng và dữ liệu thực hành](docs/DATA_FORMAT_EN_VI.md)**.

English is the default. Use **EN / VN** to switch the interface and translated report descriptions without resetting filters.

Three reports in one self-contained HTML: Conferences & journal calls 2027, APAC Geospatial Jobs, and GitHub Top 20 Weekly. Search, filters, sorting, CSV/JSON exports and full offline HTML download are included.

## Source dates

- Conferences / MDPI: 47 entries from 13 November 2026.
- APAC: 10 archived vacancies from 11 October 2026; current hiring status unverified.
- GitHub: 20 repositories and 10 Trending estimates from the retained 14–15 November sample; not freshly verified API data.

Interface translation/build updated on 16 November 2026; this does not change the original source-check dates.

## Publish or update / Đăng hoặc cập nhật

See **HUONG_DAN_GITHUB_EN_VN.txt** for the full English/Vietnamese guide.

For a simple update, upload a replacement **index.html** using Add file → Upload files and commit to **main**. GitHub Pages republishes from **main / root** after it is enabled in Settings → Pages.

For source-based updates, edit **data.json**, run `python3 build.py`, and commit the synchronized data/template/output. Importing JSON in the browser changes only that session; use Download full HTML before closing the tab, then upload it as index.html.

The source is buildless HTML/JavaScript and needs no API keys or external runtime libraries. Open index.html directly for offline use. Weekly research and committing fresh data remain separate from Pages hosting.
