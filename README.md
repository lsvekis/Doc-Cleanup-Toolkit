
# Google Docs Cleanup Toolkit (Apps Script)

A comprehensive Google Apps Script toolkit to **clean, normalize, and refactor Google Docs**
created from AI drafts, copy‑pasted content, and collaborative editing artifacts.

## ✨ Features
- Remove AI boilerplate (e.g. *“As an AI language model…”*)
- Normalize punctuation, spacing, quotes, dashes
- Clean lists, fake bullets, duplicate items
- Normalize and deduplicate headings
- Remove placeholders (Lorem ipsum, TBD, etc.)
- Remove empty tables, junk paragraphs, extra breaks
- UI menu + optional sidebar
- Safe-by-default cleanup pipeline
- Test content generator for validation

## 📂 Repository Structure
```
doc-cleanup-toolkit/
├─ src/
│  ├─ Code.gs            # Core cleanup logic
│  ├─ UI.gs              # Menus + sidebar hooks
│  └─ Tests.gs           # Test content + validation
├─ Sidebar.html          # Optional sidebar UI
├─ appsscript.json       # Manifest
└─ README.md
```

## 🚀 Getting Started

1. Create a Google Doc
2. Extensions → Apps Script
3. Copy files from `/src` into your project
4. Reload the document
5. Use **Doc Cleanup** menu

## 🧪 Testing
Run:
```
populateDocWithMessyTestContent()
runAllCleanup()
```

## 🔒 Safety
- Never removes the last paragraph of a document section
- No destructive actions in “Safe Defaults”
- Risky actions clearly labeled

## 📄 License
MIT
