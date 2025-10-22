# 📜 Utility Scripts

This directory contains helpful scripts to automate common tasks for your practitioner website.

---

## 📬 Setup Scripts

### `setup-formspree.sh`

**Automated Formspree configuration for the contact form**

Quickly set up your contact form with Formspree in under 60 seconds. This interactive script will:

- ✅ Guide you through creating a Formspree account (if needed)
- ✅ Prompt you for your Formspree Form ID
- ✅ Automatically create or update your `.env.local` file
- ✅ Provide testing instructions and next steps

**Usage:**
```bash
./scripts/setup-formspree.sh
```

**What you'll need:**
- A Formspree account (free tier available at [formspree.io](https://formspree.io))
- Your Formspree Form ID (e.g., `xyzabc12`)

**Example:**
```bash
$ ./scripts/setup-formspree.sh

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📬 Formspree Contact Form Setup
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📝 Step 2: Enter Your Form ID

Enter your Formspree Form ID: xyzabc12

✅ Setup Complete!

Your Formspree endpoint has been configured:
  https://formspree.io/f/xyzabc12

📌 Next Steps:

1. Restart your development server:
   npm run dev
   
2. Test your contact form at http://localhost:3000
```

---

## 🔧 Data Management Scripts (Coming Soon)

### `formatData.js`

**Format and validate practitioner data**

Utility to format raw data into the correct structure for `practitioner.json`.

**Status:** Placeholder (to be implemented)

### `scrapeData.js`

**Web scraping utility for data collection**

Tool to extract practitioner data from websites and convert it into the template format.

**Status:** Placeholder (to be implemented)

---

## 🆘 Troubleshooting

### Script Permission Denied

If you get a "permission denied" error:

```bash
chmod +x scripts/setup-formspree.sh
```

### Script Not Found

Ensure you're running the script from the project root:

```bash
cd /path/to/practitioner-website-template
./scripts/setup-formspree.sh
```

---

## 💡 Need Help?

- **Contact Form Setup:** See [FORM-SETUP.md](../FORM-SETUP.md) for detailed documentation
- **General Questions:** Check the main [README.md](../README.md)
- **Design System:** See [DESIGN-SYSTEM.md](../DESIGN-SYSTEM.md)
- **UX Guidelines:** See [UX-AUDIT.md](../UX-AUDIT.md)

---

## 🚀 Contributing

Have an idea for a new utility script? Feel free to contribute!

**Potential script ideas:**
- Image optimization and resizing
- Data validation and error checking
- Backup and restore practitioner data
- Generate placeholder content for testing
- Deploy configuration helpers

Open an issue or submit a pull request with your suggestions!

