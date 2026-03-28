# Browser Automation

Setup and usage guide for automated browser testing with `agent-browser`. Referenced by [[QA Testing]] and [[UX Review]].

## Installation

```bash
# Install globally
npm install -g agent-browser

# Download Chromium (first time only)
agent-browser install
```

## Core Commands

### Navigation
```bash
agent-browser open <url>            # Navigate to URL
agent-browser back                   # Go back
agent-browser forward                # Go forward
agent-browser reload                 # Reload page
agent-browser wait <ms>              # Wait (e.g. 2000 for 2 seconds)
```

### Reading the Page
```bash
agent-browser snapshot               # Accessibility tree with element refs (@e1, @e2, etc.)
agent-browser screenshot <path>      # Save screenshot to file
agent-browser get text '<selector>'  # Get text content
agent-browser get url                # Get current URL
```

### Interacting
```bash
agent-browser click '@<ref>'                    # Click element by ref
agent-browser fill '@<ref>' '<text>'            # Clear and fill input by ref
agent-browser find placeholder '<text>' fill '<value>'  # Fill by placeholder text
agent-browser select '@<ref>' '<value>'         # Select dropdown option
agent-browser upload 'input[type=file]' <path>  # Upload file
agent-browser press <key>                       # Press key (Enter, Tab, etc.)
agent-browser scroll <dir> [px]                 # Scroll up/down/left/right
```

### Viewport
```bash
agent-browser set viewport 375 812   # Mobile (iPhone 13)
agent-browser set viewport 1280 720  # Desktop
```

## Workflow

Always use `snapshot` first to find element refs, then interact by ref. This is more reliable than CSS selectors.

```bash
# 1. Take a snapshot to see what's on the page
agent-browser snapshot

# 2. Find the element you want (e.g. a button with ref=e7)
# 3. Click it
agent-browser click '@e7'
```

## Common Flows

### Sign In

The sign-in form at `/list` has two buttons: Google sign-in and email sign-in. Always use the email "Sign In" button.

```bash
agent-browser open "https://scrappr.trevor.fail/list"
agent-browser wait 2000

# Fill credentials
agent-browser find placeholder "you@example.com" fill "<email>"
agent-browser find placeholder "••••••••" fill "<password>"

# Find the email Sign In button via snapshot (not Google's)
agent-browser snapshot    # Look for button "Sign In" ref
agent-browser click '@<ref>'
agent-browser wait 3000
```

### Address Entry

The listing form uses a "Saved Addresses" modal with Google Places autocomplete.

```bash
# 1. Click "Add a pickup address" on the listing form
agent-browser snapshot    # Find the button ref
agent-browser click '@<ref>'
agent-browser wait 1000

# 2. Type the address
agent-browser find placeholder "Enter your address" fill "3401 Louisiana Ave S"
agent-browser wait 2000

# 3. Select the autocomplete suggestion
agent-browser snapshot    # Find the suggestion ref (e.g. "3401 Louisiana Ave S, St. Louis Park, MN, USA")
agent-browser click '@<ref>'
agent-browser wait 1000

# 4. Save and close
agent-browser snapshot    # Find Save button ref
agent-browser click '@<ref>'    # Save
agent-browser wait 1000
agent-browser snapshot    # Find Done button ref
agent-browser click '@<ref>'    # Done
```

### Upload a Test Photo

```bash
# Create a test image
convert -size 400x300 xc:gray -fill white -draw "text 100,150 'Test Image'" /tmp/test.jpg

# Upload via the file input
agent-browser upload 'input[type=file]' /tmp/test.jpg
agent-browser wait 3000
```

## Tips

- **Always `wait` after navigation or clicks** — pages need time to load and render.
- **Use `snapshot` liberally** — element refs change after page transitions or DOM updates. Re-snapshot after any action that changes the page.
- **Multiple buttons with similar text** — use `snapshot` to distinguish them by ref rather than text matching.
- **Autocomplete dropdowns** — after typing in an input, `wait 2000` then `snapshot` to find the suggestion refs.
- **Modals** — after a modal opens, `snapshot` again to get refs for elements inside it.
- **Screenshots for evidence** — save screenshots to `/tmp/` for any bugs or notable states.
