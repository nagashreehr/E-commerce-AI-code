# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # Dev server at http://localhost:4200
npm run build      # Production build → dist/ecommerce/
npm run watch      # Dev build with watch mode
npm test           # Unit tests via Karma/Jasmine
```

To run a single test file:
```bash
npx ng test --include='**/cart/*.spec.ts'
```

## Architecture

**Stack:** Angular 15, TypeScript, SCSS, Angular Material 15, RxJS 7, ngx-spinner, ngx-toastr, ngx-pagination.

**Feature modules** under `src/app/modules/`: `home`, `details`, `cart`, `favourite`, `products`, `login`, `sign-up`. Each owns its own component, routing module, and (for products) sub-components.

### Routing

- Default route redirects `/` → `/login`
- Login and SignUp pages render without a layout wrapper
- All authenticated pages render inside `FullLayoutComponent` (`layouts/full-layout/`), which composes `HeaderComponent` and `SideNavComponent`
- Routes: `/login`, `/signUp`, `/home`, `/details/:id`, `/cart`, `/favourite`, `/products`, `/products/add-product`, `/products/add-product/:id`
- **Note:** Modules are both imported eagerly in `app.module.ts` AND lazy-loaded in routing — this is existing technical debt; do not fix it without considering the impact.

### HTTP & Auth

- `ApiService` (`modules/home/components/shared/api.service.ts`) is the single HTTP client — all requests go through `postRequest()`, `getRequest()`, `putRequest()`, `deleteRequest()`, `getRequestById()`
- `getRequest()` triggers the ngx-spinner; other methods do not — this is inconsistent but intentional in current usage
- Base URL is read from `src/environment/environment.ts` (`environment.base_url`) — currently an empty string, making calls relative; set this before running against a real backend
- `HttpconfigInterceptor` (`modules/home/components/shared/interceptor/httpconfig.interceptor.ts`) attaches `Authorization: Bearer <token>` to every request and manages spinner lifecycle via `finalize()`
- There is a duplicate, unused interceptor at `src/app/modules/httpconfig.interceptor.ts` — ignore it
- `SharedService` (`modules/home/components/service/shared.service.ts`) stores the JWT token in both memory and `sessionStorage`; token is cleared on browser close

### State

`BookService` (`modules/home/components/shared/book.service.ts`) is the in-memory store for the product list, cart, and favourites. It holds a `books` array (seeded from `data.ts`) and mutates it directly via `updateFavourite(id, status)` and `updateCart(id, status)`. Cart count is broadcast app-wide via a `Subject<number>` (`subject$`), which `HeaderComponent` subscribes to in order to update the badge.

**Data flow for cart/favourite actions:**
1. `CardComponent` calls `BookService.updateCart()` / `BookService.updateFavourite()` to mutate state
2. `BookService.setCartCount()` emits on `subject$`
3. `HeaderComponent` receives the count update and re-renders the badge
4. `CartComponent` / `FavouriteComponent` call `BookService.CartBooks()` / `BookService.FavouriteBooks()` which filter the mutated array

Static product data lives in `modules/home/components/shared/data.ts` (8 hardcoded books, images from Amazon CDN). Some components also fetch from the API — the two data sources are not reconciled.

### Products module

`products/` is the admin CRUD interface for books. It contains three sub-components:
- `list-products/` — paginated list with edit (navigates to `add-product/:id`) and delete (opens `DeleteProductComponent` as a Material dialog)
- `add-product/` — reactive form supporting create (POST) and edit (PUT, id from route param); handles image upload via `FileReader` and sends `FormData`
- `delete-product/` — confirmation dialog, receives book data via `MAT_DIALOG_DATA`

### Key cross-cutting files

| File | Purpose |
|------|---------|
| `src/environment/environment.ts` | API base URL — **must be set** for real API calls |
| `app/materials/materials.module.ts` | Central Angular Material imports barrel |
| `app/app-routing.module.ts` | Top-level lazy-load route definitions |
| `modules/home/components/shared/api.service.ts` | All HTTP calls |
| `modules/home/components/shared/book.service.ts` | In-memory state + cart Subject |
| `modules/home/components/shared/interceptor/httpconfig.interceptor.ts` | Auth header + spinner |
| `modules/home/components/service/shared.service.ts` | Token storage |
| `modules/home/components/shared/data.ts` | Static seed data |

### Expected API endpoints

```
POST   /books/login
POST   /books/signUp
GET    /books
GET    /books/:id
POST   /books
PUT    /books/:id
DELETE /books/:id
```

Login response is expected to contain a token stored via `SharedService.setToken()`. Password validation in the login form enforces 8–10 characters.
