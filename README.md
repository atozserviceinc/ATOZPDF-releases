# ATOZPDF-releases

ATOZPDF 배포 파일 (설치 파일·실행 파일) 저장소입니다.
# ATOZPDF

<img src="src/ATOZPDF.App/Assets/atozpdf-256.png" width="96" alt="ATOZPDF icon" />

**Free, open-source PDF Reader / Editor for Windows — by [ATOZ SERVICE INC](#about-atoz-service-inc), a leader in AI**
**Windows용 무료 오픈소스 PDF 뷰어·편집기 — AI 선도기업 ATOZ SERVICE INC 제작**

![license](https://img.shields.io/badge/license-MIT-blue) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6) ![.NET](https://img.shields.io/badge/.NET-10-512BD4)

ATOZPDF is built on Google's **PDFium** engine (the PDF engine inside Chrome) with a native WPF interface.
The UI is available in **Korean and English** and can be switched instantly.

ATOZPDF는 Chrome에 들어 있는 PDF 엔진 **PDFium** 위에 WPF 화면을 올린 프로그램입니다. 화면은 **한국어 / English** 로 즉시 전환됩니다.

---

## Download / 다운로드

| File | Description |
|---|---|
| `ATOZPDF-<version>-x64.msi` | Installer for Windows 10 (22H2) / 11, 64-bit — 설치 파일 |
| `ATOZPDF-<version>-win-x64-portable.zip` | Portable version, no install needed — 설치 없이 압축만 풀어 실행 |

Both include the .NET runtime, so nothing else needs to be installed.
두 파일 모두 .NET 런타임을 포함하므로 따로 설치할 것이 없습니다.

> The installer is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**.
> 아직 코드 서명이 없어 SmartScreen 경고가 나올 수 있습니다. **추가 정보 → 실행**을 누르세요.

## Features / 기능

| | |
|---|---|
| View · 보기 | Continuous scroll, thumbnails, zoom (Ctrl+wheel, fit width), password-protected PDFs, drag & drop |
| Search · 검색 | Whole-document search (F3), result markers, **highlight all results** |
| Pages · 페이지 | Rotate, delete, reorder, insert blank page, insert / merge PDFs, extract / split pages |
| Edit · 편집 | **Edit existing text** — click a paragraph to rewrite it with **automatic re-wrapping** in the original width, line spacing, font and color (or drag to edit specific text pieces; the original text is really removed; empty = delete), add text (Korean via Malgun Gothic), highlight, rectangle, whiteout, sticky note, image |
| Draw · 그리기 | **Freehand pen** (color / width), rectangle, ellipse / circle, line, arrow (Shift = snap), underline, strikethrough, **delete object** tool to remove any drawing / shape / image / text block |
| Edit objects · 개체 편집 | Select any drawing / shape / image / text block, **drag to move, drag a corner to resize**, arrow keys to nudge, Delete to remove |
| Forms · 양식 | **Fill PDF forms** — text fields (Korean OK), check boxes, radio buttons, combo / list boxes; Tab to the next field; values saved into the PDF. **Prepare forms** — add text / multi-line fields, check boxes, radio groups and dropdown lists by click or drag; rename, edit options, mark required, delete |
| OCR · 글자 인식 | **Recognize text in scanned PDFs** with the OCR built into Windows 10 / 11 (Korean, English, …) — invisible text layer, so pages look the same but become searchable and copyable |
| Redact · 영구 삭제 | Mark areas (or all search hits) and **remove text, images and annotations from the file for good**; remaining text on the same line stays in place; fallback to page-as-image |
| Sanitize · 숨은 정보 제거 | **Remove hidden information** before sharing — metadata, JavaScript / auto actions, attachments, content outside the crop, thumbnails, edit history, optionally comments and invisible text — with a report |
| Security · 보안 | **Password protection (AES-256)** — open password, restrict printing / copying / editing; remove protection; restrictions set by authors are respected |
| Panels · 패널 | Sidebar tabs: **pages, bookmarks, comments list** (jump, edit, delete); **edit bookmarks** — add at current view, rename (F2), delete, move, indent / outdent, change destination |
| Create · 만들기 | **Word / Excel / PowerPoint → PDF** (File menu or drag & drop; uses Microsoft Office if installed, otherwise free LibreOffice), images → PDF |
| Convert · 변환 | **PDF → Word (.docx)** — text, fonts, sizes, colors, paragraphs, alignment and images rebuilt as editable Word paragraphs (page size & margins kept; scanned pages via OCR); **export pages as PNG / JPG** (72–300 dpi) |
| Optimize · 크기 줄이기 | **Reduce file size** — downsample and recompress photos / scans (best quality / balanced / smallest), password protection kept |
| Links · 링크 | **Add / edit / delete links** to web addresses, email or pages; click to follow (asks before opening web addresses) |
| Page setup · 용지 | **Crop pages**, remove crop, **change page size** (A4, Letter … or custom; scale content to fit or keep size) |
| Attachments · 첨부 | Sidebar **Files** tab: attach files to the PDF (drag & drop), save, open, delete (programs/scripts are never opened directly) |
| Tabs · 탭 | **Multiple documents in tabs** in one window (Ctrl+Tab, Ctrl+W); opening another PDF from Explorer adds a tab to the running window |
| Fill & Sign · 표시 | Check ✓, cross ✗, circle ○, line —, dot ● marks; **stamps** (Approved / Reviewed / Confidential / Draft … or custom, with date & name) |
| Document · 문서 | **Watermark** (text, size, opacity, angle, page range), **header & footer / page numbers** ({page}, {total}, {date}) |
| Sign · 서명 | **Signature** — draw with mouse/pen, type your name in a handwriting font, or use a signature image (white background removed); saved for reuse; optional date below. Visual signature, not a certificate-based digital signature |
| Create · 만들기 | New document (A4 / Letter / Legal / A3 / A5 / B5, portrait / landscape), **PDF from images**, image pages |
| Other · 기타 | Undo / redo (30 steps), copy text from area, export PNG / TXT, print, Korean ⇄ English UI |

> "Edit text" really removes the original text objects. "Whiteout" (and the fallback for scanned pages) only covers content with a white box; the original remains in the file, so do not use it to remove personal data.
> "텍스트 수정"은 원래 글자를 실제로 지우고 다시 씁니다. "지우기"(그리고 스캔 페이지용 덮어쓰기)는 흰 상자로 **가리는** 기능이라 원본이 파일 안에 남습니다.
