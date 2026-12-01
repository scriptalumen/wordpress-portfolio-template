# ScriptaLumen — A Free, Colorful WordPress Portfolio Template

A complete, ready-to-use WordPress portfolio site built entirely with **free tools**. No paid themes, no Elementor Pro, no hidden costs. Download the package, run the installer, create your own admin account, and your site is live — fully designed, populated with sample content, and ready to personalize.

![Portfolio Preview](https://github.com/scriptalumen/wordpress-portfolio-template/blob/main/Portfolio-.png)

---

## What's Inside

This repository contains a **full-site migration package** created with the free Duplicator plugin. It is not just a theme — it is a complete clone of a working WordPress site, including:

| Component | Included? | Notes |
|-----------|-----------|-------|
| WordPress core files | ✅ | Standard installation |
| Elementor Free plugin | ✅ | Installed and configured |
| Hello Elementor theme | ✅ | Lightweight, minimal theme |
| Contact Form 7 + Flamingo | ✅ | Form works; email delivery requires SMTP setup (see below) |
| All pages (Home, Portfolio, About, Why Me, Contact) | ✅ | Fully designed with Elementor |
| Custom Post Type ("Projects") | ✅ | With sample project entries |
| Global colors and fonts | ✅ | Coral Pink / Magenta / Warm Off-White palette |
| Custom CSS (hover effects, card styling) | ✅ | Applied via WordPress Customizer |
| Sample images | ✅ | Placeholder images from Unsplash |
| Flamingo test messages | ✅ | Proof that the form captures submissions |
| Admin credentials | ❌ | **You will create your own during installation** |

---

## Installation Instructions

### Requirements
- A WordPress-compatible host (shared hosting, VPS, or local environment like XAMPP)
- PHP 7.4 or higher
- MySQL 5.7 or higher
- About 100MB of free space

### Step-by-Step

1. **Download the package** from the Releases section of this repository. You will get two files:
   - `archive.daf` (or `.zip`) — the full site archive
   - `[long-name]_installer.php` — the installation script

2. **Upload both files** to an empty folder on your hosting (e.g., via cPanel File Manager or FTP). Do not rename either file.

3. **Create a new MySQL database** in your hosting control panel. Note the database name, username, and password.

4. **Run the installer** by visiting:
   https://yourdomain.com/your-folder/[long-name]_installer.php
   Follow the on-screen wizard. When prompted, enter your new database credentials.

5. **Create your own admin account** (Important — see below).

6. **Log in** to WordPress using the admin username and password you created in Step 5.

7. **Update the site URL** if needed: Settings → General → update WordPress Address and Site URL to your domain.

8. **Done.** Your portfolio is live.

---

## 🔐 Creating Your Own Admin Account During Installation

This package **does not include a default admin password**. Instead, you will create your own administrator account during the installation process. This is safer and means no one else knows your login details.

**How to do it:**

1. On the first screen of the Duplicator installer, check the box labeled **"Advanced"** (usually at the bottom of the screen).

2. Proceed through the installer steps until you reach **Step 3: Update Data**.

3. Look for the **"Create New User"** option. Check the box.

4. Enter the username, password, and email address you want to use for your new admin account.

5. Complete the installation. You will be able to log in with these new credentials immediately.

**⚠️ Do not skip this step.** If you do not enable Advanced Mode and create a new user, the installer may retain the original demo admin account from the package, which is not secure. Always create your own account.

---

## ⚠️ Important Notes

### Email Delivery
The contact form uses **Contact Form 7** and **Flamingo**. Flamingo saves every submission to your WordPress dashboard, so you can always see messages even if email fails. However, **email delivery requires an SMTP service**. Most development hosts do not have a mail server configured. To enable real email sending:
- Install a free SMTP plugin (e.g., WP Mail SMTP)
- Connect it to a free service like Brevo (300 emails/day free)

This is a hosting limitation, not a bug in the template.

### Images
All images are placeholder images from Unsplash, used for demonstration only. Replace them with your own work before publishing.

### Elementor Free Limitations
This template uses **Elementor Free**, which means:
- No Theme Builder (header/footer are controlled by the Hello Elementor theme)
- No Loop Grid (project cards are built manually)
- No native Form widget (Contact Form 7 handles form logic)

These are intentional choices to keep the template 100% free. If you upgrade to Elementor Pro later, you can automate the project grid and design a custom header.

### Flamingo Test Messages
The Flamingo inbox contains a few test messages from the original build. You can safely delete these after installation (Flamingo → Inbound Messages → select all → delete).

---

## Customization Guide

| What to change | Where to change it |
|----------------|-------------------|
| Site title and tagline | Settings → General |
| Logo | Appearance → Customize → Site Identity |
| Colors and fonts | Elementor → Site Settings → Global Colors / Fonts |
| Homepage content | Pages → Home → Edit with Elementor |
| Project cards | Projects → All Projects → Edit each one |
| Contact form fields | Contact → Contact Forms → Edit |
| Social links | Appearance → Menus or footer widget |

---

## License

This project is shared for **learning and personal use**. You may use it as a starting point for your own portfolio. You may not resell it as a commercial theme or template without significant modification and your own licensing.

The tools used (WordPress, Elementor Free, Contact Form 7, Flamingo, Duplicator) are all open-source or free-tier software. Please respect their individual licenses.

---

## Credits

- Design and build: [ScriptaLumen]
- Built with: WordPress, Elementor Free, Hello Elementor theme
- Placeholder images: Unsplash
- Migration: Duplicator plugin

---

## Questions or Issues?

Open an issue in this repository. This template was built as part of a free tutorial series for beginners learning WordPress.
