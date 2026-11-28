# Website Uptime Status Monitor — Deliverables

- Project document ID: PRJ-0001 (requested deliverable naming)
- Source repository README currently labels the project PRJ-0019. Align this identifier before merging the documents into the repository.
- Version: v1.0
- Date: 2026-11-27

## Contents
1. PRJ-0001_UI-설계서_v1.0.docx
2. PRJ-0001_기능정의서_v1.0.docx
3. PRJ-0001_API-설계서_v1.0.docx
4. PRJ-0001_디자인-시스템_v1.0.docx
5. PRJ-0001_모바일-컨셉-디자인-시안.html

## Important implementation boundary
The inspected repository currently provides a Python CLI monitor, JSON configuration, SQLite check/state history, threshold-based down/recovery messages, optional generic JSON webhook, uptime calculation, and static HTML status-page generation. It does not currently provide a web server, REST API, login, server-side site CRUD, multi-user management, scheduler service, or public status-page hosting.

The HTML file is a self-contained responsive front-end concept. It includes functional navigation, site create/edit in browser localStorage, filters, detail/history/settings/status preview, and demo-only check/alert actions. It does not call the Python engine or send network checks.

## Source references
- https://github.com/jeong-jihyun/website-uptime-status-monitor
- https://github.com/jeong-jihyun/goodnotes-digital-planner/tree/main/docs
- https://github.com/jeong-jihyun/google-sheets-template-shop/tree/main/docs
- https://github.com/jeong-jihyun/kakao-emoticon-studio/tree/main/docs
