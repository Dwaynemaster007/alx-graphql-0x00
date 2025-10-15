# 🚀 GraphQuest: Exploring and Implementing GraphQL

A comprehensive multi-phase learning journey building proficiency in GraphQL, from writing basic queries to integrating them into a modern, full-stack React application using the Rick and Morty API.

[![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)](https://graphql.org/)
[![Next.js](https://img.shields.io/badge/Next.js-13+-black?style=flat&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Apollo Client](https://img.shields.io/badge/Apollo_Client-3.0+-311C87?style=flat&logo=apollo-graphql)](https://www.apollographql.com/docs/react/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0+-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com/)

---

## 📋 Project Overview

This project is a **progressive learning journey** designed to master GraphQL implementation, from fundamental query construction to building a complete, type-safe React application. Using the popular **Rick and Morty API**, you'll explore GraphQL concepts in a fun and engaging context.

The work is segmented into **four distinct phases** (alx-graphql-0x00 to alx-graphql-0x02), each representing increasing complexity and real-world application architecture.

### 🎯 What You'll Build

A fully-featured **Rick and Morty Explorer** application with:
- 🔍 Precise GraphQL queries for characters and episodes
- 📄 Paginated data fetching and navigation
- ⚛️ Modern Next.js + TypeScript architecture
- 🎨 Beautiful UI with Tailwind CSS
- 🔄 Real-time data synchronization with Apollo Client
- 📱 Responsive design for all devices

---

## 🎓 Learning Objectives

### Level 0: GraphQL Fundamentals (alx-graphql-0x00)
- ✅ Construct precise GraphQL queries to request specific data
- ✅ Use arguments (`id`, `page`) to filter and paginate results
- ✅ Structure queries with only necessary fields (avoid over-fetching)
- ✅ Differentiate between single-item and paginated list queries
- ✅ Understand GraphQL schema and types

### Level 1 & 2: Frontend Integration (alx-graphql-0x01 & 0x02)
- ✅ Set up Next.js with TypeScript, Apollo Client, and Tailwind CSS
- ✅ Configure Apollo Client for GraphQL endpoint connection
- ✅ Use `useQuery` hook for GraphQL operations in React
- ✅ Manage component state for pagination and refetching
- ✅ Structure applications with separation of concerns
- ✅ Implement TypeScript interfaces for type safety

---

## 📁 Project Structure

```
GraphQuest/
├── alx-graphql-0x00/          # Level 0: GraphQL Query Fundamentals
│   ├── character/
│   │   ├── README.md
│   │   ├── character-id-1.graphql
│   │   ├── character-id-1-output.json
│   │   ├── character-id-2.graphql
│   │   ├── character-id-2-output.json
│   │   ├── character-id-3.graphql
│   │   ├── character-id-3-output.json
│   │   ├── character-id-4.graphql
│   │   ├── character-id-4-output.json
│   │   ├── characters-page-1.graphql
│   │   ├── characters-page-1-output.json
│   │   ├── characters-page-2.graphql
│   │   ├── characters-page-2-output.json
│   │   ├── characters-page-3.graphql
│   │   ├── characters-page-3-output.json
│   │   ├── characters-page-4.graphql
│   │   └── characters-page-4-output.json
│   └── episode/
│       ├── README.md
│       ├── episode-page-1.graphql
│       ├── episode-page-1-output.json
│       ├── episode-page-2.graphql
│       ├── episode-page-2-output.json
│       ├── episode-page-3.graphql
│       ├── episode-page-3-output.json
│       ├── episode-page-4.graphql
│       └── episode-page-4-output.json
│
├── alx-graphql-0x01/          # Level 1: Apollo Client Setup
│   └── alx-rick-and-morty-app/
│       ├── graphql/
│       │   ├── apolloClient.ts
│       │   └── queries.ts
│       ├── pages/
│       │   └── _app.tsx
│       └── README.md
│
└── alx-graphql-0x02/          # Level 2: Full Application
    └── alx-rick-and-morty-app/
        ├── components/
        │   └── common/
        │       └── EpisodeCard.tsx
        ├── graphql/
        │   ├── apolloClient.ts
        │   └── queries.ts
        ├── interfaces/
        │   └── index.ts
        ├── pages/
        │   ├── _app.tsx
        │   └── index.tsx
        └── README.md
```

---

## 🛠️ Technologies & Tools

### Core Technologies
- **Next.js** - React framework with SSR and routing
- **TypeScript** - Type-safe JavaScript
- **GraphQL** - Query language for APIs
- **Apollo Client** - State management for GraphQL
- **Tailwind CSS** - Utility-first CSS framework

### API
- **Rick and Morty GraphQL API** - https://rickandmortyapi.com/graphql

### Development Tools
- **Node.js** - JavaScript runtime
- **ESLint** - Code quality and consistency
- **npm** - Package management

---

## 🚀 Installation & Setup

### Prerequisites

- Node.js (v16 or later)
- npm or yarn
- Basic understanding of React and TypeScript

### Step 1: Clone the Repository

```bash
git clone https://github.com/Dwaynemaster007/GraphQuest.git
cd GraphQuest
```

### Step 2: Navigate to Desired Level

**For Level 0 (GraphQL Queries):**
```bash
cd alx-graphql-0x00
# View .graphql files and their outputs
```

**For Level 1 (Apollo Setup):**
```bash
cd alx-graphql-0x01/alx-rick-and-morty-app
```

**For Level 2 (Full Application):**
```bash
cd alx-graphql-0x02/alx-rick-and-morty-app
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📖 Task Breakdown

### Task 0: Query Specific Character by ID 🧑
**Directory:** `alx-graphql-0x00/character/`

Write GraphQL queries to retrieve character information using their ID.

**Query Structure:**
```graphql
query {
  character(id: 1) {
    id
    name
    status
    species
    type
    gender
  }
}
```

**Files:**
- `character-id-1.graphql` through `character-id-4.graphql`
- Corresponding JSON output files

**Learning Focus:**
- Single-item queries
- Using ID arguments
- Field selection

---

### Task 1: Query List of All Characters 📋
**Directory:** `alx-graphql-0x00/character/`

Create queries to retrieve paginated lists of characters.

**Query Structure:**
```graphql
query {
  characters(page: 1) {
    results {
      id
      name
      status
      image
    }
  }
}
```

**Files:**
- `characters-page-1.graphql` through `characters-page-4.graphql`
- Corresponding JSON output files

**Learning Focus:**
- Pagination
- Nested data structures
- List queries

---

### Task 2: Query Specific Episode by ID 📺
**Directory:** `alx-graphql-0x00/episode/`

Write queries to fetch episode details using episode ID.

**Query Structure:**
```graphql
query {
  episode(id: 1) {
    id
    name
    air_date
    episode
  }
}
```

**Files:**
- `episode-page-1.graphql` through `episode-page-4.graphql`
- Corresponding JSON output files

**Learning Focus:**
- Different data types
- Episode pagination
- Query variations

---

### Task 3: Apollo Client Integration ⚛️
**Directory:** `alx-graphql-0x01/alx-rick-and-morty-app/`

Set up Next.js application with Apollo Client.

**Key Files:**

**`graphql/apolloClient.ts`:**
```typescript
import { ApolloClient, InMemoryCache, HttpLink } from "@apollo/client"

const client = new ApolloClient({
  link: new HttpLink({
    uri: "https://rickandmortyapi.com/graphql"
  }),
  cache: new InMemoryCache()
})

export default client;
```

**`graphql/queries.ts`:**
```typescript
import { gql } from "@apollo/client";

export const GET_EPISODES = gql`
  query getEpisodes($page: Int, $filter: FilterEpisode) {
    episodes(page: $page, filter: $filter) {
      info {
        pages
        next
        prev
        count
      }
      results {
        id
        name
        air_date
        episode
      }
    }
  }
`;
```

**Learning Focus:**
- Apollo Client setup
- GraphQL query definitions
- ApolloProvider configuration
- Next.js integration

---

### Task 4: Full Application with UI 🎨
**Directory:** `alx-graphql-0x02/alx-rick-and-morty-app/`

Build complete Rick and Morty episode explorer.

**Key Features:**
- Episode listing with pagination
- Beautiful gradient UI
- Loading and error states
- Responsive design
- TypeScript interfaces

**Component Structure:**

**`interfaces/index.ts`:**
```typescript
interface InfoProps {
  pages: number
  next: number
  prev: number
  count: number
}

export interface EpisodeProps {
  id: number
  name: string
  air_date: string
  episode: string
  info: InfoProps
}

export type EpisodeCardProps = Pick<EpisodeProps, 'id' | 'name' | 'air_date' | 'episode'>
```

**`components/common/EpisodeCard.tsx`:**
- Reusable episode display component
- Hover effects and animations
- Episode badge display

**`pages/index.tsx`:**
- Main application page
- Pagination logic
- Data fetching with useQuery
- Responsive grid layout

**Learning Focus:**
- React hooks (useState, useEffect, useQuery)
- Component architecture
- State management
- Type safety with TypeScript
- Responsive design

---

## 🎨 Key Features

### GraphQL Query Optimization
- Precise field selection (no over-fetching)
- Efficient pagination
- Argument-based filtering

### Apollo Client Benefits
- Automatic caching
- Loading state management
- Error handling
- Query refetching

### TypeScript Integration
- Full type safety
- Interface definitions
- Better IDE support
- Compile-time error checking

### Modern UI/UX
- Gradient backgrounds
- Hover animations
- Responsive grid layout
- Loading indicators
- Smooth transitions

---

## 🌍 Real-World Use Cases

This architecture applies to:

### E-commerce Platforms
- Product catalogs with pagination
- Detailed product queries by ID
- Filter and search functionality

### Content Management Systems
- Blog post listings
- Article details
- Category-based filtering

### Social Media Applications
- User profiles
- Post feeds with pagination
- Comment threads

### Data Dashboards
- Filtered data display
- Real-time updates
- Complex data relationships

---

## 📚 GraphQL Concepts Explained

### What is GraphQL?
A query language for APIs that allows clients to request exactly the data they need, nothing more, nothing less.

### Schema and Types
The Rick and Morty API defines:
- **Character**: Person data with traits
- **Episode**: Show episode information
- **Info**: Pagination metadata

### Arguments
Specify query parameters:
```graphql
character(id: 1)      # Single item
characters(page: 2)   # Paginated list
```

### Pagination Pattern
```graphql
{
  info {
    pages   # Total pages
    next    # Next page number
    prev    # Previous page number
    count   # Total items
  }
  results [...]  # Current page data
}
```

---

## 🧪 Testing Checklist

### Level 0: Query Testing
- [ ] All character ID queries return valid JSON
- [ ] Pagination queries work for all pages
- [ ] Episode queries fetch correct data
- [ ] Output matches expected structure

### Level 1: Apollo Setup
- [ ] Apollo Client connects successfully
- [ ] Queries are properly defined
- [ ] ApolloProvider wraps app correctly
- [ ] No console errors

### Level 2: Application Testing
- [ ] Episodes display on page load
- [ ] Pagination buttons work correctly
- [ ] Loading state shows during fetch
- [ ] Error handling works
- [ ] UI is responsive
- [ ] TypeScript compiles without errors

---

## 🐛 Troubleshooting

### GraphQL Query Issues

```bash
# Test queries directly at:
https://rickandmortyapi.com/graphql
```

### Apollo Client Connection

```typescript
// Check network tab for API calls
// Verify endpoint URL is correct
// Check for CORS issues
```

### TypeScript Errors

```bash
# Rebuild types
npm run type-check

# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Build Issues

```bash
# Clear Next.js cache
rm -rf .next

# Rebuild
npm run build
```

---

## 📚 Learning Resources

- [GraphQL Official Documentation](https://graphql.org/learn/)
- [Apollo Client Docs](https://www.apollographql.com/docs/react/)
- [Rick and Morty API](https://rickandmortyapi.com/documentation/)
- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Guide](https://tailwindcss.com/docs)

---

## 🔮 Future Enhancements

Potential features to expand:

- 🔍 Search functionality for characters
- ⭐ Favorite episodes feature
- 🎭 Character detail pages
- 🔄 Real-time data synchronization
- 📊 Advanced filtering options
- 🌙 Dark mode toggle
- 📱 Mobile app version
- 🎨 Custom themes
- 💾 Local storage for favorites
- 🔐 User authentication

---

## 📄 License

This project is part of the **ALX ProDev Frontend Curriculum**.

© 2025 ALX Africa. All rights reserved.

---

## 🤝 Contributing

This is an educational project. For improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📬 Support & Resources

- 📧 [ALX Support](https://support.alxafrica.com)
- 📚 [ALX Intranet](https://intranet.alxafrica.com)
- 💬 Peer review platform
- 🎓 GraphQL community forums

---

<div align="center">

### 💜 Crafted with GraphQL Mastery by [Dwaynemaster007](https://github.com/Dwaynemaster007) 💜

*Exploring the Multiverse, One Query at a Time* 🚀✨

[![GitHub](https://img.shields.io/badge/GitHub-Dwaynemaster007-181717?style=for-the-badge&logo=github)](https://github.com/Dwaynemaster007)
[![GraphQL](https://img.shields.io/badge/GraphQL-Expert-E10098?style=for-the-badge&logo=graphql&logoColor=white)](https://graphql.org/)

---

**Tags:** `graphql` · `apollo-client` · `nextjs` · `typescript` · `react` · `tailwind-css` · `rick-and-morty` · `pagination` · `api-integration` · `alx-prodev` · `frontend-development`

</div>