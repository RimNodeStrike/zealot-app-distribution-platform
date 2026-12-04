# Zealot App Distribution Platform

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:4E54C8,100:8F94FB&height=220&section=header&text=Zealot%20App%20Distribution%20Platform&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Ship%20Your%20Apps%20To%20Testers%20Without%20The%20App%20Store&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.7.0-8F94FB?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-98.6K-4E54C8?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20docker%20%7C%20self--hosted-00E676?style=flat-square&logo=docker&logoColor=black)

</div>

---

## 🚀 The End Of TestFlight Headaches

Building a mobile app is hard. Distributing it to testers is even harder. Apple's TestFlight is limited, slow, and requires a full review for every build. Google Play's internal testing is clunky. And the third-party alternatives charge expensive monthly fees.

**Zealot App Distribution Platform** is the solution. This is a powerful, open-source, self-hosted alternative to TestFlight, Firebase App Distribution, and Diawi. You can deploy it on your own server in minutes and start distributing builds to your testers instantly.

This repository is designed for indie developers, QA teams, and enterprises. It supports both iOS (IPA) and Android (APK) builds. It includes a beautiful web dashboard for managing your apps, a public upload page for your CI/CD pipeline, and a native mobile app for your testers to install builds with one tap.

---

## 🏗️ The Three Layers Of The Platform

We have structured the platform to be fast, secure, and easy to self-host.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Dashboard** | Manages apps, builds, and testers | React, Tailwind CSS |
| **The API** | Handles uploads and versioning | Ruby on Rails, PostgreSQL |
| **The Client** | A native app for testers to install builds | Flutter, Swift |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **One-Click Upload** | Drag and drop your IPA or APK to distribute |
| **Tester Management** | Invite testers via email or a public link |
| **Build History** | Keep track of every build with changelogs |
| **CI/CD Integration** | Upload directly from GitHub Actions or Jenkins |
| **QR Code Install** | Testers scan a QR code to install instantly |
| **Open Source** | Fully transparent, MIT licensed, and free to self-host |

---

<div align="center">

### 🔗 Ready to distribute your app?

[![Get Platform](https://img.shields.io/badge/🚀_GET_PLATFORM-4E54C8?style=for-the-badge&logoColor=white)](https://share.google/XUPQNJygex9QncEgw)

</div>

---

## ⚙️ Quick Setup

You will need Docker and Docker Compose installed on your server.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/zealot-app-distribution-platform.git

# Step 2: Navigate into the directory
cd zealot-app-distribution-platform

# Step 3: Configure your environment variables
cp .env.example .env
# Add your DATABASE_URL and SECRET_KEY

# Step 4: Launch the platform
docker-compose up -d
```

Once the containers are running, open your browser and navigate to your server's IP address. You will be greeted with the login page. Create an admin account and start uploading your first build.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-8F94FB?style=for-the-badge&logoColor=white)](https://share.google/XUPQNJygex9QncEgw)

</div>

---

## 🧠 Under The Hood: The iOS OTA Installation

How does a tester install an iOS app without the App Store? It uses an **OTA (Over-The-Air) Manifest**.

When you upload an IPA file, the platform generates a special `.plist` file. This file contains the URL to your IPA and the bundle identifier. The tester clicks the install link, which points to `itms-services://?action=download-manifest&url=...`. iOS reads the manifest, downloads the IPA, and installs it.

For this to work, the IPA must be signed with an Enterprise certificate or an Ad Hoc certificate that includes the tester's UDID. Our platform automates this by displaying the tester's UDID and providing a signing guide.

---

## 🛠️ Tech Stack

<div align="center">

![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that app distribution should be open and accessible to every developer. If you have added a new feature, improved the signing flow, or found a bug in the CI/CD integration, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your deployments, ask for help with provisioning profiles, and discuss the latest trends in mobile DevOps.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@zealot-dist.dev.

---

<div align="center">

### ⭐ If this platform simplifies your distribution, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/zealot-app-distribution-platform)

---

### 🚀 Start distributing today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/XUPQNJygex9QncEgw)

<sub>Crafted with precision and ❤️ by the Zealot App Distribution Platform community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:8F94FB,100:4E54C8&height=120&section=footer)

</div>