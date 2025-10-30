
# ✅ Consent-O-Matic Universal Rule

This repository contains a universal rule for GDPR/IAB TCF cookie consent popups.

## 📁 Files
- `universal.json`: The rule that clicks through multi-layer consent dialogs.
- `rules-list.json`: Points to the rule file.

## 🚀 How to Use

### 1. Upload to GitHub
- Create a new public repository, e.g. `consentomatic-universal`
- Upload `universal.json` and `rules-list.json`

### 2. Link in Consent-O-Matic
- Open Consent-O-Matic settings
- Paste this URL in the Rules List field:
```
https://raw.githubusercontent.com/YOUR_USERNAME/consentomatic-universal/main/rules-list.json
```
- Click "Add List" and "Update Rules Now"

### ✅ What It Does
- Clicks "Manage Settings"
- Disables all purposes
- Opens vendor list
- Disables all vendors
- Confirms choices

