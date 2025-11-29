<!-- d0846dc7-3030-404e-8b64-14b6e748389c 20caba0d-9cfb-44cd-9951-88036edebb99 -->
# Whimsy App - Complete Scaffold Plan

## Phase 1: Project Setup & Configuration

### 1.1 Initialize Expo Project

- Run `npx create-expo-app@latest` with TypeScript template
- Install dependencies: `@react-navigation/native`, `@react-navigation/bottom-tabs`, `react-native-screens`, `react-native-safe-area-context`, `react-native-gesture-handler`, `@supabase/supabase-js`, `expo-secure-store`, `@react-native-async-storage/async-storage`
- Configure `app.json` for Expo Router

### 1.2 Configuration Files

- Create `tsconfig.json` with proper Expo Router paths
- Create `.env` template (gitignored) with Supabase variables
- Create `.gitignore` with `.env` and standard Expo ignores
- Create `constants/config.ts` to read environment variables

## Phase 2: Database Schema & Seed Data

### 2.1 SQL Schema

Create SQL file or document with:

- All table definitions (users, daily_scores, score_streaks, global_suggestions, saved_suggestions, friendships, friend_suggestions, leaderboards, leaderboard_members, notifications)
- All indexes as specified
- All constraints (UNIQUE, CHECK, FOREIGN KEY)

### 2.2 Seed Data

- Create sample `global_suggestions` entries covering all risk buckets (low, medium, high, wild)
- Include diverse activity suggestions for testing

## Phase 3: Core Infrastructure

### 3.1 Supabase Client

- Create `services/supabase.ts` with Supabase client initialization using `expo-secure-store` for session storage
- Configure auth helpers for React Native

### 3.2 Type Definitions

- Create `types/index.ts` with TypeScript interfaces matching database schema:
- `User`, `DailyScore`, `ScoreStreak`, `GlobalSuggestion`, `SavedSuggestion`, `Friendship`, `FriendSuggestion`, `Leaderboard`, `LeaderboardMember`, `Notification`
- Context types: `AuthContextType`, `WhimsyContextType`

### 3.3 Query Service Layer

- Create `services/queries.ts` with all Supabase query functions:
- Auth: `signUpWithEmail`, `signInWithMagicLink`, `signOut`
- Daily Scores: `createOrUpdateTodayScore`, `getUserScoreHistory`, `getUserStreak`, `getTodayScoresForFriends`
- Suggestions: `getAllGlobalSuggestions`, `getRandomSuggestionForScore`, `saveSuggestionForUser`, `getSavedSuggestions`
- Friends: `sendFriendRequest`, `getPendingFriendRequests`, `acceptFriendRequest`, `rejectFriendRequest`, `getFriends`
- Friend Suggestions: `sendFriendSuggestion`, `getIncomingSuggestions`, `acceptFriendSuggestion`, `rejectFriendSuggestion`, `hasSentSuggestionToday`
- Leaderboards: `createLeaderboard`, `getUserLeaderboards`, `inviteToLeaderboard`, `getLeaderboardTodayScores`, `removeLeaderboardMember`
- Notifications: `getNotifications`, `markNotificationRead`, `deleteNotification`
- Helper: `checkLowStreakAndNotify` (3-day sum ≤ 9 logic)

## Phase 4: Context & State Management

### 4.1 Auth Context

- Create `context/AuthContext.tsx`:
- Provider with Supabase auth state
- Auto-create user profile on first login
- `signInWithMagicLink`, `signOut` methods
- Loading and error states

### 4.2 Whimsy Context

- Create `context/WhimsyContext.tsx`:
- Provider managing: todayScore, currentStreak, todaySuggestion, friends, leaderboards, notifications
- Methods: `submitScore`, `fetchTodaysSuggestion`, `sendSuggestionToFriend`, `loadFriends`, `loadNotifications`
- Score → bucket mapping helper (1-3: low, 4-6: medium, 7-8: high, 9-10: wild)
- Streak recalculation on score submit
- Low streak check and notification creation

### 4.3 Custom Hooks

- Create `hooks/useAuth.ts` - wrapper for AuthContext
- Create `hooks/useWhimsy.ts` - wrapper for WhimsyContext

## Phase 5: UI Components

### 5.1 Base Components

- `components/Button.tsx` - reusable button with StyleSheet
- `components/Input.tsx` - text input wrapper
- `components/Loading.tsx` - loading spinner/indicator
- `components/ActivityCard.tsx` - displays suggestion with title, description, category
- `components/TabBar.tsx` - custom bottom tab bar (or use Expo Router tabs)

## Phase 6: Navigation & Routing

### 6.1 Root Layout

- Create `app/_layout.tsx` - root layout with AuthContext and WhimsyContext providers
- Handle initial route logic (redirect to auth if not logged in)

### 6.2 Auth Routes

- Create `app/(auth)/_layout.tsx` - auth group layout
- Create `app/(auth)/login.tsx` - email input, magic link button, error handling
- Create `app/(auth)/check-email.tsx` - confirmation screen

### 6.3 App Routes

- Create `app/(app)/_layout.tsx` - main app layout with bottom tabs (Home, Send, Leaderboards, Friends, Profile)
- Create `app/index.tsx` - initial route handler (redirects based on auth state)

## Phase 7: Screen Implementations

### 7.1 Home Screen

- `app/(app)/home.tsx`:
- Today's score display/input (1-10)
- "Save today's whimsy" button
- Today's suggestion card (from `getRandomSuggestionForScore`)
- Recent incoming suggestions list
- Handle score submission and suggestion fetching

### 7.2 Send Whimsy Screen

- `app/(app)/send-whimsy.tsx`:
- List of accepted friends
- Show "already sent today" status per friend
- Friend selection → show suggestion + optional custom message
- Send button (disabled if already sent today)
- Handle `friend_suggestions` creation and notifications

### 7.3 Leaderboards Screens

- `app/(app)/leaderboards.tsx`:
- List of user's leaderboards
- Create new leaderboard button (name + friend multi-select)
- Navigate to detail on tap
- `app/(app)/leaderboard-detail.tsx`:
- Leaderboard name and members
- Today's scores sorted descending
- Invite member button
- Remove member (if creator)

### 7.4 Friends Screen

- `app/(app)/friends.tsx`:
- Pending requests section (accept/reject)
- Accepted friends list (unfriend option)
- Search input for username/email
- Send friend request functionality
- Display today's score and streak per friend

### 7.5 Profile Screen

- `app/(app)/profile.tsx`:
- Avatar (initial-based)
- Editable username
- Score history (simple list view)
- Notification settings toggle
- Sign out button

## Phase 8: Business Logic Implementation

### 8.1 Score Submission Logic

- Implement upsert in `createOrUpdateTodayScore` with date handling
- Update `score_streaks` table after score submission
- Trigger low streak check after streak update

### 8.2 Streak Health Logic

- Implement 3-day sum calculation (last 3 days including today)
- Create `checkLowStreakAndNotify` function
- Query all accepted friends and create `low_streak` notifications
- Prevent duplicate notifications for same day

### 8.3 Suggestion Mapping

- Centralize score → bucket mapping in helper function
- Implement `getRandomSuggestionForScore` with bucket filtering

### 8.4 Daily Limits

- Implement `hasSentSuggestionToday` check
- Enforce UNIQUE constraint handling in `sendFriendSuggestion`
- Show appropriate UI states for daily limits

## Phase 9: Error Handling & Polish

### 9.1 Error Handling

- Add try-catch blocks in all query functions
- Display user-friendly error messages in UI
- Handle Supabase auth errors gracefully

### 9.2 Loading States

- Add loading indicators for async operations
- Disable buttons during submissions
- Show skeleton states where appropriate

### 9.3 Data Refresh

- Implement pull-to-refresh on key screens
- Auto-refresh on screen focus (optional)
- Consider Supabase Realtime subscriptions for notifications (if straightforward)

## Implementation Order

1. Project setup & config files
2. Database schema SQL + seed data
3. Supabase client & types
4. Query service layer (all functions)
5. Context providers & hooks
6. Base components
7. Navigation structure
8. Screens (auth → home → others)
9. Business logic integration
10. Error handling & polish

## Key Files to Create

- Configuration: `app.json`, `tsconfig.json`, `.env`, `.gitignore`, `package.json`, `constants/config.ts`
- Database: SQL schema file, seed data SQL
- Services: `services/supabase.ts`, `services/queries.ts`
- Types: `types/index.ts`
- Context: `context/AuthContext.tsx`, `context/WhimsyContext.tsx`
- Hooks: `hooks/useAuth.ts`, `hooks/useWhimsy.ts`
- Components: `components/Button.tsx`, `components/Input.tsx`, `components/Loading.tsx`, `components/ActivityCard.tsx`
- Navigation: `app/_layout.tsx`, `app/index.tsx`
- Auth: `app/(auth)/_layout.tsx`, `app/(auth)/login.tsx`, `app/(auth)/check-email.tsx`
- App Screens: `app/(app)/_layout.tsx`, `app/(app)/home.tsx`, `app/(app)/send-whimsy.tsx`, `app/(app)/leaderboards.tsx`, `app/(app)/leaderboard-detail.tsx`, `app/(app)/friends.tsx`, `app/(app)/profile.tsx`

### To-dos

- [ ] Initialize Expo project with TypeScript and install all required dependencies
- [ ] Create configuration files (tsconfig.json, app.json, .env template, .gitignore, constants/config.ts)
- [ ] Create SQL schema file with all tables, indexes, and constraints as specified
- [ ] Create seed data SQL with sample global_suggestions covering all risk buckets
- [ ] Create services/supabase.ts with Supabase client initialization using expo-secure-store
- [ ] Create types/index.ts with all TypeScript interfaces matching database schema and context types
- [ ] Create services/queries.ts with all Supabase query functions (auth, scores, suggestions, friends, leaderboards, notifications)
- [ ] Create context/AuthContext.tsx with Supabase auth state, signInWithMagicLink, signOut, and auto-profile creation
- [ ] Create context/WhimsyContext.tsx with state management for scores, suggestions, friends, leaderboards, and business logic methods
- [ ] Create hooks/useAuth.ts and hooks/useWhimsy.ts as wrappers for contexts
- [ ] Create base UI components (Button, Input, Loading, ActivityCard) using StyleSheet
- [ ] Create app/_layout.tsx (root), app/index.tsx (redirect), and app/(auth)/_layout.tsx with context providers
- [ ] Create app/(auth)/login.tsx and app/(auth)/check-email.tsx with magic link authentication flow
- [ ] Create app/(app)/_layout.tsx with bottom tab navigation (Home, Send, Leaderboards, Friends, Profile)
- [ ] Create app/(app)/home.tsx with score input, today suggestion display, and recent suggestions list
- [ ] Create app/(app)/send-whimsy.tsx with friend list, daily limit checks, and suggestion sending
- [ ] Create app/(app)/leaderboards.tsx and app/(app)/leaderboard-detail.tsx with leaderboard management and today scores display
- [ ] Create app/(app)/friends.tsx with pending requests, friend list, search, and friend management
- [ ] Create app/(app)/profile.tsx with avatar, editable username, score history, and sign out
- [ ] Implement streak calculation, low streak notifications, score-to-bucket mapping, and daily limit enforcement
- [ ] Add error handling, loading states, and user feedback throughout all screens and query functions