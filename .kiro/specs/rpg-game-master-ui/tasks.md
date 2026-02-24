# Implementation Plan: RPG Game Master UI

## Overview

Incrementally build a Vue 3 + TypeScript SPA with two views (character creation and game session), Pinia state management, Vue Router with navigation guards, a message parser for raw conversation history, an API composable for backend communication, a D&D tabletop visual theme with CSS custom properties, and a DiceDisplay component with SVG support and CSS fallbacks. Each task builds on the previous, ending with full wiring and integration.

## Tasks

- [x] 1. Scaffold project structure, data models, and shared types
  - [x] 1.1 Create TypeScript interfaces for all data models
    - Define `CharacterForm`, `ValidationErrors` in `src/types.ts`
    - Define raw API types: `TextContent`, `ToolUseContent`, `ToolResultContent`, `ContentBlock`, `RawMessage`
    - Define display types: `DiceRoll` (with `dice_type`, `result` as string, `reason`), `StoryOutput` (with `response`, `actions_suggestions`, `destails`, `dice_rolls`), `ParsedMessage`
    - Define `CharacterStats`, `InquiryRequest` (with `question` field), `InquiryResponse` (with nested `response: StoryOutput` wrapper)
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 5.2, 5.4, 5.5_
  - [x] 1.2 Create the Pinia store (useGameStore) with state, actions, and getter
    - Implement `GameStoreState` with `serverUrl`, `characterName`, `isInitialized`
    - Implement `setConnection` and `reset` actions
    - _Requirements: 8.3_
  - [x] 1.3 Write property test for state persistence across route transitions
    - **Property 11: State persistence across route transitions**
    - **Validates: Requirements 8.3**

- [x] 2. Implement D&D tabletop visual theme
  - [x] 2.1 Create CSS custom properties and base theme styles
    - Create `src/assets/theme.css` with all CSS custom properties on `:root` (colors, fonts, borders, textures, shadows)
    - Define the warm color palette: browns, golds, deep reds, parchment yellows
    - Define font stacks: `--font-heading` (MedievalSharp, Cinzel, serif), `--font-body` (Crimson Text, Georgia, serif), `--font-ui` (Lora, serif)
    - Define border, shadow, and texture variables
    - Import Google Fonts (MedievalSharp, Cinzel, Crimson Text, Lora) in `index.html` or via CSS `@import`
    - _Requirements: 9.1, 9.2, 9.3_
  - [x] 2.2 Create base layout styles and fallback handling
    - Style the app shell with dark wood background
    - Ensure all theme assets (textures, fonts) have CSS fallbacks (solid colors, serif fonts)
    - Create reusable CSS classes for parchment panels, wood borders, gold accents
    - _Requirements: 9.4, 9.7, 9.8_
  - [x] 2.3 Create placeholder dice SVG directory and fallback assets
    - Create `public/dice/` directory with a README noting that SVG files (d4.svg, d6.svg, d8.svg, d10.svg, d12.svg, d20.svg, d100.svg) should be placed here
    - Create `public/textures/` directory for theme texture images
    - _Requirements: 10.1, 10.4_

- [x] 3. Implement form validation, message parser, and API composable
  - [x] 3.1 Implement `validateForm` function
    - Create `src/utils/validation.ts` with `validateForm(form: CharacterForm): ValidationErrors`
    - Return error messages for empty required fields; validate URL starts with `http://` or `https://`
    - _Requirements: 2.1, 2.2, 2.3_
  - [x] 3.2 Write property test for form validation
    - **Property 1: Form validation rejects incomplete forms and accepts complete forms**
    - **Validates: Requirements 2.1, 2.2**
  - [x] 3.3 Write property test for URL format validation
    - **Property 2: URL format validation**
    - **Validates: Requirements 2.3**
  - [x] 3.4 Implement `parseMessages` utility function
    - Create `src/utils/messageParser.ts` with `parseMessages(rawMessages: RawMessage[]): ParsedMessage[]`
    - Iterate through RawMessage array; for user messages, extract plain text from `TextContent` blocks
    - For assistant messages, find `ToolUseContent` blocks where `toolUse.name === "StoryOutput"` and extract `toolUse.input` as `StoryOutput`
    - Filter out intermediate tool calls (non-StoryOutput toolUse like `a2a_list_discovered_agents`, `a2a_send_message`, `roll_dice`)
    - Return only ParsedMessages that have either player text or a StoryOutput
    - Preserve chronological order
    - _Requirements: 5.2, 5.3_
  - [x] 3.5 Write property test for message parsing
    - **Property 5: Message parsing extracts displayable messages from raw conversation history**
    - **Validates: Requirements 5.2, 5.3**
  - [x] 3.6 Implement `useGameApi` composable
    - Create `src/composables/useGameApi.ts` with `sendInquiry`, `fetchUser`, `fetchMessages`
    - `sendInquiry(question: string)`: POST to `/inquire` with `{"question": "..."}` body; unwrap nested `InquiryResponse.response` to return `StoryOutput`
    - `fetchUser(userName: string)`: GET to `/user/{userName}`, return `CharacterStats`
    - `fetchMessages()`: GET to `/messages`, receive `RawMessage[]`, run `parseMessages`, return `ParsedMessage[]`
    - Each method handles loading state and error propagation
    - _Requirements: 3.1, 4.1, 5.1, 5.2, 6.2, 7.2_
  - [x] 3.7 Implement inquiry prompt formatting utility
    - Create a function that formats the initialization prompt from CharacterForm fields and wraps it in `{"question": "..."}` format
    - _Requirements: 3.1_
  - [x] 3.8 Write property test for inquiry prompt formatting
    - **Property 3: Inquiry prompt formatting**
    - **Validates: Requirements 3.1**

- [x] 4. Checkpoint
  - Ensure all tests pass, ask the user if questions arise.

- [x] 5. Implement Vue Router with navigation guard
  - [x] 5.1 Set up Vue Router with `/` and `/game` routes
    - Configure routes mapping to New_Game_View and Game_View components
    - Add a `beforeEach` navigation guard that redirects `/game` to `/` when `isInitialized` is false
    - _Requirements: 8.1, 8.2_
  - [x] 5.2 Write property test for unauthenticated route guard
    - **Property 10: Unauthenticated route guard**
    - **Validates: Requirements 8.2**

- [x] 6. Build New_Game_View (character creation form)
  - [x] 6.1 Create the New_Game_View component with form fields and Start button
    - Render text input for name, dropdowns for gender/race/class, text input for server URL, and a Start button
    - Populate dropdowns with the specified D&D options from requirements
    - Apply D&D theme styles: parchment form card, gold-bordered inputs, medieval heading font
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 9.1_
  - [x] 6.2 Wire form validation and submission logic
    - On Start click: run `validateForm`, display inline errors if invalid, prevent submission
    - On valid submit: format the inquiry prompt, call `sendInquiry` with the question text, show loading state, disable Start button
    - On success: call `setConnection` on the store, navigate to `/game`
    - On failure: display error message, re-enable Start button
    - _Requirements: 2.1, 2.2, 2.3, 3.1, 3.2, 3.3, 3.4_
  - [x] 6.3 Write unit tests for New_Game_View
    - Test form renders all fields and Start button
    - Test dropdown options match specified enumerations
    - Test validation messages appear for empty fields
    - Test loading state disables Start button
    - Test error response displays error message
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 3.3, 3.4_

- [x] 7. Build Game_View sub-components
  - [x] 7.1 Create CharacterStatsPanel component
    - Accept `stats`, `loading`, `error` props
    - Display character name, race, class, gender, level, HP
    - Style as a D&D character sheet: parchment background, decorative gold borders, section headers in medieval font
    - Show fallback message when stats are unavailable
    - _Requirements: 4.2, 4.3, 9.5_
  - [x] 7.2 Write property test for character stats rendering
    - **Property 4: Character stats rendering**
    - **Validates: Requirements 4.2**
  - [x] 7.3 Create MessageList component
    - Accept `messages: ParsedMessage[]`, `loading`, `error` props
    - Style the message area as a scroll/parchment surface
    - For user messages: display the player's action text
    - For assistant messages: display the `response` field from StoryOutput as primary narrative content
    - Render DiceDisplay component for each dice_roll entry when present in StoryOutput
    - Show fallback message when history fails to load
    - _Requirements: 5.4, 5.5, 5.7, 9.4_
  - [x] 7.4 Write property test for message content rendering
    - **Property 6: Message narrative content fully rendered**
    - **Validates: Requirements 5.4**
  - [x] 7.5 Create DiceDisplay component
    - Accept `diceType: string`, `result: string`, `reason: string` props
    - Attempt to load SVG from `public/dice/{diceType}.svg` using an `<img>` tag
    - Overlay the `result` number centered on the dice image using absolute positioning
    - Show `reason` as a tooltip via `title` attribute
    - On SVG load error: render a CSS fallback shape (styled hexagon/circle) with dice_type label and result number
    - Style with D&D theme: warm glow shadow, heading font for result number
    - _Requirements: 5.5, 5.6, 10.1, 10.2, 10.3, 10.4, 10.5_
  - [x] 7.6 Write property test for dice roll visual display
    - **Property 12: Dice roll visual display**
    - **Validates: Requirements 5.5, 10.1, 10.2, 10.3**
  - [x] 7.7 Create ActionSuggestions component
    - Accept `suggestions` (from StoryOutput's `actions_suggestions`) and `disabled` props, emit `select` event
    - Render each suggestion as a prominent clickable button styled as carved stone/wooden tablet
    - Apply D&D theme hover/active effects
    - Visually distinguish from the free-text input area
    - Disable when a request is in progress
    - _Requirements: 6.1, 6.4, 9.6_
  - [x] 7.8 Write property test for action suggestions rendering
    - **Property 7: Action suggestions rendered as prominent clickable elements**
    - **Validates: Requirements 6.1**
  - [x] 7.9 Create PlayerInput component
    - Accept `disabled` prop, emit `submit` event with message text
    - Text input with submit button, styled with parchment-tinted input and gold border on focus
    - Disabled during requests
    - _Requirements: 7.1_

- [x] 8. Checkpoint
  - Ensure all tests pass, ask the user if questions arise.

- [x] 9. Assemble Game_View and wire all interactions
  - [x] 9.1 Create Game_View component and integrate sub-components
    - On mount: fetch character stats via `fetchUser` and parsed message history via `fetchMessages` (which internally parses RawMessage[] into ParsedMessage[])
    - Pass fetched data and loading/error states to CharacterStatsPanel and MessageList
    - Pass latest `actions_suggestions` from the most recent StoryOutput to ActionSuggestions
    - Wire ActionSuggestions `select` to `sendInquiry` (sends `{"question": "<action text>"}`)
    - Wire PlayerInput `submit` to `sendInquiry` (sends `{"question": "<custom text>"}`)
    - On successful response: unwrap InquiryResponse, create ParsedMessage from StoryOutput, append to message list
    - Manage loading state: disable input and action suggestions while request is in progress
    - On error: display error message, re-enable controls
    - Apply two-column D&D themed layout: character sheet panel (left), story/interaction area (right)
    - _Requirements: 4.1, 4.2, 4.3, 5.1, 5.2, 6.2, 6.3, 7.2, 7.3, 7.4, 7.5_
  - [x] 9.2 Write property test for submitted text matching POST body
    - **Property 8: Submitted text matches POST body with question field**
    - **Validates: Requirements 6.2, 7.2**
  - [x] 9.3 Write property test for successful response appending to message list
    - **Property 9: Successful response appends to message list**
    - **Validates: Requirements 6.3, 7.3**

- [x] 10. Wire App entry point and finalize routing
  - [x] 10.1 Update App.vue and main.ts to register router, Pinia, and render RouterView
    - Import and apply the D&D theme CSS globally
    - Ensure the app bootstraps with Pinia store, Vue Router, and root component
    - _Requirements: 8.1, 8.3, 9.1_
  - [x] 10.2 Write integration tests for full navigation flow
    - Test character creation → navigation to /game
    - Test redirect from /game to / when not initialized
    - _Requirements: 3.2, 8.1, 8.2_
  - [x] 10.3 Write unit tests for D&D theme and DiceDisplay edge cases
    - Test CSS custom properties are defined on :root (Req 9.1)
    - Test DiceDisplay renders CSS fallback when SVG is missing (Req 10.4)
    - Test theme falls back gracefully when textures are unavailable (Req 9.8)
    - _Requirements: 9.1, 9.8, 10.4_

- [x] 11. Final checkpoint
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- The `parseMessages` utility (task 3.4) is a critical new component that bridges the raw API format and the display layer
- All API field names use snake_case to match the Python backend (e.g. `actions_suggestions`, `destails`, `dice_type`)
- The `destails` field name is an intentional match for a backend typo — do not "fix" it to `details`
- The D&D theme (task 2) should be implemented early so all subsequent components can use the theme CSS custom properties
- Dice SVG files are expected in `public/dice/` but may not exist yet — the DiceDisplay component (task 7.5) must handle missing SVGs gracefully with CSS fallbacks
- Image asset prompts are provided in the design document for the user to generate textures and dice SVGs externally
