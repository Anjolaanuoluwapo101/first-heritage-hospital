# First Heritage Hospital

A landing site for First Heritage Hospital in Mushin, Lagos: a HEFAMAA-accredited, 24-hour hospital with premium private wards, an in-house pharmacy and standby power.

## Pages

- **Home:** the hospital, its 24-hour service and its infrastructure.
- **Services:** outpatient, maternity and antenatal care, paediatrics, laboratory and diagnostics, general surgery.
- **Wards:** premium ward rooms and their specification.
- **Contact:** a validated enquiry form with service selection.

## Tech stack

Vite 5, React 18, TypeScript, Tailwind CSS 3, shadcn/ui, React Router, React Query, Framer Motion, Embla carousel, Recharts. It includes a custom video player and Vitest for tests.

## Getting started

```bash
npm install
npm run dev        # local dev server
npm run build      # production build into dist/
npm run preview
npm test
```

## Project structure

```
src/
  pages/        Index, Services, Wards, Contact, NotFound
  components/   SiteLayout, SiteHeader, SiteFooter, BrandLogo, CustomVideoPlayer
  assets/       facility photos
public/media/   videos and static media
```
