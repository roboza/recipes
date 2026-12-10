# Robert's Recipes — rules for adding recipes

Robert sends recipes as a URL, pasted text, a share, or a photo. Add each one as a new entry in `recipes.json`, then commit and push to `main` (GitHub Actions deploys to Pages).

- Weights: the app always shows lb/oz as g/kg. Store quantities as written; the page converts.
- Steps with a stated cooking time get `min` (and a `lbl` like "10–12 min") so a timer appears.
- Don't invent servings or times. If servings are missing, use a sensible estimate, set `servesGuess: true` and say so in `notes`.
- Categories: give each recipe a `cats` list from Pasta, Meat mains, Seafood, Light dinner, Desserts (more than one is fine). Judge it from the dish itself: a heavy cream pasta is Pasta, not Light dinner. If a recipe fits none of the existing categories, suggest a new category name and ask Robert before adding it; once he agrees, add it to `CATS` in index.html.
- Images: try to save the recipe's photo into `images/<recipe-id>.jpg` and set `img` to that path. If the photo can't be downloaded, ask Robert to send it. In the meantime, point `img` at the source image URL if there is one.
