# Design Guidelines: Ahmed Fayez 3D Portfolio

## Design Approach
**Reference-Based with Custom 3D Enhancement**: Drawing inspiration from premium 3D portfolio sites like Bruno Simon's portfolio and Awwwards-winning interactive experiences, combined with the professional polish of Behance and Dribbble showcases. Focus on immersive 3D experiences while maintaining strong graphic design presentation.

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary)**
- Background Deep: `220 25% 6%` (rich navy-black)
- Background Mid: `220 35% 10%` (elevated surfaces)
- Background Card: `220 28% 12%` (card backgrounds)
- Primary Accent: `195 92% 68%` (vibrant cyan #61dafb)
- Secondary Accent: `280 65% 65%` (purple highlights for 3D elements)
- Text Primary: `220 10% 93%` (off-white)
- Text Muted: `220 8% 65%` (gray text)
- Glow Effects: Cyan with 30-50% opacity for 3D object edges

### B. Typography
- **Primary Font**: Poppins (300, 600, 700 weights via Google Fonts)
- **Headings**: 
  - H1: 3.5rem (desktop), 2.5rem (mobile), weight 700, letter-spacing: -0.02em
  - H2: 2.5rem (desktop), 2rem (mobile), weight 700
  - H3: 1.5rem, weight 600
- **Body**: 1rem (16px), weight 300, line-height: 1.6
- **CTA Buttons**: 1.1rem, weight 600, letter-spacing: 0.02em

### C. Layout System
**Spacing Scale**: Use Tailwind units: 2, 4, 8, 12, 16, 20, 24, 32
- Section padding: `py-20 md:py-32`
- Container max-width: `max-w-7xl`
- Card padding: `p-8`
- Grid gaps: `gap-8 md:gap-12`

**Grid Systems**:
- Portfolio: 3-column grid (desktop), 2-col (tablet), 1-col (mobile)
- Services: 4-column grid for service cards
- Timeline: Centered vertical layout with alternating left/right

## 3D Design Strategy

### Background 3D Scene
- **Particle System**: 2000+ floating geometric particles (triangles, spheres, cubes) in cyan and purple hues
- **Camera Movement**: Subtle parallax that responds to mouse movement (rotation: ±5 degrees)
- **Depth Layers**: Three layers of particles at different z-depths for parallax effect
- **Lighting**: Ambient light (0.4 intensity) + 2 point lights (cyan and purple) positioned at angles

### Hero Section 3D
- **Centerpiece**: Large rotating 3D wireframe logo/geometric shape (dodecahedron or custom "AF" letterforms)
- **Animation**: Slow continuous rotation (0.5 RPM) with scale pulse on hover
- **Material**: Wireframe with gradient shader (cyan to purple)
- **Particles**: Orbiting smaller particles around the central shape
- **Height**: 70vh for hero section

### Portfolio 3D Cards
- **Flip Animation**: Cards rotate 180° on Y-axis on hover, revealing project details
- **3D Depth**: Cards float 20px on hover with shadow enhancement
- **Front Face**: Project thumbnail image (full coverage), title overlay at bottom with gradient backdrop
- **Back Face**: Solid background with project description, tech stack, and subtle 3D icon
- **Hover States**: Glow effect around card edges (cyan), scale: 1.05

### About Timeline 3D
- **3D Line**: Vertical glowing cylinder connecting timeline points
- **Timeline Nodes**: 3D spheres that pulse when scrolled into view
- **Content Cards**: Floating cards that slide in from alternating sides
- **Interactive**: Nodes rotate slowly; clicking expands details

### Services 3D Display
- **Service Cards**: 3D boxes (180x180px) with perspective rotation on hover
- **Icons**: Custom 3D icons (floating in front of card surface)
- **Rotation**: rotateX(20deg) rotateY(20deg) on hover
- **Stacking**: Cards arranged in grid with subtle z-index layering

### Contact Map 3D
- **Globe Visualization**: Interactive 3D globe with location marker
- **Rotation**: Auto-rotating slowly; user can drag to spin
- **Connections**: Animated lines connecting to contact points
- **Integration**: Positioned above contact form as visual anchor

## Component Library

### Navigation
- **Style**: Fixed glassmorphism header (backdrop-blur-lg, bg-opacity 85%)
- **Height**: 60px
- **Logo**: Bold "Ahmed Fayez" (left), animated gradient text effect
- **Links**: Right-aligned, hover underline animation (cyan)
- **Mobile**: Hamburger menu slides from right, full-height overlay

### CTA Buttons
- **Primary**: Solid cyan background, dark text, rounded-full (30px radius)
- **Hover**: Background shift to lighter cyan, subtle scale: 1.05
- **On Images**: Add backdrop-blur-md and semi-transparent background

### Portfolio Cards
- **Dimensions**: Aspect ratio 4:3, min-height 320px
- **Shadow**: Multiple layers - base shadow + cyan glow (opacity 30%)
- **Images**: Full-cover with overlay gradient (bottom 30% to black)
- **Typography**: Title in bold, category tag in small caps

### Form Elements
- **Inputs**: Dark background (#1a1f36), rounded-lg (8px), focus: cyan glow shadow
- **Labels**: Above input, weight 600, 0.875rem
- **Textarea**: Min-height 120px
- **Submit**: Primary button style with full-width option

### Skill Bars
- **Container**: Dark background with rounded corners
- **Fill**: Animated gradient (cyan to purple), 20px height
- **Animation**: 2s ease-in fill on scroll into view
- **Labels**: Skill name + percentage displayed

### Testimonials
- **Layout**: Carousel with 3 visible slides (desktop), 1 (mobile)
- **Cards**: White/light text on dark card with left border accent (4px cyan)
- **Navigation**: Bottom-center dots (cyan)
- **Auto-play**: 5s intervals with smooth transitions

## Images

### Hero Section
**Large Background Image**: Professional workspace or abstract 3D design render behind hero text
- Placement: Full-width, positioned behind 3D logo element
- Treatment: 40% opacity overlay, blur effect in background
- Dimensions: 1920x1080 minimum

### Portfolio Project Thumbnails
Include actual project images for each portfolio item:
- **Advertising**: Campaign visuals (billboards, social media ads)
- **Logos**: Logo designs on mockups (business cards, signage)
- **YouTube Thumbnails**: Showcase of thumbnail designs
- **Web Design**: Website screenshots or mockups
- Format: High-quality JPG/PNG, 800x600px minimum
- Treatment: Slight gradient overlay at bottom for text legibility

### About Section
**Profile Photo**: Professional headshot of Ahmed Fayez
- Placement: Near timeline, circular crop with cyan border
- Dimensions: 300x300px
- Treatment: Subtle cyan glow effect

## Animation Guidelines

**Use Sparingly**:
- Scroll-triggered fade-ins for sections (0.6s duration)
- 3D object rotations (continuous, slow)
- Particle floating motions (random, subtle)
- Card hover states (0.3s transitions)

**Avoid**:
- Excessive page load animations
- Distracting background movements
- Auto-playing videos
- Parallax overuse

## Accessibility
- Maintain WCAG AA contrast ratios (cyan on dark: 7.2:1)
- All 3D elements have fallback 2D states for reduced-motion preference
- Focus indicators: 2px cyan outline with 2px offset
- Skip navigation link for keyboard users
- Form labels always visible

## Responsive Breakpoints
- Mobile: < 768px (single column, simplified 3D)
- Tablet: 768px - 1024px (2 columns)
- Desktop: > 1024px (full 3D experience, multi-column)

**Mobile 3D Optimization**:
- Reduce particle count by 60%
- Simplify 3D models (lower poly count)
- Disable auto-rotation on touch devices
- Touch gestures for 3D interaction