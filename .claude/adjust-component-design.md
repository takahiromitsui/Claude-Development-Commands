# Adjust Component Design Command

## Usage

```bash
# With component name and Figma URL
adjust-component-design <component-name> <figma-url>

# Examples:
adjust-component-design button https://www.figma.com/design/...
adjust-component-design input https://www.figma.com/design/...
```

## Default Figma URL

https://www.figma.com/design/0NLSpCRFxHOilZJoISx0k9/AirCloset-MENS?node-id=226-7090&t=vPSWM5YRwKQKZeJT-1

## Command Purpose

This command adjusts existing shadcn/ui components to match Figma designs. All basic shadcn/ui components are already installed, so this focuses on styling adjustments rather than component implementation.

## Command Behavior

### Step 1: Identify Component

- User specifies which existing shadcn/ui component to adjust (button, input, card, etc.)
- Component location: `apps/web/components/ui/[component-name].tsx`
- Read the existing component to understand its structure

### Step 2: Analyze Figma Design

- If Figma URL is provided, use it to analyze the component design
- If no URL provided, use the default Figma URL above
- Use Figma MCP to extract component specifications:
  - Visual structure and layout
  - Colors (hex values, RGB)
  - Typography and spacing
  - Interactive states (hover, active, disabled, focus)
  - Variants and sizes

### Step 3: Map Colors Using Priority System

**IMPORTANT: Follow this color priority when styling:**

#### Priority 1: Semantic Colors (Tailwind Utility Mappings)

Use these first as they provide consistent theming and semantic meaning:

- `background` / `foreground` - Base page colors
- `primary` / `primary-foreground` - Primary actions/emphasis
- `secondary` / `secondary-foreground` - Secondary actions
- `muted` / `muted-foreground` - Subdued/background elements
- `accent` / `accent-foreground` - Accents and highlights
- `destructive` / `destructive-foreground` - Errors and destructive actions
- `card` / `card-foreground` - Card backgrounds
- `popover` / `popover-foreground` - Popover/dropdown backgrounds
- `border` - Border colors
- `input` - Input field backgrounds
- `ring` - Focus ring colors

**Example usage:**

```typescript
className = 'bg-primary text-primary-foreground hover:bg-primary/90';
className = 'bg-muted text-muted-foreground';
className = 'border-border focus:ring-ring';
```

#### Priority 2: Brand Colors

Use brand colors when semantic colors don't match the Figma design intent:

- `cream-*` (50-950) - Warm neutral backgrounds
- `navy-*` (50-950) - Dark text and emphasis
- `stone-*` (50-950) - Cool neutrals
- `terracotta-*` (50-950) - Warm accents
- `khaki-*` (50-950) - Natural tones
- `gold-*` - Metallic accents (if defined)
- `sage-*` - Soft greens (if defined)

**Example usage:**

```typescript
className = 'bg-cream-500 text-navy-900';
className = 'border-stone-300 hover:bg-terracotta-50';
```

#### Priority 3: Add New Colors (Last Resort)

Only add new colors to `apps/web/app/globals.css` if:

- Neither semantic nor brand colors match the Figma design
- The color represents a distinct design token needed across the app
- Follow existing patterns: define color scale (50-950) under `@theme inline`

### Step 4: Check Available Colors

Read `apps/web/app/globals.css` to see available colors:

- Project uses **Tailwind CSS v4** with `@theme inline` directive
- All color definitions are in the `@theme inline { }` block
- Colors are defined as CSS custom properties: `--color-[name]-[shade]`

**Note:** There is no `tailwind.config.ts` file - all configuration is in globals.css.

### Step 5: Adjust Component Styling

**Implementation guidelines:**

- Modify the existing component in `apps/web/components/ui/[component-name].tsx`
- Use semantic colors first, brand colors second
- Maintain accessibility (contrast ratios, focus indicators)
- Preserve component functionality and props interface
- Default to Server Component unless it requires client-side features
- Use TypeScript with proper prop types
- **Color classes:** Prefer Tailwind utility classes over arbitrary values
  - Good: `bg-primary`, `text-navy-900`, `border-stone-300`
  - Avoid: `bg-[#ffffff]`, `text-[var(--custom-color)]`

### Step 6: Create Component Variants (if needed)

If the Figma design shows multiple variants:

- Use `cva` (class-variance-authority) for variant management
- Define clear variant props
- Map each Figma variant to a code variant
- Example:

```typescript
import { cva, type VariantProps } from 'class-variance-authority';

const componentVariants = cva('base-classes', {
  variants: {
    variant: {
      default: 'bg-primary text-primary-foreground',
      secondary: 'bg-secondary text-secondary-foreground',
      outline: 'border-border bg-background',
    },
    size: {
      default: 'h-10 px-4 py-2',
      sm: 'h-9 px-3',
      lg: 'h-11 px-8',
    },
  },
  defaultVariants: {
    variant: 'default',
    size: 'default',
  },
});
```

### Step 7: Add New Colors (If Absolutely Necessary)

If you must add new colors to `apps/web/app/globals.css`:

1. Add them in the `@theme inline { }` block
2. Follow existing naming patterns:
   - Use descriptive names: `--color-[name]-[shade]`
   - Define full scale (50, 100, 200, ..., 950) if it's a primary color
   - Place near related colors
3. Document why the new color was needed
4. Example:

```css
@theme inline {
  /* Existing colors... */

  /* New accent color for specific design need */
  --color-accent-blue-500: #3b82f6;
  --color-accent-blue-600: #2563eb;
}
```

### Step 8: Quality Check

Run before committing:

```bash
volta run pnpm lint
volta run pnpm format
```

## Output

Provide summary including:

- Component adjusted: `apps/web/components/ui/[name].tsx`
- Figma design reference used
- **Color mapping decisions:**
  - Which semantic colors were used and why
  - Which brand colors were used and why
  - If new colors were added, explain the rationale
  - Map Figma colors to final implementation colors
- Style changes made (typography, spacing, borders, shadows)
- Variants created (if any)
- Accessibility considerations
- Usage example with new styling

## Notes

- All shadcn/ui components are already installed - focus on styling adjustments
- Prioritize semantic colors for consistent theming
- Use brand colors for design-specific needs
- Only add new colors as a last resort
- Maintain component functionality and accessibility
- Test all interactive states (hover, focus, active, disabled)
