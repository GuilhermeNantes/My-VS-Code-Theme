
---

# 🟥 DARK RED PREMIUM — VS CODE SETUP

A minimalist developer environment focused on clarity, contrast, and a strong red identity.

Built for serious **Backend & Fullstack Development**.

---

## 🧠 PHILOSOPHY

This setup was designed to:

* Reduce visual noise
* Improve long-session readability
* Create a strong visual identity
* Keep focus on code, not decoration

**Absolute black background + premium red accent.**
Minimal. Aggressive. Professional.

---

## 🖥 FULL PREVIEW

### Editor

<img src="./assets/Captura de tela 2026-02-13 094725.png" alt="Editor Preview">

### Terminal

<img src="./assets/Captura de tela 2026-02-13 095950.png" alt="Terminal Preview">

---

## 🧩 REQUIRED EXTENSIONS (MANDATORY)

This setup depends on these extensions for full visual consistency:

* 🔧 Prettier – Code Formatter
* 🔍 ESLint
* 🧠 GitLens
* 🎨 Material Icon Theme
* 🚨 Error Lens
* ⚡ Thunder Client

Install them from the VS Code Marketplace before applying the theme.

---

## 🎨 ICON THEME (IMPORTANT)

To activate the correct icon theme:

1. Press `Ctrl + Shift + P`
2. Type: `File Icon Theme`
3. Select **Material Icon Theme**

This ensures the correct visual structure for folders and files.

---

## ⚙ INSTALLATION

1. Open **VS Code**
2. Press `Ctrl + Shift + P`
3. Type: `Preferences: Open User Settings (JSON)`
4. Open the file
5. Paste the content from `settings.json`
6. Save
7. Reload VS Code

Done.

---

## 📁 Theme

```
{
    // =====================================================
    // 🟥 DARK CARBON  — CUSTOM SETUP
    // =====================================================

    // =====================================================
    // 🎨 WORKBENCH COLORS
    // =====================================================

    "workbench.colorCustomizations": {

      // =========================
      // 🖤 BASE — CARBON BLACK
      // =========================
      "editor.background": "#0A0A0A",
      "sideBar.background": "#0A0A0A",
      "activityBar.background": "#0A0A0A",
      "editorGroupHeader.tabsBackground": "#0A0A0A",
      "tab.activeBackground": "#0A0A0A",
      "tab.inactiveBackground": "#0A0A0A",
      "statusBar.background": "#0A0A0A",
      "titleBar.activeBackground": "#0A0A0A",
      "panel.background": "#0A0A0A",
      "terminal.background": "#0A0A0A",
      "sideBarSectionHeader.background": "#0A0A0A",

      // =========================
      // 🌫 BORDAS & SOMBRAS
      // =========================
      "widget.border": "#151515",
      "widget.shadow": "#000000",
      "editor.lineHighlightBackground": "#151515",

      // =========================
      // 🔎 QUICK PICK / COMMAND
      // =========================
      "quickInput.background": "#0A0A0A",
      "quickInput.foreground": "#D9D9D9",
      "quickInputTitle.background": "#0A0A0A",
      "quickInputList.focusBackground": "#151515",
      "pickerGroup.foreground": "#80CBC4",
      "pickerGroup.border": "#151515",

      // =========================
      // 🎯 LIST & SELECTION
      // =========================
      "list.focusForeground": "#80CBC4",
      "list.highlightForeground": "#80CBC4",
      "selection.background": "#80CBC440",

      // =========================
      // 🌊 ACCENT — TEAL IDENTITY
      // =========================
      "activityBar.activeBorder": "#80CBC4",
      "activityBarBadge.background": "#80CBC4",
      "activityBarBadge.foreground": "#0A0A0A",
      "tab.activeBorder": "#80CBC4",
      "button.background": "#80CBC4",
      "button.foreground": "#0A0A0A",
      "button.hoverBackground": "#80CBC4cc",
      "progressBar.background": "#80CBC4",
      "editorSuggestWidget.highlightForeground": "#80CBC4",
      "statusBar.debuggingBackground": "#80CBC433",
      "statusBar.debuggingForeground": "#80CBC4",

      // =========================
      // 🖥 TERMINAL COLORS
      // =========================
      "terminal.foreground": "#cdeeee",
      "terminalCursor.foreground": "#80CBC4",
      "terminalCursor.background": "#80CBC4",

      "terminal.ansiBlack": "#102522",
      "terminal.ansiRed": "#ef6b73",
      "terminal.ansiGreen": "#80CBC4",
      "terminal.ansiYellow": "#27c092",
      "terminal.ansiBlue": "#5fa7ff",
      "terminal.ansiMagenta": "#A178C4",
      "terminal.ansiCyan": "#80CBC4",
      "terminal.ansiWhite": "#e0f2f1",

      // =========================
      // 📊 STATUS BAR TEXT
      // =========================
      "statusBar.foreground": "#85878b"
    },

    "workbench.iconTheme": "symbols",

    // =====================================================
    // 🧠 EDITOR TOKEN COLORS
    // =====================================================

    "editor.tokenColorCustomizations": {
      "textMateRules": [

        // 🔑 Keywords
        {
          "scope": ["keyword", "storage.type", "storage.modifier", "keyword.control"],
          "settings": {
            "foreground": "#A178C4"
          }
        },

        // 📦 Variables
        {
          "scope": ["variable", "variable.other.object", "variable.other.property"],
          "settings": {
            "foreground": "#D9D9D9"
          }
        },

        // ⚙ Functions
        {
          "scope": ["entity.name.function", "support.function"],
          "settings": {
            "foreground": "#6A90D0",
            "fontStyle": "italic"
          }
        },

        // 🧵 Strings
        {
          "scope": ["string", "string.template", "punctuation.definition.string"],
          "settings": {
            "foreground": "#A3C679"
          }
        },

        // 🔢 Numbers & Constants
        {
          "scope": ["constant.numeric", "constant.language"],
          "settings": {
            "foreground": "#CD775C"
          }
        },

        // ➕ Operators & Braces
        {
          "scope": ["keyword.operator", "punctuation", "meta.brace"],
          "settings": {
            "foreground": "#6EBAD7"
          }
        },

        // 💬 Comments
        {
          "scope": ["comment", "punctuation.definition.comment"],
          "settings": {
            "foreground": "#5C6370",
            "fontStyle": "italic"
          }
        }

      ]
    },
}
```

---

## 🔥 WHY I BUILT THIS

As a developer, I believe environment matters.

A clean workspace:

* Improves focus
* Reduces cognitive load
* Increases productivity
* Creates identity

This is the exact setup I personally use every day for backend and fullstack development.

No distractions.
No unnecessary colors.
Just code.

---

## 📚 MORE ABOUT MY SETUP

Additional documentation:

👉 `./doc/doc.md`

---

## 👨‍💻 AUTHOR

**Guilherme Nantes**
Fullstack Developer

Made with focus.
Built for performance.
Designed for long sessions.



