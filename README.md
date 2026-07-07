# website

# Web Forms Hosting Platform

A lightweight, secure hosting solution for browser-based HTML web forms and internal tools.  
This repository powers a live web app deployed via **Azure Static Web Apps**, with automatic deployment through **GitHub Actions**.

---

## 📋 Overview

This repository is part of a project to migrate self-contained HTML web forms away from SharePoint (where Microsoft Defender's security scanning was blocking access) and onto a proper cloud hosting platform.

The result is a fast, reliable, HTTPS-secured web app that:

- ✅ Loads instantly from anywhere
- ✅ Bypasses SharePoint's HTML/JS file scanning restrictions
- ✅ Is fully version-controlled via Git
- ✅ Automatically redeploys on every push
- ✅ Costs $0 on the Azure Free tier for basic use

---

## 🏗️ Architecture

```text
┌──────────────────────────────────────────────┐
│  Developer / Author                          │
│  Edits HTML in VS Code                       │
└──────────────────────────────────────────────┘
                     ↓
                git push
                     ↓
┌──────────────────────────────────────────────┐
│  GitHub Repository                           │
│  Source of truth for the form's code         │
└──────────────────────────────────────────────┘
                     ↓
              GitHub Actions
                     ↓
┌──────────────────────────────────────────────┐
│  Azure Static Web Apps                       │
│  Serves the site over HTTPS with free SSL    │
└──────────────────────────────────────────────┘
                     ↓
                  User
                (via SharePoint link, OneDrive
                 shortcut, or direct URL)