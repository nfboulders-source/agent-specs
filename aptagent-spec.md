# AptAgent CRM Specification

## CRITICAL REQUIREMENT
This is a PROPERTY SHOWCASE application. Property photos must be the largest, most prominent elements on screen.

## Exact Layout - Three Columns
- Left Sidebar: 240px fixed width (client list)
- Center Content: calc(100vw - 560px) (property showcase)
- Right AI Panel: 320px fixed width (AI assistant)

## Property Card Specifications
### NON-NEGOTIABLE DIMENSIONS
- Card Width: 380px
- Card Height: 460px
- Photo Width: 380px
- Photo Height: 260px (takes up 56% of card)
- Maximum 4 cards visible (they're intentionally huge)

### Visual Hierarchy (by size)
1. Property photos: 260px tall (LARGEST)
2. Property price: 28px font (SECOND LARGEST)
3. Property name: 18px font
4. Everything else: 14px or smaller

## Required Components
1. Client sidebar with status indicators
2. Client context bar (120px height)
3. Horizontal scrolling property carousel
4. Filter bar at bottom (80px height)
5. AI assistant panel with suggestions

## Design Requirements
- Use real estate photos (not placeholders)
- Horizontal scroll for properties (not grid)
- Clean, modern design with shadows
- Primary color: #3B82F6
- Background: #F9FAFB
