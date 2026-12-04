# TrackSense

TrackSense is a railway inspection web application for recording rail footage, associating recordings with GPS coordinates, and testing computer-vision-based crack detection.

The application is built with React, TypeScript, Vite, Tailwind CSS, shadcn/ui, and Supabase. It also integrates a Roboflow object-detection model for image-level crack detection.

## Features

- Email/password authentication with Supabase Auth
- Protected application routes for authenticated users
- Recording from a browser camera or compatible IP camera stream
- Live GPS tracking with accuracy reporting
- CSV GPS logs synchronized to recording duration
- Video and GPS-log uploads to Supabase Storage
- Processing queue record creation in Supabase
- Standalone image upload and crack-detection testing
- Bounding-box rendering over detected crack regions
- Responsive UI using shadcn/ui and Tailwind CSS

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite
- **Routing:** React Router
- **State and data:** TanStack React Query
- **UI:** Tailwind CSS, shadcn/ui, Radix UI, Lucide icons
- **Backend services:** Supabase Auth, Storage, PostgreSQL, and Edge Functions
- **AI detection:** Roboflow hosted inference API
- **Deployment tooling:** Lovable-compatible Vite configuration

## Application Flow

1. A user creates an account or signs in.
2. The recording page requests camera access and optionally starts GPS tracking.
3. The app records video from a local camera or streams an IP camera through the Supabase proxy.
4. On stop, the app creates a WebM recording and a per-second CSV GPS log.
5. Video and GPS data are uploaded to Supabase Storage.
6. A `video_frames` record is created with a `Queued` status for later processing.
7. The model-test page uploads an image to Roboflow and displays predictions with bounding boxes.

## Routes

| Route | Access | Description |
| --- | --- | --- |
| `/` | Public layout | Project landing page |
| `/login` | Public | Sign in |
| `/signup` | Public | Create an account |
| `/record` | Authenticated | Camera/IP camera recording and GPS logging |
| `/dashboard` | Authenticated | Dashboard |
| `/model-test` | Authenticated | Individual image crack detection |
| `/process` | Authenticated | Processing workflow route |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm, Bun, or another compatible package manager
- A Supabase project
- A Roboflow API key and deployable model
- Camera and location permissions in the browser

### Installation

```bash
git clone https://github.com/dhanushd07/finalrail1.git
cd finalrail1
npm install
```

### Environment Variables

Create or update `.env` in the project root:

```dotenv
VITE_SUPABASE_PROJECT_ID=your-project-id
VITE_SUPABASE_PUBLISHABLE_KEY=your-supabase-anon-key
VITE_SUPABASE_URL=https://your-project.supabase.co
```

The current source also contains a generated Supabase client and Roboflow configuration. For a portable deployment, move both integrations to environment variables and rotate any credentials that may have been committed to source control.

Example `src/integrations/supabase/client.ts` setup:

```typescript
const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseKey = import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY;

export const supabase = createClient<Database>(supabaseUrl, supabaseKey);
```

### Run Locally

```bash
npm run dev
```

Vite normally serves the application at `http://localhost:5173`.

### Build

```bash
npm run build
npm run preview
```

### Lint

```bash
npm run lint
```

## Supabase Setup

The application expects Supabase resources for authentication and recording storage.

- Enable email/password authentication.
- Configure the `videos` and `gps-logs` storage buckets.
- Create the `video_frames` table used by `createVideoRecord`.
- Apply the migration in `supabase/migrations/` to enable row-level security for `video_frames`.
- Deploy `supabase/functions/ip-camera-proxy` if IP camera support is required.

The included migration allows authenticated users to insert and manage only rows whose `user_id` matches their Supabase authentication UID.

### IP Camera Edge Function

The `ip-camera-proxy` function proxies HTTP and HTTPS camera streams to avoid browser CORS restrictions.

Deploy it from the Supabase CLI:

```bash
supabase functions deploy ip-camera-proxy
```

Provide the stream URL with a query parameter:

```text
https://your-project.supabase.co/functions/v1/ip-camera-proxy?url=<encoded-camera-stream-url>
```

Supported input protocols are HTTP and HTTPS. Authentication-protected camera streams may require additional function configuration.

## Roboflow Configuration

Crack detection uses a hosted Roboflow inference endpoint in `src/lib/video/crackDetection.ts`. The API key and model name should be moved to environment variables before production use:

```dotenv
VITE_ROBOFLOW_API_KEY=your-api-key
VITE_ROBOFLOW_MODEL_ID=your-workspace/your-model
VITE_ROBOFLOW_MODEL_VERSION=15
```

## Project Structure

```text
.
├── public/                  # Public static assets
├── src/
│   ├── components/
│   │   ├── auth/            # Authentication guards
│   │   ├── layout/          # Application shell and navigation
│   │   ├── processing/      # Processing-related UI
│   │   ├── recording/       # Camera and recording components
│   │   └── ui/              # shadcn/ui primitives
│   ├── contexts/            # Authentication context
│   ├── hooks/               # Camera, GPS, recording, and upload hooks
│   ├── integrations/
│   │   └── supabase/        # Generated Supabase client and types
│   ├── lib/
│   │   ├── video/           # Frames, GPS, canvas, and detection utilities
│   │   ├── supabase.ts      # Supabase storage/database helpers
│   │   └── videoProcessing.ts
│   ├── pages/               # Application routes
│   └── types/               # Shared TypeScript types
├── supabase/
│   ├── functions/           # IP camera proxy Edge Function
│   └── migrations/          # Database row-level-security migration
├── package.json
└── vite.config.ts
```

## Browser Permissions

TrackSense works best in a secure browser context (`https://` or `localhost`) because:

- Camera access generally requires HTTPS or localhost.
- Geolocation availability and accuracy depend on browser/device support.
- IP camera feeds must be reachable from the deployed Edge Function.

## Known Considerations

- Recordings are limited to 50 MB by the upload hook.
- The detector should not be treated as a safety-critical inspection result without validation.
- Local API credentials and keys currently present in source files should be rotated and migrated to environment variables.
- Video processing and dashboard functionality may require additional backend implementation and storage policies.
- The Supabase migration enables RLS but does not create the `video_frames` table or storage policies; configure those resources separately.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Run `npm run lint` and `npm run build`.
5. Open a pull request with a clear description.

## License

No license has been specified for this repository. Add a `LICENSE` file before redistributing the project as open source.
