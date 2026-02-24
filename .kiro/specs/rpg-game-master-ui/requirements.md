# Requirements Document

## Introduction

A Vue.js web application serving as a D&D RPG Game Master interface powered by AI. The application provides two views: a character creation screen where players input their D&D character details and connect to a backend server, and a game session screen that displays character stats, story narrative, dice rolls, and suggested actions. The backend communication follows a REST API pattern with endpoints for game inquiries, user data, and message history.

## Glossary

- **Application**: The Vue.js single-page web application that serves as the RPG Game Master UI
- **New_Game_View**: The initial view where the player creates a character and configures the server connection
- **Game_View**: The main gameplay view displaying character info, story narrative, and interaction controls
- **Server**: The external backend API that processes game logic and AI-generated story content
- **Character**: The D&D player character defined by a name, gender, race, and class
- **Raw_Message**: A single entry in the conversation history array returned by the Server, containing a `role` ("user" or "assistant") and a `content` array of content blocks
- **Content_Block**: A single element within a Raw_Message's content array; can be a plain text block (`{"text": "..."}`), a tool use block (`{"toolUse": {"toolUseId": "...", "name": "...", "input": {...}}}`), or a tool result block (`{"toolResult": {"toolUseId": "...", "status": "...", "content": [{"text": "..."}]}}`)
- **Story_Output**: The structured game data embedded as the `input` field of a `toolUse` content block with `name: "StoryOutput"` inside an assistant Raw_Message; contains `response`, `actions_suggestions`, `destails`, and `dice_rolls` fields
- **Dice_Roll**: A sub-object of Story_Output representing a single dice roll with `dice_type` (string), `result` (string), and `reason` (string)
- **Dice_SVG**: An SVG image file representing a specific dice type (d4, d6, d8, d10, d12, d20, d100), stored in `public/dice/` and used to visually render dice rolls
- **Action_Suggestion**: A suggested player action returned as part of a Story_Output's `actions_suggestions` array
- **Parsed_Message**: A display-ready message extracted from the raw conversation history, representing either a player action (from user Raw_Messages with text content) or a Game Master response (from Story_Output data)
- **Message_List**: The ordered collection of Parsed_Messages representing the game session history
- **Character_Stats**: The character information and statistics retrieved from the Server for a given user
- **D&D_Theme**: The visual theme applied to the entire application, evoking a Dungeons & Dragons tabletop aesthetic with parchment textures, medieval fonts, dark wood borders, and warm candlelight colors
- **Image_Asset_Prompt**: A text prompt provided to the user for generating visual assets (textures, decorations, dice SVGs) using an external image generation tool

## Requirements

### Requirement 1: Character Creation Form

**User Story:** As a player, I want to fill in my D&D character details on a creation form, so that I can start a new game session with a personalized character.

#### Acceptance Criteria

1. WHEN the player navigates to the New_Game_View, THE Application SHALL display a form containing a text input for character name, a dropdown for gender, a dropdown for race, a dropdown for class, and a text input for server URL
2. THE Application SHALL populate the gender dropdown with the options: Male, Female, Non-binary
3. THE Application SHALL populate the race dropdown with standard D&D races: Human, Elf, Dwarf, Halfling, Gnome, Half-Elf, Half-Orc, Tiefling, Dragonborn
4. THE Application SHALL populate the class dropdown with standard D&D classes: Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard
5. THE Application SHALL display a "Start" button to submit the character creation form

### Requirement 2: Form Validation

**User Story:** As a player, I want the form to validate my inputs before submission, so that I do not accidentally start a game with missing information.

#### Acceptance Criteria

1. WHEN the player clicks the "Start" button with any required field empty, THE Application SHALL prevent form submission and display a validation message indicating the missing fields
2. THE Application SHALL require all five fields (character name, gender, race, class, server URL) to be filled before allowing submission
3. IF the server URL field contains a value that does not start with "http://" or "https://", THEN THE Application SHALL display a validation message indicating an invalid URL format

### Requirement 3: Game Session Initialization

**User Story:** As a player, I want the application to send my character details to the server when I click "Start", so that the AI Game Master can begin the story.

#### Acceptance Criteria

1. WHEN the player clicks the "Start" button with all fields valid, THE Application SHALL send an HTTP POST request to `{server_url}/inquire` with a JSON body `{"question": "..."}` where the question field is formatted as: `Create a new player named {name} who is a {gender} {race} {class}. You can then welcome them to the game. Describe the surroundings of the player and create an atmosphere that the player can bounce off of. Don't make more than 100 words.`
2. WHEN the Server returns a successful response to the initialization request, THE Application SHALL navigate the player to the Game_View
3. IF the Server returns an error response or the request fails, THEN THE Application SHALL display an error message on the New_Game_View describing the connection failure
4. WHILE the initialization request is in progress, THE Application SHALL display a loading indicator and disable the "Start" button

### Requirement 4: Character Information Display

**User Story:** As a player, I want to see my character's information and statistics on the game page, so that I can reference my character details during gameplay.

#### Acceptance Criteria

1. WHEN the Game_View loads, THE Application SHALL retrieve character information by sending an HTTP GET request to `{server_url}/user/{user_name}`
2. WHEN the character data is successfully retrieved, THE Application SHALL display the Character_Stats in a dedicated panel on the Game_View
3. IF the character data request fails, THEN THE Application SHALL display a fallback message indicating that character stats are unavailable

### Requirement 5: Message History Display

**User Story:** As a player, I want to see the history of game messages, so that I can follow the story narrative and review past events.

#### Acceptance Criteria

1. WHEN the Game_View loads, THE Application SHALL retrieve the raw conversation history by sending an HTTP GET request to `{server_url}/messages`
2. WHEN the raw conversation history is successfully retrieved, THE Application SHALL parse the Raw_Message array to extract Parsed_Messages: player actions from user messages with text content, and Game Master responses from assistant messages containing a `toolUse` with `name: "StoryOutput"`
3. THE Application SHALL display the extracted Parsed_Messages in chronological order as a discussion-style list, filtering out intermediate tool calls (e.g. `a2a_list_discovered_agents`, `a2a_send_message`, `roll_dice`) that are not `StoryOutput`
4. THE Application SHALL display the `response` field of each Story_Output as the primary narrative content of each Game Master message entry
5. WHEN a Story_Output contains `dice_rolls` entries, THE Application SHALL display each Dice_Roll by rendering the corresponding Dice_SVG image (e.g. `d20.svg` for `dice_type: "d20"`) from `public/dice/`, overlaying the `result` number centered on the dice image, and showing the `reason` as a tooltip on mouse hover
6. IF a Dice_SVG file for the given `dice_type` is not available, THEN THE Application SHALL render a styled fallback placeholder displaying the `dice_type` label, the `result` number, and the `reason` tooltip
7. IF the message history request fails, THEN THE Application SHALL display a message indicating that the story history could not be loaded

### Requirement 6: Action Suggestions Display

**User Story:** As a player, I want to see suggested actions as prominent clickable buttons after each Game Master response, so that I have clear guidance on possible next moves.

#### Acceptance Criteria

1. WHEN a Story_Output contains `actions_suggestions`, THE Application SHALL display the suggestions as prominent clickable buttons styled to match the D&D_Theme (e.g. carved stone or wooden button appearance)
2. WHEN the player clicks an Action_Suggestion button, THE Application SHALL send the selected action text as an HTTP POST request to `{server_url}/inquire` with a JSON body `{"question": "<selected action text>"}`
3. WHEN the Server returns a successful response to an action request, THE Application SHALL extract the Story_Output from the nested `response` wrapper and append the new Parsed_Message to the Message_List display
4. THE Application SHALL visually distinguish action suggestion buttons from the free-text input area so the player can easily identify both interaction methods

### Requirement 7: Free-Text Player Input

**User Story:** As a player, I want to type custom actions or dialogue, so that I can interact with the game beyond the suggested actions.

#### Acceptance Criteria

1. THE Application SHALL display a text input field on the Game_View for the player to type custom messages
2. WHEN the player submits a custom message, THE Application SHALL send the message text as an HTTP POST request to `{server_url}/inquire` with a JSON body `{"question": "<custom message text>"}`
3. WHEN the Server returns a successful response to a custom message, THE Application SHALL extract the Story_Output from the nested `response` wrapper and append the new Parsed_Message to the Message_List display
4. WHILE a message request is in progress, THE Application SHALL display a loading indicator and disable the input field and action suggestions
5. IF the Server returns an error response to a message request, THEN THE Application SHALL display an error message and re-enable the input controls

### Requirement 8: Client-Side Routing

**User Story:** As a player, I want the application to navigate between the character creation and game views seamlessly, so that the experience feels like a single cohesive application.

#### Acceptance Criteria

1. THE Application SHALL use client-side routing with two routes: a root path for the New_Game_View and a game path for the Game_View
2. WHEN the player has not completed character creation, THE Application SHALL redirect navigation to the Game_View back to the New_Game_View
3. THE Application SHALL persist the server URL and character name across route transitions so that the Game_View can make API calls to the correct Server

### Requirement 9: D&D Tabletop Visual Theme

**User Story:** As a player, I want the interface to look and feel like a Dungeons & Dragons tabletop game, so that I am immersed in the fantasy atmosphere.

#### Acceptance Criteria

1. THE Application SHALL apply a D&D_Theme across the entire interface using CSS custom properties for colors, fonts, borders, and textures
2. THE Application SHALL use a warm color palette consisting of browns, golds, deep reds, and parchment yellows as the primary theme colors
3. THE Application SHALL use medieval/fantasy-style fonts for headings and body text
4. THE Game_View message/story area SHALL be styled to resemble a scroll or parchment surface
5. THE CharacterStatsPanel SHALL be styled to resemble an actual D&D character sheet with parchment background and decorative borders
6. THE Action_Suggestion buttons SHALL be styled to resemble carved stone or wooden buttons with hover effects
7. THE Application SHALL use dark wood-style borders and warm candlelight color accents for panels and containers
8. THE Application SHALL provide graceful fallbacks for theme assets (textures, fonts) that have not yet been loaded or are unavailable

### Requirement 10: Dice Roll Visual Display

**User Story:** As a player, I want to see dice rolls displayed with visual dice images showing the result, so that dice outcomes feel tangible and exciting.

#### Acceptance Criteria

1. WHEN a Dice_Roll is displayed, THE Application SHALL render the corresponding Dice_SVG image based on the `dice_type` value (mapping to files: `d4.svg`, `d6.svg`, `d8.svg`, `d10.svg`, `d12.svg`, `d20.svg`, `d100.svg` in `public/dice/`)
2. THE Application SHALL overlay the `result` number centered on the Dice_SVG image
3. WHEN the player hovers over a displayed dice roll, THE Application SHALL show the `reason` as a tooltip
4. IF the Dice_SVG file for the given `dice_type` does not exist, THEN THE Application SHALL render a styled CSS fallback shape displaying the dice_type label and result number
5. THE Dice_Roll display SHALL be styled consistently with the D&D_Theme

### Requirement 11: Image Asset Prompts

**User Story:** As a developer/designer, I want text prompts for generating visual assets, so that I can create the images needed for the D&D theme using an external image generation tool.

#### Acceptance Criteria

1. THE design document SHALL include image generation prompts for: background parchment/leather texture, header/banner decoration, button textures, and other decorative elements needed for the D&D_Theme
2. THE design document SHALL include image generation prompts for each Dice_SVG (d4, d6, d8, d10, d12, d20, d100) in an outline style suitable for overlaying result numbers
