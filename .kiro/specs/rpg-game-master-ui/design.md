# Design Document: RPG Game Master UI

## Overview

This design describes a Vue.js single-page application that serves as an AI-powered D&D Game Master interface. The application has two views: a character creation form (New_Game_View) and a game session screen (Game_View). The frontend communicates with an external backend REST API that handles game logic and AI story generation.

The entire interface is themed to evoke a Dungeons & Dragons tabletop experience — parchment textures, medieval fonts, dark wood borders, and warm candlelight colors — using CSS custom properties for easy customization. Dice rolls are displayed with SVG dice images (with CSS fallbacks), and action suggestions are rendered as prominent themed buttons.

The application uses Vue Router for client-side routing, reactive state management for sharing data between views, and Axios (or fetch) for HTTP communication with the backend.

### Key Design Decisions

- **Vue 3 Composition API**: Chosen for better TypeScript support, composable logic reuse, and cleaner state management.
- **Vue Router**: Standard client-side routing with navigation guards to enforce character creation before game access.
- **Pinia**: Lightweight state store to persist server URL and character name across route transitions.
- **Axios**: HTTP client for REST API communication with built-in error handling and interceptors.
- **CSS Custom Properties for Theming**: All theme values (colors, fonts, borders, textures) are defined as CSS custom properties on `:root`, making the D&D theme easy to adjust or override.
- **SVG Dice with CSS Fallback**: Dice rolls render SVG images from `public/dice/` when available, with a pure CSS fallback shape so the UI works before assets are provided.

## Architecture

```mermaid
graph TD
    subgraph "Vue.js SPA"
        Router[Vue Router]
        Store[Pinia Store]
        Theme[D&D Theme CSS Variables]
        Router --> NGV[New_Game_View]
        Router --> GV[Game_View]
        NGV --> Store
        GV --> Store
        GV --> CharPanel[CharacterStatsPanel]
        GV --> MsgList[MessageList]
        MsgList --> DiceDisp[DiceDisplay]
        GV --> ActionBar[ActionSuggestions]
        GV --> InputBar[PlayerInput]
    end

    subgraph "Static Assets"
        DiceSVGs["public/dice/*.svg"]
        Textures["public/textures/*"]
    end

    subgraph "Backend REST API"
        Inquire[POST /inquire]
        User[GET /user/:user_name]
        Messages[GET /messages]
    end

    DiceDisp --> DiceSVGs
    Theme --> Textures
    NGV -->|POST /inquire| Inquire
    GV -->|GET /user/:name| User
    GV -->|GET /messages| Messages
    GV -->|POST /inquire| Inquire
```

### Routing Structure

| Route | View | Description |
|-------|------|-------------|
| `/` | New_Game_View | Character creation form |
| `/game` | Game_View | Main gameplay screen |

A navigation guard on `/game` checks if character creation is complete (server URL and character name exist in the store). If not, it redirects to `/`.

## Components and Interfaces

### Views

#### New_Game_View
- Renders the character creation form with fields: name (text), gender (select), race (select), class (select), server URL (text).
- Validates all fields on submit. Displays inline validation messages for empty fields and invalid URL format.
- On valid submit: formats the inquiry prompt, wraps it in `{"question": "..."}`, calls `sendInquiry`, shows loading state, disables the Start button.
- On success: stores server URL and character name in Pinia, navigates to `/game`.
- On failure: displays error message on the form.

#### Game_View
- On mount: fetches character stats from `GET /user/{user_name}` and raw conversation history from `GET /messages` (parsed via `parseMessages` into `ParsedMessage[]`).
- Renders four sub-components: CharacterStatsPanel, MessageList, ActionSuggestions, PlayerInput.
- Manages loading/error states for all API calls.

### Components

#### CharacterStatsPanel
- **Props**: `stats: CharacterStats | null`, `loading: boolean`, `error: string | null`
- Displays character information (name, race, class, gender, level, HP, etc.) in a side panel styled to resemble an actual D&D character sheet (parchment background, decorative borders, section dividers).
- Shows fallback message when stats are unavailable.

#### MessageList
- **Props**: `messages: ParsedMessage[]`, `loading: boolean`, `error: string | null`
- Renders messages in chronological order as a discussion-style list on a parchment/scroll-styled background.
- For user messages: displays the player's action text.
- For assistant messages: displays the `response` field from StoryOutput as primary narrative content.
- If a StoryOutput contains dice_rolls, renders a DiceDisplay component for each DiceRoll.

#### DiceDisplay
- **Props**: `diceType: string`, `result: string`, `reason: string`
- Renders a single dice roll visually:
  1. Attempts to load the SVG image from `public/dice/{diceType}.svg` (e.g. `d20.svg`).
  2. Overlays the `result` number centered on the dice image using absolute positioning.
  3. Shows the `reason` as a tooltip on mouse hover (via `title` attribute or a custom tooltip).
  4. If the SVG fails to load (404 or missing), renders a CSS fallback: a styled shape (hexagon/circle) with the `dice_type` label and `result` number.
- Styled consistently with the D&D theme (warm colors, slight shadow/glow).

#### ActionSuggestions
- **Props**: `suggestions: string[]`, `disabled: boolean`
- **Emits**: `select(action: string)`
- Renders action suggestions (from StoryOutput's `actions_suggestions`) as prominent clickable buttons styled to look like carved stone or wooden tablets.
- Each button has hover/active effects consistent with the D&D theme.
- Visually separated from the free-text input area.
- Disabled while a request is in progress.

#### PlayerInput
- **Props**: `disabled: boolean`
- **Emits**: `submit(message: string)`
- Text input field with submit button.
- Disabled while a request is in progress.

### Composables

#### useGameApi(serverUrl: string)
Encapsulates all API communication:
- `sendInquiry(question: string): Promise<StoryOutput>` — POST to `/inquire` with `{"question": "..."}` body; unwraps the nested `response` wrapper from `InquiryResponse`
- `fetchUser(userName: string): Promise<CharacterStats>` — GET to `/user/{userName}`
- `fetchMessages(): Promise<ParsedMessage[]>` — GET to `/messages`; receives `RawMessage[]` and runs `parseMessages` to extract display-ready `ParsedMessage[]`

Each method handles loading state and error propagation.

#### parseMessages(rawMessages: RawMessage[]): ParsedMessage[]
Utility function that transforms the raw conversation history into display-ready messages:
1. Iterates through each `RawMessage` in order
2. For user messages: extracts plain `text` content blocks as the player's action text
3. For assistant messages: finds `toolUse` content blocks with `name === "StoryOutput"` and extracts the `input` field as `StoryOutput`
4. Filters out intermediate tool calls (e.g. `a2a_list_discovered_agents`, `a2a_send_message`, `roll_dice`) that are not `StoryOutput`
5. Returns only messages that have either player text or a StoryOutput

### Pinia Store: useGameStore

```typescript
interface GameStoreState {
  serverUrl: string;
  characterName: string;
  isInitialized: boolean;
}
```

- `setConnection(serverUrl: string, characterName: string)`: Sets connection info after successful character creation.
- `reset()`: Clears state (for starting a new game).
- `isInitialized` getter: Returns true when both serverUrl and characterName are set.


## Data Models

### Form Data

```typescript
interface CharacterForm {
  name: string;
  gender: 'Male' | 'Female' | 'Non-binary';
  race: 'Human' | 'Elf' | 'Dwarf' | 'Halfling' | 'Gnome' | 'Half-Elf' | 'Half-Orc' | 'Tiefling' | 'Dragonborn';
  characterClass: 'Barbarian' | 'Bard' | 'Cleric' | 'Druid' | 'Fighter' | 'Monk' | 'Paladin' | 'Ranger' | 'Rogue' | 'Sorcerer' | 'Warlock' | 'Wizard';
  serverUrl: string;
}
```

### Validation

```typescript
interface ValidationErrors {
  name?: string;
  gender?: string;
  race?: string;
  characterClass?: string;
  serverUrl?: string;
}
```

`validateForm(form: CharacterForm): ValidationErrors` — Returns an object with error messages for invalid fields. Empty object means valid.

URL validation: must start with `http://` or `https://`.

### API Response Models

```typescript
// --- Raw conversation history types (from GET /messages) ---

interface TextContent {
  text: string;
}

interface ToolUseContent {
  toolUse: {
    toolUseId: string;
    name: string;
    input: Record<string, unknown>;
  };
}

interface ToolResultContent {
  toolResult: {
    toolUseId: string;
    status: string;
    content: TextContent[];
  };
}

type ContentBlock = TextContent | ToolUseContent | ToolResultContent;

interface RawMessage {
  role: 'user' | 'assistant';
  content: ContentBlock[];
}

// --- Parsed/display-ready types ---

interface DiceRoll {
  dice_type: string;   // e.g. "d20", "d6"
  result: string;      // string from backend, e.g. "15"
  reason: string;
}

interface StoryOutput {
  response: string;              // Narrative text
  actions_suggestions: string[]; // Action suggestions
  destails: string;              // Summary of tools used (note: backend typo, must match)
  dice_rolls: DiceRoll[];        // Dice roll results
}

interface ParsedMessage {
  role: 'user' | 'assistant';
  text?: string;                 // Player action text (for user messages)
  storyOutput?: StoryOutput;     // Extracted StoryOutput (for assistant messages)
}

interface CharacterStats {
  name: string;
  gender: string;
  race: string;
  characterClass: string;
  level: number;
  hp: number;
  [key: string]: unknown;     // Additional stats from server
}
```

### Inquiry Request / Response

```typescript
interface InquiryRequest {
  question: string;
}

interface InquiryResponse {
  response: StoryOutput;
}
```

The initialization prompt is formatted as a JSON body:
```json
{"question": "Create a new player named {name} who is a {gender} {race} {class}. You can then welcome them to the game. Describe the surroundings of the player and create an atmosphere that the player can bounce off of. Don't make more than 100 words."}
```

## D&D Tabletop Theme

### CSS Custom Properties

All theme values are defined on `:root` so they can be easily adjusted:

```css
:root {
  /* Color Palette */
  --color-parchment: #f4e4c1;
  --color-parchment-dark: #d4c4a1;
  --color-wood-dark: #3e2723;
  --color-wood-medium: #5d4037;
  --color-wood-light: #795548;
  --color-gold: #c9a84c;
  --color-gold-light: #e6c76e;
  --color-red-deep: #8b1a1a;
  --color-red-accent: #b71c1c;
  --color-ink: #2c1810;
  --color-ink-light: #4a3728;
  --color-candlelight: #f5deb3;
  --color-shadow: rgba(0, 0, 0, 0.4);

  /* Fonts */
  --font-heading: 'MedievalSharp', 'Cinzel', serif;
  --font-body: 'Crimson Text', 'Georgia', serif;
  --font-ui: 'Lora', serif;

  /* Borders & Decorations */
  --border-wood: 3px solid var(--color-wood-dark);
  --border-gold: 2px solid var(--color-gold);
  --border-radius-panel: 8px;
  --shadow-panel: 2px 4px 12px var(--color-shadow);
  --shadow-glow: 0 0 8px var(--color-gold-light);

  /* Textures (background images, applied when available) */
  --texture-parchment: url('/textures/parchment-bg.png');
  --texture-leather: url('/textures/leather-bg.png');
  --texture-wood: url('/textures/wood-bg.png');
}
```

### Font Loading

Import Google Fonts (MedievalSharp, Cinzel, Crimson Text, Lora) in `index.html` or via `@import` in the main CSS file. These are free fonts that evoke a medieval/fantasy feel. If fonts fail to load, the fallback serif fonts provide a reasonable approximation.

### Component Styling Guidelines

| Component | Theme Treatment |
|-----------|----------------|
| App shell / body | Dark wood background (`--texture-wood` or `--color-wood-dark`), subtle vignette |
| New_Game_View | Parchment-styled form card centered on the page, gold-bordered inputs |
| Game_View layout | Two-column: character sheet panel (left), story/interaction area (right) |
| CharacterStatsPanel | Parchment background, decorative gold borders, section headers in `--font-heading` |
| MessageList / story area | Scroll/parchment surface, narrative text in `--font-body`, user messages slightly indented |
| ActionSuggestions buttons | Stone/wood button appearance: `--color-wood-medium` background, `--color-gold` text, raised shadow, hover glow |
| PlayerInput | Parchment-tinted input field, gold border on focus, `--font-body` text |
| DiceDisplay | Warm glow shadow around dice, result number in `--font-heading` bold |

### Fallback Strategy

- If texture images are not loaded, components fall back to solid CSS colors (e.g. `--color-parchment` background).
- If custom fonts are not loaded, standard serif fonts are used.
- All visual effects are achieved with CSS; no JavaScript is required for theming.

## Image Asset Prompts

The following prompts can be used with an external image generation tool to create the visual assets needed for the D&D theme.

### Background Textures

**Parchment Background** (`public/textures/parchment-bg.png`):
> "Seamless tileable aged parchment paper texture, warm yellowed tone, subtle creases and stains, slightly worn edges feel, high resolution, suitable for web background, no text or symbols"

**Leather Background** (`public/textures/leather-bg.png`):
> "Seamless tileable dark brown leather texture, subtle grain and stitching marks, warm tones, suitable for web UI panel background, high resolution, no text or symbols"

**Wood Background** (`public/textures/wood-bg.png`):
> "Seamless tileable dark oak wood plank texture, rich brown tones, visible wood grain, suitable for web background, high resolution, no text or symbols"

### Decorative Elements

**Header Banner** (`public/textures/banner-header.png`):
> "Fantasy medieval scroll banner header decoration, unfurled parchment scroll with ornate gold edges, transparent background (PNG), horizontal orientation, suitable for web page header, no text"

**Panel Border Decoration** (`public/textures/border-ornament.png`):
> "Medieval ornate corner decoration, gold filigree Celtic knot pattern, transparent background (PNG), suitable for decorating UI panel corners, single corner piece"

**Button Texture** (`public/textures/button-stone.png`):
> "Small carved stone tablet button texture, slightly raised beveled edges, grey-brown stone surface, subtle chisel marks, rectangular shape, transparent background (PNG), suitable for web button background"

### Dice SVGs

All dice should be generated as outline-style SVGs suitable for overlaying a result number in the center.

**d4** (`public/dice/d4.svg`):
> "Simple geometric d4 four-sided tetrahedron die outline, single face visible as equilateral triangle, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

**d6** (`public/dice/d6.svg`):
> "Simple geometric d6 six-sided cube die outline, slight 3D perspective showing one face prominently, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers or pips, large empty center area for overlaying text"

**d8** (`public/dice/d8.svg`):
> "Simple geometric d8 eight-sided octahedron die outline, diamond/rhombus shape front face, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

**d10** (`public/dice/d10.svg`):
> "Simple geometric d10 ten-sided die outline, pentagonal trapezohedron shape, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

**d12** (`public/dice/d12.svg`):
> "Simple geometric d12 twelve-sided dodecahedron die outline, pentagonal front face, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

**d20** (`public/dice/d20.svg`):
> "Simple geometric d20 twenty-sided icosahedron die outline, triangular front face, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

**d100** (`public/dice/d100.svg`):
> "Simple geometric d100 percentile die outline, spherical/rounded shape with facet lines, thin clean lines, warm gold/brown stroke color, transparent fill, SVG vector style, no numbers, large empty center area for overlaying text"

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Form validation rejects incomplete forms and accepts complete forms

*For any* CharacterForm where at least one required field (name, gender, race, characterClass, serverUrl) is empty, `validateForm` should return a non-empty ValidationErrors object with error messages corresponding to the empty fields. Conversely, for any CharacterForm where all five fields are non-empty and the URL is valid, `validateForm` should return an empty ValidationErrors object.

**Validates: Requirements 2.1, 2.2**

### Property 2: URL format validation

*For any* string that does not start with `http://` or `https://`, the URL validation should return an error. *For any* string that starts with `http://` or `https://`, the URL format validation should pass.

**Validates: Requirements 2.3**

### Property 3: Inquiry prompt formatting

*For any* valid CharacterForm (with non-empty name, gender, race, and class), the generated inquiry request should produce a JSON body with a `question` field containing the character's name, gender, race, and class interpolated into the expected template string.

**Validates: Requirements 3.1**

### Property 4: Character stats rendering

*For any* valid CharacterStats object, the CharacterStatsPanel component should render output containing the character's name, race, class, and gender.

**Validates: Requirements 4.2**

### Property 5: Message parsing extracts displayable messages from raw conversation history

*For any* array of RawMessages, `parseMessages` should:
- Extract player action text from user messages containing text content blocks
- Extract StoryOutput data from assistant messages containing a `toolUse` with `name === "StoryOutput"`
- Filter out intermediate tool calls (non-StoryOutput toolUse blocks)
- Preserve the chronological order of the original raw messages
- Return only ParsedMessages that have either player text or a StoryOutput

**Validates: Requirements 5.2, 5.3**

### Property 6: Message narrative content fully rendered

*For any* ParsedMessage with a StoryOutput, the rendered message entry should contain the `response` narrative text.

**Validates: Requirements 5.4**

### Property 7: Action suggestions rendered as prominent clickable elements

*For any* non-empty list of action suggestion strings (from StoryOutput's `actions_suggestions`), the ActionSuggestions component should render one prominent clickable button per suggestion, each containing the suggestion text.

**Validates: Requirements 6.1**

### Property 8: Submitted text matches POST body with question field

*For any* text string (whether from an action suggestion click or custom player input), the HTTP POST request sent to `/inquire` should contain a JSON body `{"question": "<that exact text>"}`.

**Validates: Requirements 6.2, 7.2**

### Property 9: Successful response appends to message list

*For any* existing message list of length N and any new InquiryResponse (with its nested `response` wrapper), extracting the StoryOutput and appending it as a ParsedMessage should result in a message list of length N+1 with the new message at the end.

**Validates: Requirements 6.3, 7.3**

### Property 10: Unauthenticated route guard

*For any* application state where `isInitialized` is false (server URL or character name not set), navigating to the `/game` route should redirect to `/`.

**Validates: Requirements 8.2**

### Property 11: State persistence across route transitions

*For any* server URL and character name stored via `setConnection`, reading those values from the store after a route transition should return the same values.

**Validates: Requirements 8.3**

### Property 12: Dice roll visual display

*For any* DiceRoll object with a valid `dice_type`, `result`, and `reason`, the DiceDisplay component should: (a) reference the correct SVG image path (`/dice/{dice_type}.svg`), (b) display the `result` number in the rendered output, and (c) include the `reason` as a tooltip (title attribute or equivalent).

**Validates: Requirements 5.5, 10.1, 10.2, 10.3**

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Form submitted with empty fields | Inline validation messages shown per field; form not submitted |
| Invalid URL format | Validation message on the server URL field |
| Game initialization POST fails | Error message displayed on New_Game_View; Start button re-enabled |
| Character stats GET fails | Fallback message in CharacterStatsPanel: "Character stats unavailable" |
| Message history GET fails | Fallback message in MessageList: "Story history could not be loaded" |
| Action/custom message POST fails | Error message displayed; input field and action suggestions re-enabled |
| Navigation to /game without initialization | Redirect to / via navigation guard |
| Dice SVG file not found (404) | DiceDisplay renders CSS fallback shape with dice_type label and result number |
| Theme texture images not loaded | Components fall back to solid CSS color backgrounds (e.g. `--color-parchment`) |
| Custom fonts not loaded | Standard serif fallback fonts used via CSS font stack |

All API errors should be caught in the `useGameApi` composable and surfaced to components via reactive error state. Network errors and non-2xx responses are both treated as failures.

## Testing Strategy

### Testing Framework

- **Unit/Component Tests**: Vitest + Vue Test Utils
- **Property-Based Tests**: fast-check (with Vitest as the test runner)

### Unit Tests

Unit tests cover specific examples, edge cases, and integration points:

- New_Game_View renders all form fields and the Start button (Req 1.1–1.5)
- Dropdown options match the specified enumerations (Req 1.2, 1.3, 1.4)
- Successful initialization navigates to /game (Req 3.2)
- Loading state disables Start button during initialization (Req 3.4)
- Error response displays error message on New_Game_View (Req 3.3)
- Game_View fetches character stats and messages on mount (Req 4.1, 5.1)
- Failed character stats fetch shows fallback message (Req 4.3)
- Failed message history fetch shows fallback message (Req 5.7)
- Loading state disables input and action suggestions (Req 7.4)
- Failed message POST shows error and re-enables controls (Req 7.5)
- Router has two routes: / and /game (Req 8.1)
- Player input field exists on Game_View (Req 7.1)
- parseMessages correctly handles empty raw message arrays (edge case)
- parseMessages filters out non-StoryOutput tool calls like `roll_dice`, `a2a_send_message` (edge case)
- InquiryResponse unwrapping extracts StoryOutput from nested `response` wrapper (edge case)
- DiceDisplay renders CSS fallback when SVG file is missing (Req 5.6, 10.4)
- D&D theme CSS custom properties are defined on :root (Req 9.1)
- Theme font-family variables contain expected medieval/fantasy font names (Req 9.3)
- Theme gracefully falls back when texture images are unavailable (Req 9.8)
- Action suggestion buttons are visually distinct from the free-text input area (Req 6.4)

### Property-Based Tests

Each property test uses fast-check with a minimum of 100 iterations. Each test is tagged with a comment referencing the design property.

- **Feature: rpg-game-master-ui, Property 1: Form validation rejects incomplete forms and accepts complete forms** — Generate random CharacterForm objects with various empty/filled field combinations. Verify validateForm returns errors for empty fields and no errors for complete forms.
- **Feature: rpg-game-master-ui, Property 2: URL format validation** — Generate random strings. Verify that strings not starting with http:// or https:// are rejected, and those that do are accepted.
- **Feature: rpg-game-master-ui, Property 3: Inquiry prompt formatting** — Generate random valid form data. Verify the generated InquiryRequest has a `question` field containing all interpolated character values.
- **Feature: rpg-game-master-ui, Property 4: Character stats rendering** — Generate random CharacterStats objects. Verify the rendered panel contains name, race, class, and gender.
- **Feature: rpg-game-master-ui, Property 5: Message parsing extracts displayable messages from raw conversation history** — Generate random RawMessage arrays containing user text blocks, assistant StoryOutput toolUse blocks, and intermediate tool calls. Verify parseMessages extracts correct ParsedMessages, preserves order, and filters non-StoryOutput tools.
- **Feature: rpg-game-master-ui, Property 6: Message narrative content fully rendered** — Generate random ParsedMessages with StoryOutput data. Verify response narrative text appears in rendered output.
- **Feature: rpg-game-master-ui, Property 7: Action suggestions rendered as prominent clickable elements** — Generate random arrays of suggestion strings. Verify one prominent clickable button per suggestion with matching text.
- **Feature: rpg-game-master-ui, Property 8: Submitted text matches POST body with question field** — Generate random text strings. Verify the POST request body contains `{"question": "<that text>"}`.
- **Feature: rpg-game-master-ui, Property 9: Successful response appends to message list** — Generate random message lists and new InquiryResponse objects. Verify list grows by one with new message at end after unwrapping the nested response.
- **Feature: rpg-game-master-ui, Property 10: Unauthenticated route guard** — Generate random uninitialized store states. Verify /game navigation redirects to /.
- **Feature: rpg-game-master-ui, Property 11: State persistence across route transitions** — Generate random server URLs and character names. Verify values persist after store operations.
- **Feature: rpg-game-master-ui, Property 12: Dice roll visual display** — Generate random DiceRoll objects with various dice_type values, result numbers, and reason strings. Verify the DiceDisplay component references the correct SVG path, displays the result number, and includes the reason as a tooltip.
