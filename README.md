# Next.js Feature-Based Architecture

A [Next.js](https://nextjs.org) project with a feature-based architecture for better code organization and scalability.

## 🏗️ Architecture

This project uses a **feature-based architecture** to organize code by business domain, making it easier to maintain, test, and scale.

### Folder Structure

```
src/
├── app/                    # Next.js App Router (routes, layouts, pages)
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── features/               # Business features organized by domain
│   ├── example/           # Example feature
│   │   ├── components/    # Components specific to this feature
│   │   ├── hooks/         # React hooks specific to this feature
│   │   ├── lib/           # Business logic, services, API calls
│   │   ├── store/         # Zustand store specific to this feature
│   │   ├── types/         # TypeScript types specific to this feature
│   │   ├── utils/         # Utilities specific to this feature
│   │   └── index.ts       # Feature entry point
│   └── store/             # Feature-specific global stores (optional)
└── shared/                # Code shared between features
    ├── components/        # Reusable UI components (Shadcn UI)
    ├── hooks/             # Reusable React hooks
    ├── lib/               # Configuration, API clients, etc.
    ├── store/             # Global Zustand stores
    ├── types/             # Shared TypeScript types
    └── utils/             # Shared utility functions
```

### Architecture Principles

#### Features (`src/features/`)
Each feature represents a business domain or complete functionality:
- **Self-contained**: All logic, components, and types related to a feature are in its folder
- **Centralized exports**: Use `index.ts` to export public elements of the feature
- **Examples**: `auth/`, `dashboard/`, `products/`, `users/`, etc.

#### Shared (`src/shared/`)
Code used by multiple features:
- Reusable UI components (Shadcn UI components - buttons, inputs, modals, etc.)
- Generic hooks
- Common utilities (formatting, validation with Zod, etc.)
- Shared configuration
- Global state stores (Zustand stores used across multiple features)

#### App Router (`src/app/`)
Next.js folder for routes and pages:
- Use features from `src/app/` via imports
- Pages orchestrate features, they don't contain business logic

### Usage Examples

**Import from a feature:**
```typescript
import { ExampleComponent } from '@/features/example';
import { ExampleType } from '@/features/example/types';
```

**Import from shared:**
```typescript
import { Button } from '@/shared/components';
import { useDebounce } from '@/shared/hooks';
import { formatDate } from '@/shared/utils';
import { useGlobalStore } from '@/shared/store';
```

**Import from feature store:**
```typescript
import { useFeatureStore } from '@/features/example/store';
```

### Creating a New Feature

1. Create a new folder in `src/features/feature-name/`
2. Create necessary subfolders (`components/`, `hooks/`, `lib/`, `store/`, `types/`, `utils/`)
3. Add an `index.ts` file to export public elements
4. Use the feature in your pages via `@/features/feature-name`

**Note**: The `store/` folder is optional - use it for feature-specific Zustand stores. Use `src/shared/store/` for global state that multiple features need.

### State Management with Zustand

This project uses **Zustand** for state management. The architecture supports two types of stores:

- **Feature stores** (`src/features/[feature]/store/`): Store state specific to a single feature
- **Global stores** (`src/shared/store/`): Store state shared across multiple features

**Example - Feature store:**
```typescript
// src/features/auth/store/auth-store.ts
import { create } from 'zustand';

interface AuthState {
  user: User | null;
  setUser: (user: User) => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
}));
```

**Example - Global store:**
```typescript
// src/shared/store/ui-store.ts
import { create } from 'zustand';

interface UIState {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

export const useUIStore = create<UIState>((set) => ({
  theme: 'light',
  toggleTheme: () => set((state) => ({
    theme: state.theme === 'light' ? 'dark' : 'light'
  })),
}));
```

### Validation with Zod

**Zod** is used for schema validation throughout the application. Use it in:
- API route validation (`src/app/api/`)
- Form validation
- Environment variables
- Type-safe data parsing

**Example:**
```typescript
import { z } from 'zod';

const userSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  age: z.number().min(18),
});

type User = z.infer<typeof userSchema>;
```

### Feature Examples

- `auth/`: Authentication, login, registration
- `dashboard/`: Dashboards, statistics
- `products/`: Product management
- `users/`: User management
- `orders/`: Order management

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm, yarn, pnpm, or bun

### Installation

1. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
```

2. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

3. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `src/app/page.tsx`. The page auto-updates as you edit the file.

### Build for Production

```bash
npm run build
npm start
```

---

## 📚 Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial
- [Next.js GitHub Repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

### Technologies Used

- [Next.js](https://nextjs.org) - React framework
- [React](https://react.dev) - UI library
- [TypeScript](https://www.typescriptlang.org) - Type safety
- [Tailwind CSS](https://tailwindcss.com) - Styling
- [Geist Font](https://vercel.com/font) - Optimized font family
- [Zustand](https://zustand-demo.pmnd.rs) - Lightweight state management
- [Zod](https://zod.dev) - TypeScript-first schema validation
- [Shadcn UI](https://ui.shadcn.com) - Re-usable components built with Radix UI and Tailwind CSS

---

## 🚢 Deployment

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
