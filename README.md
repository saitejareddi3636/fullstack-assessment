README

I reviewed the application and tested the main flows like category selection, subcategory filtering, product search, and loading states. During testing I found several issues in the frontend logic inside `app/page.tsx`. Below is a summary of the bugs I identified, how I fixed them, and why I chose those solutions.

Bug 1: Subcategory dropdown not filtered by selected category

Issue  
When a category was selected, the subcategory dropdown still showed subcategories from all categories.

Cause  
The frontend was calling `/api/subcategories` without sending the selected category. The backend already supported filtering using `?category=` but the frontend never used it.

Fix  
I updated the request to include the category parameter:  
`/api/subcategories?category=${encodeURIComponent(selectedCategory)}`

Reason  
Since the backend already had filtering logic, the correct solution was simply to pass the selected category from the frontend.

---

Bug 2: No way to return to “All Categories” or “All Subcategories”

Issue  
After selecting a category or subcategory, there was no way to return to the default “All” state from the dropdown. The Clear Filters button set the state to undefined but the UI still showed the previous value.

Cause  
Radix UI Select requires a string value and does not properly clear when the value becomes undefined.

Fix  
I added special placeholder values (`__all_categories__` and `__all_subcategories__`) as selectable options in the dropdown. When selected, these values map back to `undefined` in the state.

Reason  
This keeps the component controlled and ensures the UI correctly reflects the cleared state.

---

Bug 3: Search race condition showing incorrect results

Issue  
When typing quickly in the search field, sometimes unrelated products appeared.

Cause  
Each keystroke triggered a new request. If an earlier request finished after a later one, it overwrote the correct results.

Fix  
I added an `AbortController` so that whenever a new request starts, the previous request is cancelled.

Reason  
This guarantees that only the most recent request updates the UI.

---

Bug 4: Search sending too many requests

Issue  
Typing a word like “camera” triggered multiple requests (`c`, `ca`, `cam`, etc.).

Cause  
The search value was directly used in the effect dependency, causing a fetch on every keystroke.

Fix  
I added a 300ms debounce using a `debouncedSearch` state variable. The fetch now runs only after the user pauses typing.

Reason  
Debouncing reduces unnecessary network requests and improves performance.

---

Bug 5: Loading spinner stuck if request fails

Issue  
If the API request failed (for example when offline), the loading spinner never stopped.

Cause  
`setLoading(false)` was only called in the success path.

Fix  
I moved `setLoading(false)` to a `.finally()` block so it runs whether the request succeeds or fails.

Reason  
This guarantees the loading state is always reset.

---

Bug 6: Missing HTTP error validation

Issue  
If the API returned a 4xx or 5xx response, the UI treated the response as valid data.

Cause  
The code called `res.json()` without checking `res.ok`. The Fetch API does not automatically throw errors for HTTP failures.

Fix  
I added checks like:

`if (!res.ok) throw new Error("Failed to fetch data")`

before parsing the JSON response.

Reason  
This ensures server errors are handled properly and invalid data is not pushed into application state.

---

Improvements made

- Improved reliability of search results
- Reduced unnecessary API calls
- Fixed dropdown UX issues
- Added proper HTTP error handling
- Ensured loading states always reset correctly

All fixes were implemented with minimal changes and without adding external dependencies.