# Guest Booking List

A small **React** app that turns guest bookings into a **day-by-day occupancy list**.

Enter a guest name with check-in and check-out dates. The app expands each stay into one entry per date, counting both the check-in and check-out days. If guests overlap on the same date, their names are merged into one entry, and the list is sorted by date.

## How it works

1. **`Guest.js`** is the form with the guest name, check-in date and check-out date. The check-out picker won't allow a date before check-in.
2. **`BookingList.js`**:
   - `getDatesBetween()` expands a booking into every date from check-in to check-out.
   - Each new booking is merged with the existing list using `reduce()`, grouped by date. Guests on the same date appear as one comma-separated entry.
   - The final list is sorted in date order.

Example: Alice books 1–3 Jan, then Bob books 2–4 Jan. The list shows:

| Date | Guests |
|---|---|
| 1 Jan | Alice |
| 2 Jan | Bob, Alice |
| 3 Jan | Bob, Alice |
| 4 Jan | Bob |

## Tech stack

- React 18 (hooks: `useState`, `useEffect`)
- Create React App (`react-scripts`)
- Jest, with Enzyme snapshot-test experiments (`SampleTest`)

## Getting started

```bash
npm install
npm start            # http://localhost:3000
```

| Script | Description |
|---|---|
| `npm start` | Start the development server |
| `npm test` | Run tests in watch mode |
| `npm run build` | Build for production into `build/` |

## Other files

- `src/SampleTest.js` and `SampleTest.test.js`: practice with Jest and Enzyme snapshot testing.
- `src/Chrome.js`: a freeCodeCamp functional-programming exercise that models browser windows and tabs.
