# Brandie frontend information architecture (read-only report, no code changes)

Source: `src/App.tsx` (lines 240-310), `src/components/v2/NewFloatingNav.tsx`, `src/components/FloatingNavBar.tsx`, `src/features/*`, `src/pages/*`.

## 1) Top-level routes in App.tsx

**Public / auth**
- `/` (LandingOrCockpit: landing when signed out, cockpit when signed in)
- `/auth`, `/reset-password`, `/verify-alias`, `/invite/:token`
- `/c/:slug` (public campaign landing page)
- `/pricing`, `/affiliates` (marketing), `/affiliate/signup`

**Onboarding**
- `/onboarding` (V2Onboarding, wrapped in OnboardingRoute)

**Core loop (signed in)**
- `/cockpit`: home dashboard
- `/blueprint`: weekly plan and approval
- `/post/:dayId`: one day's post
- `/report`: weekly CEO briefing
- `/engine`: autopilot engine
- `/hub`: the current Content hub (V2Hub)
- `/content-hub`: an older V2 content hub (ContentHubV2), still registered

**Brand**
- `/brand` (V2BrandCentre), `/brand/editor` (the legacy Brand Centre editor), `/brands` (brand list and switcher)

**Creation**
- `/studio` (V2Studio), `/history` (V2History gallery)
- `/agent`, `/agent/:threadId`, `/agent/settings` (expert agents and Roundtable)

**Account**
- `/settings`, `/profile`, `/plans`, `/support`

**Partner / affiliate**
- `/partner` (PartnerDashboard), `/affiliate` (AffiliateDashboard)

**Networks (feature-flagged modules)**
- `/creator-network/*` (protected): overview, work, creators, creators/:creatorId, businesses, matches, opportunities, production, sales, evidence, ai-work, learning
- `/private-network/*`: the feed (index), saved, published, earnings, profile, manage

**Admin**
- `/admin`, `/admin/google-connect` (AdminRoute)

**Legacy (still routed)**
- `/legacy`, `/legacy/dashboard`, `/legacy/onboarding`, `/legacy/landing`, `/legacy/brand`, `/legacy/studio`, `/legacy/history`, `/legacy/content`, `/legacy/cockpit`, `/legacy/settings`, `/legacy/plans`, `/legacy/affiliate`, `/legacy/admin`
- `/legacy/library`, `/content` (the legacy ContentHub)

**Redirects:** `/dashboard` goes to `/cockpit` and `/briefing` goes to `/blueprint`. Every `/v2/*` path goes to its unprefixed route. `*` shows NotFound.

## 2) Navigation

Two floating navs are mounted globally in App.tsx.

**NewFloatingNav (the main v2 experience)**
- Primary tabs: **Cockpit** (`/cockpit`), **Content** (`/hub`), **Engine** (`/engine`).
- The "More" menu holds:
  - **Blueprint** ("The week's strategic arc")
  - **Brand** ("Brand centre & style genome")
  - **Report** ("How last week performed")
  - **Settings** ("Delivery, brand & billing")
- It adds two conditional items:
  - **Creator Network**, shown when `useCreatorNetwork()` allows it.
  - **Private Network**, shown when `usePrivateNetwork()` allows it.
- It renders on: /cockpit, /blueprint, /brand, /report, /post/, /settings, /engine, /hub, /content-hub, /history, /plans, /support, /brands, /admin, /affiliate, /partner, /creator-network.
- It has no direct entry for Studio, Agent, Profile, Partner or Affiliate. Users reach those from inside pages or the header.

**FloatingNavBar (legacy)**
- It renders only on `/legacy*` and `/content`.
- Its items are Home (`/legacy/dashboard`), Cockpit (`/legacy/cockpit`), New Design (`/studio`, primary), Content (`/content`) and Brand (`/legacy/brand`).

## 3) Major modules by area

**Brand Centre**
- `src/pages/v2/BrandCentre.tsx` (current) and `src/pages/BrandCentre.tsx` (the legacy editor at /brand/editor)
- `src/pages/Brands.tsx`
- `src/components/brands/`, `src/components/audience/` (JTBD), `BrandSwitcher.tsx`, `LogoDesignerDialog.tsx`

**Content / Blueprint / Calendar**
- `src/pages/v2/Blueprint.tsx`, `DailyPost.tsx`, `Hub.tsx`, `ContentHubV2.tsx`, `Engine.tsx`, `Cockpit.tsx`
- `src/pages/ContentHub.tsx` (legacy)
- Hub tabs in `src/components/v2/hub/`: Campaigns, Funnels, Outbox, Trends and Competitors
- `src/components/content/`: BrandPulse, NextBestAction, CategoryCoverage, CarouselPreview
- `src/components/v2/`: AutopilotStatusBanner, DayOverview, PipelineTelemetry, StageLogsSheet
- `CalendarExport.tsx`

**Design / image generation**
- `src/pages/v2/Studio.tsx` and `History.tsx`
- `src/pages/DesignStudio.tsx` and `DesignHistory.tsx` (legacy)
- `src/components/design/ProductImagePicker.tsx`, `DesignViewer.tsx`, `GenerationLoader.tsx`, `FloatingDesignStatus.tsx`

**Video**
- Components: `VideoGuidedFlow.tsx`, `VideoPreview.tsx`, `VideoProjectViewer.tsx`
- There's no video route. Video is referenced only from the Studio, Blueprint, Cockpit, Settings and Admin pages, which matches the memory note that the video screens were removed pending API keys.

**Creator Network**
- `src/features/creator-network/` holds CreatorNetworkRoutes, 12 pages, api, hooks (`useCreatorNetwork`), services, types and tests.
- The Admin tab is `components/admin/CreatorNetworkAdminTab.tsx`.

**Private Network**
- `src/features/private-network/` holds PrivateNetworkRoutes and the pages Feed, Published, Earnings, Profile and Manage. It also has api.ts, hooks (`usePrivateNetwork`), services and tests.
- The Admin tab is `components/admin/PrivateNetworkAdminTab.tsx`.

**Analytics / learning**
- `src/pages/v2/Report.tsx` and `components/v2/CEOBriefingPreview.tsx`
- `components/admin/AdminTracesTab.tsx` and `RouteAnalytics.tsx`
- Creator Network `Learning.tsx`

**Agents**
- `src/pages/agent/AgentCockpit.tsx` and `AgentSettings.tsx`
- `components/v2/agents/` (AgentChatPanel, RoundtableLivePanel) and `components/v2/AgentChatDock.tsx`

**Partner / affiliate / campaigns**
- `src/pages/PartnerDashboard.tsx` and `components/partner/` (leads, CRM, automations, credits, email campaigns)
- `src/pages/AffiliateDashboard.tsx`, `AffiliateMarketing.tsx`, `AffiliateSignup.tsx` and `components/affiliate/`
- `components/campaign/`: UnifiedCampaigns, CampaignManager, CampaignLanding, CampaignRefRedirect
- `src/pages/v2/CampaignPage.tsx`, `PartnerRefCapture.tsx`

**Onboarding**
- `src/pages/v2/Onboarding.tsx` (current) and `src/pages/Onboarding.tsx` (legacy)
- `components/v2/GuidedTour.tsx`

**Admin**
- `src/pages/Admin.tsx` and `src/pages/admin/GoogleConnect.tsx`
- `src/components/admin/` holds the Partners, Subscriptions, Rewards, Support, Email Aliases, Traces, Creator Network and Private Network tabs.

## Observations
- There are three overlapping content surfaces: `/hub`, `/content-hub` and the legacy `/content`.
- There are two Brand Centre surfaces: `/brand` and `/brand/editor`.
- About 15 legacy routes are still live.
- The main nav doesn't list Studio, Agent, Partner or Affiliate. Video has no route.
