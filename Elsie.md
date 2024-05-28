# Playwright

## Commands

Permet d'afficher l'UI Mode et de générer le code d'après le parcours utilisateur.
```bash
npx playwright codegen [SITE]
```

Permet d'afficher l'UI Mode et voir les différentes étapes des tests.
```bash
npx playwright --headed
```

## Examples

```js
test.describe('description', async () => {
  test.beforeEach(async ({page}) => {
    await page.goto('https://www.wikipedia.org/');
    await page.locator('strong:has-text("Français")').click();
  });

  test('get Raton Laveur', async ({page}) => {
    await page.locator('[placeholder="Rechercher sur Wikipédia"]').click();
    await page.keyboard.type('raton laveur');
    await page.keyboard.press('Enter');
    await expect(page.locator('h1').first()).toHaveText(/Raton Laveur/);
  });
});```