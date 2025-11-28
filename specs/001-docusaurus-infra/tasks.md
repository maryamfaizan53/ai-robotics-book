# Tasks for Docusaurus Website Infrastructure

**Feature Branch**: `001-docusaurus-infra` | **Date**: 2025-11-28 | **Plan**: specs/001-docusaurus-infra/plan.md

## Phase 1: Setup - Docusaurus Project Initialization & Core Configuration

**Goal**: Initialize the Docusaurus project, install necessary dependencies, and establish the basic configuration.

### Tasks

- [ ] T001 Initialize a new Docusaurus v3 project with TypeScript in `docusaurus-site/`
- [ ] T002 Install Docusaurus v3, React, and other core dependencies in `docusaurus-site/package.json`
- [ ] T003 Configure `docusaurus.config.ts` for basic site metadata and plugin setup in `docusaurus-site/docusaurus.config.ts`
- [ ] T004 Set up `tsconfig.json` for TypeScript compilation in `docusaurus-site/tsconfig.json`
- [ ] T005 [P] Create initial `src/css/custom.css` for custom styling (placeholder) in `docusaurus-site/src/css/custom.css`

## Phase 2: Foundational - Custom Theme and Authentication Wrapping Setup

**Goal**: Implement the custom 'Physical AI' dark mode theme and set up the client-side authentication wrapper.

### Tasks

- [ ] T006 Implement 'Physical AI' dark mode default theme in `docusaurus-site/src/theme/` (requires Docusaurus theme setup)
- [ ] T007 Integrate Better-Auth client-side library in `docusaurus-site/src/` (e.g., in a root component or context provider)
- [ ] T008 Configure Better-Auth to gracefully handle unauthenticated states without blocking public content in `docusaurus-site/src/` (Better-Auth configuration)

## Phase 3: User Story 1 - Textbook Content Consumption

**Goal**: Enable users to view textbook content with the custom theme and visible personalization/Urdu buttons.
**Independent Test**: Navigate to any documentation page and verify the content display, custom theme, and the presence of personalization/Urdu buttons (even if not yet functional).

### Tasks

- [ ] T009 [US1] Swizzle `DocItem` component to create `docusaurus-site/src/theme/DocItem/index.js`
- [ ] T010 [P] [US1] Create `PersonalizeButton` React component (UI only) in `docusaurus-site/src/components/PersonalizeButton.tsx`
- [ ] T011 [P] [US1] Create `UrduButton` React component (UI only) in `docusaurus-site/src/components/UrduButton.tsx`
- [ ] T012 [US1] Integrate `PersonalizeButton` and `UrduButton` into the swizzled `DocItem` component in `docusaurus-site/src/theme/DocItem/index.js`
- [ ] T013 [US1] Apply custom `Physical AI` dark mode styles to documentation pages in `docusaurus-site/src/css/custom.css` (refine from placeholder)

## Phase 4: Polish & Cross-Cutting Concerns

**Goal**: Ensure overall quality, responsiveness, and address any remaining details.

### Tasks

- [ ] T014 Ensure Docusaurus site is mobile responsive (review CSS and theme adjustments) in `docusaurus-site/src/css/custom.css`
- [ ] T015 Verify successful initialization and running of the Docusaurus project locally
- [ ] T016 Confirm visible integration of 'Personalize' and 'Urdu' buttons on documentation pages
- [ ] T017 Validate Better-Auth client-side wrapping doesn't block public content for unauthenticated users

## Dependencies

- Phase 1 (Setup) -> Phase 2 (Foundational)
- Phase 2 (Foundational) -> Phase 3 (User Story 1)
- Phase 3 (User Story 1) -> Phase 4 (Polish & Cross-Cutting Concerns)

## Parallel Execution Opportunities

**User Story 1**:
- T010 and T011 can be developed in parallel as they are independent UI components.

## Implementation Strategy

The implementation will follow an MVP-first approach, focusing on completing User Story 1 (Textbook Content Consumption) to deliver immediate value. Subsequent features will be built incrementally. Each phase ensures independently testable increments.
