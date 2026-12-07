# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Keep presentation, business logic, and persistence in their existing tiers. Implement and verify the data contract first, then the API behavior that depends on it, and finally connect the UI to the API.

- Presentation tier decision: Use the shared API client for relative `/api` requests and keep route-specific rendering in React components. Each capability must expose accessible loading, empty, success, and error states; components must not access MongoDB or implement business rules.
- Logic tier decision: Keep request handling in Express routes and capability behavior in explicit service functions. Validate input and referenced records before writes, return deliberate 4xx responses for invalid input or missing users, and preserve the documented response shapes.
- Data tier decision: Define required fields, defaults, and relationships in Mongoose schemas. Seed stable demo records with upserts; preserve unrelated records and reconcile a seeded user's old team membership when moving that user.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and `minutes`; validate both IDs and confirm the referenced user and team exist before creating an activity. Store the corresponding user/team references, submitted activity details, computed points, and occurrence time; return invalid requests as 4xx rather than leaking Mongoose cast errors as 500s.
- Team management approach: List teams and create teams with the submitted name and mascot. Default members to an empty array, validate supplied member references, and reject a missing name with `400`.
- Leaderboard approach: Aggregate activity points by team, sort by total points descending, and assign ranks starting at 1. Return each entry with `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Find the user by email, use their fitness goal and recent activity to choose relevant workouts, and include a reason for each suggestion. Ensure the first suggestion's focus matches the user's goal or recent activity; return a deliberate 4xx if the user does not exist.

## Test plan

Run from the repository root in dependency order. A failure identifies a regression or incomplete behavior in the named tier:

1. `npm run test:data --prefix octofit-tracker/backend` — checks schema validation, defaults, relationships, and idempotent/non-destructive seeding. Failures point to the data contract or fixture persistence.
2. `npm run test:api --prefix octofit-tracker/backend` — checks activity and team CRUD validation, leaderboard ordering/ranks, and user-specific workout recommendations. Failures point to route/service behavior, validation, or response shape.
3. `npm test --prefix octofit-tracker/frontend` — checks API-driven rendering, workout request selection, and accessible loading, empty, and error states. Failures point to the shared client or presentation behavior.
4. `npm run build --prefix octofit-tracker/backend` — checks backend TypeScript compilation; failures indicate type or module errors in backend code.
5. `npm run build --prefix octofit-tracker/frontend` — checks frontend TypeScript compilation and Vite production bundling; failures indicate type, module, or bundling errors in the presentation tier.
