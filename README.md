# Mini E-commerce Dashboard

An admin dashboard for managing a small online store. It covers the whole
back-office flow: signing in, reviewing store activity, managing the product
catalogue and categories, and keeping an eye on registered users.

## Features

- **Authentication** — sign in, sign up, and email OTP verification. The app
  redirects unauthenticated visitors to the login page and keeps the session
  with a stored token.
- **Statistics** — a landing overview with this month's key numbers, a
  breakdown chart, and a comparison chart.
- **Products** — paginated product grid with sorting (latest, most expensive,
  cheapest), page-size control, and a modal for adding and editing products.
  Products can be deleted from the grid.
- **Categories** — a table of categories with a modal to create new ones.
- **Users** — a table of registered users with their name, email, address,
  activity status, and role.

## Pages

| Path | Purpose |
| --- | --- |
| `/` | Statistics overview (protected) |
| `/products` | Product list (protected) |
| `/products/category` | Category list (protected) |
| `/users` | User list (protected) |
| `/login` | Sign in |
| `/register` | Create an account |
| `/otp` | Verify the account with a one-time code |

## How it works

- All protected pages sit behind a shared layout with a sidebar and header.
- Data comes from a single backend API; requests carry the stored token, and
  lists refresh automatically after create, update, or delete actions.
- Successful actions show a short confirmation toast, and failed form
  submissions show the server's message inline.
- Unknown routes land on a not-found page, and loading states are shown while
  data is being fetched.
