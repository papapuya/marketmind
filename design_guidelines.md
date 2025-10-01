# Design Guidelines for Verkaufsanalyse Tool

## Design Approach
**Selected Approach**: Design System-Based (Material Design + Carbon Design patterns) with reference to Linear's data presentation and Notion's clean layouts.

**Justification**: Data-heavy analytics tool requiring professional presentation, clear information hierarchy, efficient workflows, and robust data visualization for Product Managers and Sales Analysts.

## Core Design Elements

### A. Color Palette

**Primary Colors** (Dark Mode):
- Primary: 250 85% 65% (Purple-blue gradient base)
- Secondary: 210 100% 60% (Professional blue accent)
- Background: 240 10% 8% (Deep charcoal)
- Surface: 240 8% 12% (Elevated cards)
- Border: 240 6% 20% (Subtle separation)

**Data-Specific Colors**:
- Success/Top: 142 76% 45% (Vibrant green)
- Error/Flop: 0 84% 60% (Alert red)
- Warning/Neutral: 35 91% 55% (Orange caution)
- Info: 210 100% 60% (Data blue)

**Semantic Usage**:
- Gradients for CTAs and hero elements
- Green highlighting for top 10 performers
- Red highlighting for flop 10 items
- Orange for retouren warnings and attention items
- Muted neutrals (240 5% 60%) for body text
- Semi-transparent overlays (bg-opacity-80) with backdrop-blur-md for cards

### B. Typography

**Font Family**: Inter or system fonts (ui-sans-serif fallback)

**Scale & Hierarchy**:
- Hero Headlines: text-4xl lg:text-5xl font-bold
- Section Headers: text-2xl font-semibold
- Data Table Headers: text-sm font-semibold uppercase tracking-wider
- Body Text: text-base leading-relaxed
- Data Values: font-mono for numeric consistency
- Metrics: text-3xl font-bold for key numbers
- Supporting Text: text-sm text-muted

**Special Treatments**:
- Gradient text (bg-clip-text text-transparent) for emphasized headlines
- Monospace fonts for all numerical data display
- Tabular numbers for aligned columns

### C. Layout System

**Spacing Primitives**: Tailwind units 4, 6, 8, 12, 16, 20
- Page padding: px-6 py-8 lg:px-12
- Card padding: p-6 lg:p-8
- Section gaps: gap-8 lg:gap-12
- Table cell padding: px-4 py-3
- Grid spacing: gap-6

**Container Strategy**:
- Max-width: max-w-7xl for main content
- Dashboard grid: grid-cols-1 lg:grid-cols-3 for metrics
- Full-width tables with horizontal scroll on mobile

### D. Component Library

**Navigation Bar**:
- Sticky header with backdrop-blur-lg
- Logo with gradient icon container (w-10 h-10)
- Primary actions in header (Export, New Analysis)
- German interface labels

**File Upload Zone**:
- Dashed border drag-and-drop area (min-h-64)
- Large upload icon (gradient background, w-16 h-16)
- File format indicators (Excel/CSV badges)
- Upload progress bar with percentage
- File preview list with remove options

**Analytics Dashboard Cards**:
- Semi-transparent backgrounds (bg-surface/80 backdrop-blur)
- Rounded-xl borders with subtle shadow
- Icon containers with gradient backgrounds (w-12 h-12)
- Large metric numbers with color coding
- Trend indicators (arrows, percentages)
- Three-column grid layout on desktop

**Data Tables**:
- Sticky headers with subtle background
- Alternating row backgrounds (bg-surface/30)
- Sortable column headers with arrows
- Color-coded rows (green tint for top, red tint for flop)
- Monospace numeric columns right-aligned
- Compact padding (px-4 py-3)
- Border-collapse with subtle dividers

**Chart Visualizations**:
- Bar charts for category comparisons
- Line charts for monthly trends
- Color-coded segments matching data semantics
- Grid backgrounds for readability
- Axis labels in muted text
- Tooltips with detailed data on hover

**Export Section**:
- Prominent gradient CTA button (px-8 py-4)
- Format selector (Excel/PDF dropdown)
- Date range display
- Preview of included analyses checkboxes
- Download icon with animation on click

**Analysis Result Cards**:
- Top 10 Articles: Green gradient border-l-4 accent
- Flop 10 Articles: Red gradient border-l-4 accent
- Retouren Analysis: Orange warning badge
- Category Trends: Info blue accent
- Each card shows key metrics, sparkline charts, detailed table

### E. Animations

**Minimal, Purposeful**:
- Smooth transitions on data load (fade-in stagger)
- Hover states on table rows (bg-surface/50)
- Loading skeletons for data fetching (pulse animation)
- Export button success checkmark (scale bounce)
- No scroll-triggered animations

## Visual Hierarchy

**Dashboard Flow**:
1. Header with tool branding and primary export action
2. File upload zone (prominent when empty, compact when loaded)
3. Analysis period selector and filter controls
4. Key metrics cards grid (3 columns: Umsatz, Artikel, Retouren)
5. Tabbed analysis sections (Top/Flop, Kategorien, Monatstrends)
6. Detailed data tables with color coding
7. Export configuration footer

**Data Presentation Priority**:
- Critical metrics highlighted in colored containers
- Tables use consistent color language (green/red/orange)
- Warning indicators clearly visible (orange badges with icons)
- Trends shown with directional arrows and percentages

## Content Strategy

**German Language Interface**: All labels, instructions, table headers in German
**Professional Terminology**: Verkaufszahlen, Retourenquote, Umsatzanalyse, Produktkategorien
**Data Context**: Date ranges prominent, data source indicated, last update timestamp
**Actionable Insights**: Each analysis section includes interpretation guidelines

## Images

**Hero Section**: Full-width gradient background (no image) with centered messaging
- Gradient overlay: from-primary/20 to-secondary/10
- Animated data visualization preview (abstract chart shapes)
- Professional tool illustration optional as decorative element

**Placeholder States**: 
- Empty upload zone: Icon-based illustration (document with upload arrow)
- Loading states: Skeleton screens matching table structure
- No data states: Minimalist icon with instructive text

## Accessibility & Quality

- Dark mode optimized throughout (no light mode variant needed)
- WCAG AAA contrast for all data text
- Color coding supplemented with icons and text labels
- Keyboard navigation for all interactive elements
- Screen reader labels for data visualizations
- Responsive tables with horizontal scroll, sticky columns on mobile