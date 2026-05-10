# PDFMaster Tools

A modern, fast, SEO-optimized web application for simple PDF utilities with a clean and professional UI.

## Features

- **Merge PDF** - Combine multiple PDF files into one document
- **Split PDF** - Separate PDF pages or extract specific pages
- **Compress PDF** - Reduce PDF file size without losing quality
- **PDF to JPG** - Convert PDF pages to high-quality images
- **JPG to PDF** - Convert images to a single PDF document
- **Rotate PDF** - Rotate PDF pages to the correct orientation
- **Delete Pages** - Remove unwanted pages from PDF files

## Tech Stack

- **Next.js 15** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Reusable UI components
- **Framer Motion** - Smooth animations
- **pdf-lib** - PDF processing in the browser
- **react-dropzone** - Drag-and-drop file uploads
- **Lucide React** - Beautiful icons
- **Sonner** - Toast notifications

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Extract the zip file and navigate to the project directory:

```bash
cd pdfmaster
```

2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

The static export will be generated in the `out` directory, ready for deployment.

## Deployment

This project is configured for static export and can be deployed to:

- **Vercel** - Connect your GitHub repo and deploy instantly
- **Netlify** - Drag and drop the `out` folder or connect via Git
- **Cloudflare Pages** - Connect your repo for automatic deployments

## SEO & AdSense Ready

The application includes:

- Optimized meta titles and descriptions for every page
- Open Graph tags for social sharing
- Structured SEO content sections targeting keywords:
  - free PDF merge tool
  - split PDF online
  - compress PDF free
  - merge PDF files
  - online PDF editor
- Ad placeholder components for:
  - Top banner ads
  - Sidebar ads
  - In-content ads
- robots.txt and sitemap pages
- Clean, policy-safe design

## File Structure

```
pdfmaster/
├── app/
│   ├── page.tsx              # Landing page
│   ├── layout.tsx            # Root layout with SEO metadata
│   ├── globals.css           # Global styles
│   ├── merge/
│   │   └── page.tsx           # Merge PDF tool
│   ├── split/
│   │   └── page.tsx           # Split PDF tool
│   ├── compress/
│   │   └── page.tsx           # Compress PDF tool
│   ├── pdf-to-jpg/
│   │   └── page.tsx           # PDF to JPG converter
│   ├── jpg-to-pdf/
│   │   └── page.tsx           # JPG to PDF converter
│   ├── rotate/
│   │   └── page.tsx           # Rotate PDF tool
│   ├── delete-pages/
│   │   └── page.tsx           # Delete pages tool
│   ├── about/
│   │   └── page.tsx           # About page
│   ├── contact/
│   │   └── page.tsx           # Contact page
│   ├── privacy/
│   │   └── page.tsx           # Privacy policy
│   ├── terms/
│   │   └── page.tsx           # Terms of service
│   ├── sitemap/
│   │   └── page.tsx           # HTML sitemap
│   └── not-found.tsx          # 404 page
├── components/
│   ├── navbar.tsx             # Sticky navigation
│   ├── footer.tsx             # Site footer
│   ├── theme-provider.tsx     # Dark mode provider
│   ├── hero-section.tsx       # Landing hero
│   ├── tools-section.tsx      # Tools grid
│   ├── features-section.tsx   # Features showcase
│   ├── seo-content-section.tsx # SEO content
│   ├── dropzone.tsx           # File upload component
│   ├── file-list.tsx          # File list with reordering
│   ├── ad-placeholder.tsx     # Ad space component
│   └── ui/                    # shadcn/ui components
│       ├── button.tsx
│       ├── card.tsx
│       ├── progress.tsx
│       ├── skeleton.tsx
│       └── sonner.tsx
├── lib/
│   ├── utils.ts               # Utility functions
│   └── pdf-utils.ts           # PDF processing functions
├── public/
│   ├── robots.txt             # Search engine directives
│   └── site.webmanifest       # PWA manifest
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
└── next.config.js
```

## Browser-Based Processing

All PDF operations are performed locally in the browser using `pdf-lib`. This means:

- Your files never leave your device
- No server infrastructure needed
- Complete privacy and security
- Works offline after initial load
- No file size limits (browser memory dependent)

## Customization

### Colors
Edit `tailwind.config.ts` to customize the color palette:

```typescript
colors: {
  primary: {
    50: "#eff6ff",
    // ... customize as needed
  },
}
```

### Ad Placements
Replace `<AdPlaceholder />` components in any page with your actual ad code:

```tsx
// Example: Google AdSense
<div className="ad-container">
  <ins className="adsbygoogle"
    style={{ display: "block" }}
    data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
    data-ad-slot="XXXXXXXXXX"
    data-ad-format="auto"
  />
</div>
```

### SEO Keywords
Update the `keywords` array in `app/layout.tsx` metadata to target different search terms.

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

For questions or issues, please contact support@pdfmaster.tools
