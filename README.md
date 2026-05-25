# ♻️ Plastic Insights

> Upload a photo of any plastic item and get AI-powered recycling guidance based on its type (PET, HDPE, PVC, and more). Open source & free to use.

![License](https://img.shields.io/badge/license-MIT-green)
![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Firebase](https://img.shields.io/badge/Firebase-11-orange)

---

## 🌍 Why This Exists

Millions of tonnes of plastic are thrown away incorrectly every year — not because people don't care, but because plastic recycling is genuinely confusing. PET, HDPE, PVC, LDPE, PP, PS — each type requires a completely different recycling process, and most people have no idea which is which.

**Plastic Insights** solves this. Take a photo of any plastic item, and the AI identifies the plastic type and gives you clear, actionable recycling instructions — instantly.

---

## ✨ Features

- **📸 AI Plastic Identification** — Upload or snap a photo of any plastic item and get the plastic type detected automatically
- **♻️ Recycling Guidance** — Step-by-step recycling instructions tailored to the specific plastic type (PET, HDPE, PVC, LDPE, PP, PS, and others)
- **🗺️ Interactive Global Map** — Visualize plastic pollution levels and river deposition by country
- **🏭 Polluted Rivers Database** — Explore data on specific rivers and their plastic pollution levels
- **🤖 Predictive Analytics** — See how AI optimizes waste collection using real-world sample data
- **🚁 AI Drone Monitoring Simulation** — Visualize AI-powered drones monitoring pollution in waterways
- **📊 Homepage Dashboard** — High-impact stats on global plastic production and ocean pollution

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15, React 18, TypeScript |
| Styling | Tailwind CSS, shadcn/ui, Radix UI |
| AI / Vision | Google Genkit, Gemini |
| Backend | Firebase App Hosting |
| Forms | React Hook Form, Zod |
| Charts | Recharts |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or higher
- npm or yarn
- A Firebase project
- A Google Genkit API key

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Atharvasinha-CSE/Open-Web-Platform-For-Enviromental-Problems-Solutions.git
cd Open-Web-Platform-For-Enviromental-Problems-Solutions
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**

Create a `.env.local` file in the root directory:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
GOOGLE_GENAI_API_KEY=your_genkit_api_key
```

4. **Run the development server**
```bash
npm run dev
```

Open [http://localhost:9002](http://localhost:9002) in your browser.

5. **Run the Genkit AI server** (in a separate terminal)
```bash
npm run genkit:dev
```

---

## 📁 Project Structure

```
├── src/
│   ├── app/              # Next.js app router pages
│   ├── components/       # Reusable UI components
│   │   └── ui/           # shadcn/ui base components
│   ├── ai/               # Genkit AI flows and configuration
│   ├── lib/              # Utility functions
│   └── hooks/            # Custom React hooks
├── public/               # Static assets
├── next.config.ts        # Next.js configuration
├── tailwind.config.ts    # Tailwind CSS configuration
├── components.json       # shadcn/ui configuration
├── tsconfig.json         # TypeScript configuration
└── apphosting.yaml       # Firebase App Hosting configuration
```

---

## 🧠 How the AI Works

1. User uploads or takes a photo of a plastic item
2. The image is passed to Google Gemini via Genkit
3. The model identifies the plastic resin code (1–7) and type
4. Based on the type, tailored recycling instructions are returned
5. Results include local recycling tips, what to avoid, and environmental impact

### Plastic Types Supported

| Code | Type | Common Uses |
|------|------|-------------|
| 1 | PET | Water bottles, food containers |
| 2 | HDPE | Milk jugs, shampoo bottles |
| 3 | PVC | Pipes, flooring |
| 4 | LDPE | Plastic bags, squeezable bottles |
| 5 | PP | Yogurt containers, bottle caps |
| 6 | PS | Styrofoam cups, disposable cutlery |
| 7 | Other | Mixed/other plastics |

---

## 🤝 Contributing

Contributions are very welcome! This is an open-source project built for environmental impact.

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature-name`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some feature'`)
5. Push to the branch (`git push origin feature/your-feature-name`)
6. Open a Pull Request

Please read through open issues before starting work — someone may already be on it!

---

## 🐛 Reporting Issues

Found a bug or have a feature idea? [Open an issue](https://github.com/Atharvasinha-CSE/Open-Web-Platform-For-Enviromental-Problems-Solutions/issues) and include:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Screenshots if relevant

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, and distribute this project. If you build something cool with it, we'd love to hear about it!

---

## 🙏 Acknowledgements

- [Google Genkit](https://firebase.google.com/docs/genkit) for AI tooling
- [shadcn/ui](https://ui.shadcn.com) for beautiful components
- [Recharts](https://recharts.org) for data visualizations
- Everyone contributing to a cleaner planet ♻️

---

<p align="center">Built with 💚 for the planet</p>
