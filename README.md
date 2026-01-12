<p align="center">
  <img src="./client/public/favicon.png" alt="Posta Logo" width="120" height="120"/>
</p>

<h1 align="center">Posta</h1>

<p align="center">
  <strong>AI-Powered UGC Ad Creator Platform</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?logo=react" alt="React Version"/>
  <img src="https://img.shields.io/badge/TypeScript-5.6+-3178C6?logo=typescript" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Platform-Web-lightgrey" alt="Platform"/>
  <img src="https://img.shields.io/badge/Vite-7.1-646CFF?logo=vite" alt="Vite"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Video-Generation-green" alt="AI Video"/>
  <img src="https://img.shields.io/badge/Stripe-Payments-635BFF?logo=stripe" alt="Stripe"/>
  <img src="https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase" alt="Firebase"/>
</p>

---

## 📖 Overview

**Posta** is an AI-powered platform that transforms product links into scroll-stopping UGC (User-Generated Content) ad videos in seconds. The platform combines advanced AI video generation, UGC template remixing, and a comprehensive subscription system to help brands scale their creative output.

### 🎯 The Problem

Marketing teams face significant challenges when creating ad content:

- Time-consuming process to create UGC-style videos
- High costs for hiring content creators and video editors
- Difficulty scaling ad creative production for multiple platforms
- Lack of consistent brand voice across ad variations
- Limited ability to quickly iterate and test different ad concepts

### 💡 The Solution

Posta provides:

- **AI Video Generation**: Create UGC-style ad videos from simple text prompts
- **Template Library**: Access 1,000+ AI performer templates for instant remixing
- **Subscription Management**: Credit-based system with free trial and tiered pricing
- **Ad Studio Console**: Comprehensive workspace for generating and managing ad videos
- **Ad Explorer**: Competitive intelligence tool for analyzing similar ads
- **Multi-LLM Support**: Powered by OpenAI, Gemini, Groq, Llama, Claude, and Mistral

---

## 👨‍💻 My Role & Contributions

As the **Lead Frontend Developer**, I was responsible for:

### Core Development

- 🏗️ **Architected** the entire React application with modern patterns
- 📹 **Built** AI video generation console with real-time status updates
- 💳 **Implemented** Stripe subscription flow with tiered pricing
- 🎬 **Created** UGC template library with filter and remix functionality
- 📊 **Developed** responsive landing page with animated sections

### Technical Challenges Solved

- ⚡ **Real-time Updates**: Firebase Firestore listeners for video generation status
- 🔐 **Multi-Firebase**: Dual Firebase project integration (Posta + Rubu)
- 💰 **Credit System**: Subscription-based credit tracking with usage limits
- 🎨 **UI/UX**: Modern, conversion-focused landing page with Framer Motion
- 📱 **Responsive**: Mobile-first design with adaptive console layout

### Backend Integration

- ☁️ **Firebase**: Authentication, Firestore for user/subscription data
- 🤖 **Rubu AI**: Video generation via Rubu backend API
- 💳 **Stripe**: Checkout sessions, subscription management, webhooks
- 📊 **Analytics**: Video usage tracking and credit management

---

## 📊 Impact & Results

<p align="center">
  <table>
    <tr>
      <td align="center">
        <h3>1,000+</h3>
        <p>AI Performers</p>
      </td>
      <td align="center">
        <h3>AI Video</h3>
        <p>Generation</p>
      </td>
      <td align="center">
        <h3>Stripe</h3>
        <p>Subscriptions</p>
      </td>
      <td align="center">
        <h3>Credits</h3>
        <p>System</p>
      </td>
    </tr>
  </table>
</p>

### Key Achievements

- 📈 **Seamless** video generation workflow with real-time status
- ⚡ **Instant** template remixing with AI-powered customization
- 🔄 **Real-time** subscription state via Firebase listeners
- 🎨 **Modern** landing page with 90+ lighthouse score

---

## ✨ Key Features

### 🎬 AI Video Generation

| Feature              | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| **Prompt-to-Video**  | Generate UGC videos from text descriptions                 |
| **Template Remix**   | Customize 1,000+ AI performer templates                    |
| **Video Preview**    | Full-screen preview with metadata and download options     |
| **Status Tracking**  | Real-time generation status (Generating/Completed/Failed)  |
| **Video Library**    | Personal library of all generated videos                   |

### 📺 Ad Studio Console

| Feature               | Description                                               |
| --------------------- | --------------------------------------------------------- |
| **Chat Interface**    | Conversational AI for video generation                    |
| **Template Browser**  | Filter templates by gender, ethnicity, and scene          |
| **Video Management**  | Download, remix, delete, and organize videos              |
| **Mobile Support**    | Responsive design with mobile-specific overlays           |
| **Pricing Overlay**   | Integrated subscription prompts for non-subscribers       |

### 💳 Subscription System

| Feature                 | Description                                            |
| ----------------------- | ------------------------------------------------------ |
| **Free Trial**          | 7-day trial with 12 seconds of free video credits      |
| **Tiered Pricing**      | Standard ($99) and Pro ($499) monthly plans            |
| **Credit System**       | 2 credits = 1 second of video generation               |
| **Usage Tracking**      | Real-time credit consumption and remaining balance     |
| **Stripe Integration**  | Secure checkout with subscription management           |

### 🔍 Competitive Intelligence

| Feature            | Description                                        |
| ------------------ | -------------------------------------------------- |
| **Ad Explorer**    | Analyze competitor ads by entering brand URL       |
| **Similar Ads**    | Discover high-performing ads from similar brands   |
| **View Metrics**   | See engagement metrics and ad performance          |

---

## 🏗️ Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        POSTA ARCHITECTURE                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────────┐       │
│  │                    React Web App                         │       │
│  │        (Vite + TypeScript + Tailwind CSS)                │       │
│  └──────────────────────────┬───────────────────────────────┘       │
│                             │                                       │
│              ┌──────────────┼──────────────┐                        │
│              │              │              │                        │
│  ┌───────────▼───────────┐  │  ┌───────────▼───────────┐            │
│  │   React Context API   │  │  │    Wouter Router      │            │
│  │   (State Management)  │  │  │    (Navigation)       │            │
│  └───────────┬───────────┘  │  └───────────────────────┘            │
│              │              │                                       │
│    ┌─────────┼─────────┬────┴────────┐                              │
│    │         │         │             │                              │
│  ┌─▼──────┐ ┌▼───────┐ ┌▼─────────┐ ┌─▼────────┐                    │
│  │Firebase│ │ Rubu   │ │ Stripe   │ │TanStack  │                    │
│  │  Auth  │ │Backend │ │Functions │ │  Query   │                    │
│  └─┬──────┘ └────────┘ └──────────┘ └──────────┘                    │
│    │                                                                │
│  ┌─┴────────────────────────────────────────┐                       │
│  │ Posta Firebase:                          │                       │
│  │ • Firebase Auth (Email, Google)          │                       │
│  │ • Firestore (Users, Subscriptions)       │                       │
│  │ • Video Templates                        │                       │
│  └──────────────────────────────────────────┘                       │
│                                                                     │
│  ┌──────────────────────────────────────────┐                       │
│  │ Rubu Firebase:                           │                       │
│  │ • sora_videos Collection                 │                       │
│  │ • Video Generation Status                │                       │
│  │ • AI Chat Integration                    │                       │
│  └──────────────────────────────────────────┘                       │
│                                                                     │
│  ┌──────────────────────────────────────────┐                       │
│  │ Stripe Functions (Cloud Run):            │                       │
│  │ • Checkout Session Creation              │                       │
│  │ • Video Usage Tracking                   │                       │
│  │ • Subscription Webhooks                  │                       │
│  └──────────────────────────────────────────┘                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Project Structure

```
posta/
├── client/
│   ├── index.html              # Entry HTML with meta tags
│   ├── public/
│   │   ├── favicon.png         # App favicon
│   │   └── opengraph.jpg       # Social sharing image
│   │
│   └── src/
│       ├── App.tsx             # Main app with routing
│       ├── main.tsx            # Entry point
│       ├── index.css           # Global styles with Tailwind
│       │
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Navbar.tsx           # Navigation bar
│       │   │   ├── Footer.tsx           # Site footer
│       │   │   └── ProtectedRoute.tsx   # Auth guard
│       │   │
│       │   ├── sections/
│       │   │   ├── Hero.tsx             # Hero with AI input
│       │   │   ├── HowItWorks.tsx       # 3-step process
│       │   │   ├── VideoCarousel.tsx    # Video examples
│       │   │   ├── Showcase.tsx         # Feature showcase
│       │   │   ├── WhyPosta.tsx         # Value propositions
│       │   │   ├── FeatureBlocks.tsx    # Feature grid
│       │   │   ├── Pricing.tsx          # Subscription tiers
│       │   │   └── CtaBanner.tsx        # Call-to-action
│       │   │
│       │   ├── subscription/
│       │   │   ├── PricingCompact.tsx       # Inline pricing
│       │   │   ├── SubscriptionPrompt.tsx   # Upgrade prompts
│       │   │   ├── SubscriptionStatus.tsx   # Status display
│       │   │   └── TrialExhaustedModal.tsx  # Trial end modal
│       │   │
│       │   └── ui/                      # 56 Radix-based components
│       │       ├── button.tsx
│       │       ├── dialog.tsx
│       │       ├── input.tsx
│       │       ├── tabs.tsx
│       │       └── ...
│       │
│       ├── context/
│       │   ├── AuthContext.tsx         # Firebase auth state
│       │   └── SubscriptionContext.tsx # Subscription management
│       │
│       ├── hooks/
│       │   ├── use-mobile.tsx          # Mobile detection
│       │   └── use-toast.ts            # Toast notifications
│       │
│       ├── lib/
│       │   ├── firebase.ts             # Dual Firebase config
│       │   ├── queryClient.ts          # TanStack Query setup
│       │   ├── pendingMessage.ts       # Message persistence
│       │   ├── errorUtils.ts           # Error handling
│       │   └── utils.ts                # Utility functions
│       │
│       └── pages/
│           ├── Home.tsx                # Landing page
│           ├── Auth.tsx                # Authentication
│           ├── Console.tsx             # Main ad studio (1900+ lines)
│           ├── Settings.tsx            # User settings
│           ├── Subscribe.tsx           # Subscription page
│           ├── AdExplorer.tsx          # Competitive analysis
│           ├── PromptDirectory.tsx     # Prompt templates
│           ├── Documentation.tsx       # Help docs
│           ├── ContactSales.tsx        # Enterprise contact
│           └── console/
│               ├── Campaigns.tsx       # Campaign management
│               ├── Reports.tsx         # Analytics reports
│               └── Library.tsx         # Video library
│
├── vite.config.ts              # Vite configuration
├── drizzle.config.ts           # Database config (PostgreSQL)
├── components.json             # shadcn/ui config
├── tsconfig.json               # TypeScript config
├── postcss.config.js           # PostCSS config
└── package.json                # Dependencies
```

### Authentication Flow

```
┌──────────────────────────────────────────────────────────────┐
│                   Authentication Flow                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────┐  ┌────────────┐                              │
│  │   Email    │  │  Google    │                              │
│  │  Sign Up   │  │  OAuth     │                              │
│  └─────┬──────┘  └─────┬──────┘                              │
│        │               │                                     │
│        └───────┬───────┘                                     │
│                │                                             │
│        ┌───────▼───────┐                                     │
│        │  Firebase     │                                     │
│        │  Auth         │                                     │
│        └───────┬───────┘                                     │
│                │                                             │
│        ┌───────▼───────┐                                     │
│        │  Create User  │                                     │
│        │  Document     │                                     │
│        │  (Firestore)  │                                     │
│        └───────┬───────┘                                     │
│                │                                             │
│        ┌───────▼───────┐                                     │
│        │  Initialize   │                                     │
│        │  Subscription │                                     │
│        └───────────────┘                                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 🧩 Technical Challenges & Solutions

### 1. Dual Firebase Project Integration

**Challenge**: Video data lives in Rubu Firebase while user data is in Posta Firebase.

**Solution**: Implemented dual Firebase initialization:

```typescript
// Posta Firebase (auth and user data)
const postaApp = initializeApp(postaFirebaseConfig, 'posta');
export const db = getFirestore(postaApp);
export const auth = getAuth(postaApp);

// Rubu Firebase (video data)
const rubuApp = initializeApp(rubuFirebaseConfig, 'rubu');
export const rubuDb = getFirestore(rubuApp);
```

**Result**: Seamless data access across both Firebase projects with proper separation.

### 2. Real-Time Video Status Updates

**Challenge**: Keep UI in sync with video generation status from external service.

**Solution**: Firebase snapshot listeners with optimistic updates:

```typescript
// Listen for video status changes
const unsubscribe = onSnapshot(videosQuery, (snapshot) => {
  for (const change of snapshot.docChanges()) {
    if (change.doc.data().status === 'SUCCESS') {
      trackVideoUsage(videoId, rubuVideoId, userId);
      fetchVideos(); // Refresh video list
    }
  }
});
```

**Result**: Real-time UI updates as videos complete generation.

### 3. Credit-Based Subscription System

**Challenge**: Track video usage and enforce credit limits across tiers.

**Solution**: Server-side credit tracking with client-side validation:

```typescript
interface SubscriptionData {
  tier: 'tier1' | 'tier2' | null;
  status: 'trialing' | 'active' | 'past_due' | 'canceled';
  secondsUsed: number;    // Credits consumed
  secondsLimit: number;   // Credit allowance
  trialVideoUsed: boolean;
}

const canGenerateVideo = (): boolean => {
  if (!subscription) return false;
  const { blocked } = isGenerationBlocked();
  return !blocked;
};
```

**Result**: Accurate credit tracking with graceful degradation for exceeded quotas.

### 4. Responsive Console Layout

**Challenge**: Complex video studio needs to work on mobile and desktop.

**Solution**: Adaptive layout with mobile-specific overlays:

- Desktop: Fixed sidebar + resizable panels
- Mobile: Full-screen overlays for sidebar and video grid
- Touch-friendly video controls and template selection

**Result**: Consistent experience across all device sizes.

---

## 🛠️ Tech Stack

### Frontend

| Technology       | Purpose                               |
| ---------------- | ------------------------------------- |
| React 19.2       | UI framework with latest features     |
| TypeScript 5.6+  | Type-safe development                 |
| Vite 7.1         | Build tool and dev server             |
| Tailwind CSS 4.x | Utility-first styling                 |
| Wouter           | Lightweight client-side routing       |
| TanStack Query   | Server state management               |

### UI Components

| Technology       | Purpose                       |
| ---------------- | ----------------------------- |
| Radix UI         | Accessible component primitives |
| Framer Motion    | Animation library             |
| Lucide React     | Icon library                  |
| shadcn/ui        | Pre-built component system    |
| Recharts         | Data visualization            |

### Backend & Database

| Technology         | Purpose                        |
| ------------------ | ------------------------------ |
| Firebase Auth      | Authentication (Email, Google) |
| Firebase Firestore | Real-time NoSQL database       |
| Neon PostgreSQL    | Relational database (Drizzle)  |
| Express.js         | Backend API server             |

### Payments & Subscriptions

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| Stripe           | Payment processing                |
| Stripe Checkout  | Hosted payment pages              |
| Webhooks         | Subscription lifecycle events     |

### AI Integration

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| Rubu AI Backend  | Video generation API              |
| OpenAI           | LLM for chat responses            |
| Multiple LLMs    | Gemini, Groq, Claude, Mistral     |

### Development Tools

| Technology          | Purpose                |
| ------------------- | ---------------------- |
| ESLint              | Code linting           |
| PostCSS             | CSS processing         |
| Drizzle ORM         | Type-safe database     |
| tsx                 | TypeScript execution   |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Firebase project
- Stripe account
- Rubu API access

### Installation

```bash
# 1. Clone the repository
git clone <repository-url>
cd posta

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# 4. Run development server
npm run dev
```

### Environment Variables

```env
# Firebase (Posta)
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

# Firebase (Rubu - for video data)
VITE_RUBU_FIREBASE_API_KEY=your_rubu_api_key
VITE_RUBU_FIREBASE_PROJECT_ID=your_rubu_project_id

# Stripe
VITE_STRIPE_FUNCTION_BASE_URL=https://your-functions.run.app
VITE_STRIPE_TIER1_PRICE_ID_TEST=price_xxx
VITE_STRIPE_TIER2_PRICE_ID_TEST=price_xxx

# Environment
VITE_ENV=dev
```

### Build Commands

```bash
# Development
npm run dev

# Production Build
npm run build

# Start Production Server
npm run start

# Type Check
npm run check

# Database Push
npm run db:push
```

---

## 🔐 Security & Best Practices

- ✅ **Environment Variables**: Sensitive keys managed via `.env` files
- ✅ **Firebase Security Rules**: Granular access control on Firestore
- ✅ **Server-Side Validation**: Credit tracking verified on backend
- ✅ **Protected Routes**: Auth guards on sensitive pages
- ✅ **Stripe Webhooks**: Secure subscription lifecycle handling

---

## 🎨 UI/UX Features

| Feature             | Description                              |
| ------------------- | ---------------------------------------- |
| **Modern Design**   | Clean, conversion-focused interface      |
| **Animated Hero**   | Framer Motion powered landing page       |
| **Video Preview**   | Full-screen video player with metadata   |
| **Template Filters**| Filter by gender, ethnicity, scene       |
| **Mobile Console**  | Touch-friendly overlay navigation        |

---

## 📱 Responsive Design

- **Desktop**: Full sidebar navigation with resizable panels
- **Tablet**: Collapsible sidebar with adapted layouts
- **Mobile**: Full-screen overlays and touch-optimized controls

---

## 🔮 Future Roadmap

- [ ] Advanced video editing tools
- [ ] Team collaboration features
- [ ] Campaign management dashboard
- [ ] Analytics and reporting
- [ ] API access for enterprise
- [ ] White-label export options
- [ ] Additional AI model integrations

---

## 📬 Contact

**Muhammad Talha**

- 📧 Email: m.talhaarshad98@gmail.com
- 💼 LinkedIn: [linkedin.com/in/tvlhv](https://linkedin.com/in/tvlhv)
- 🐙 GitHub: [github.com/mtalha101](https://github.com/mtalha101)

---

<p align="center">
  <sub>Built with ❤️ using React + Vite + Tailwind CSS</sub>
</p>
