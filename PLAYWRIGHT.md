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

Permet d'afficher la trace du test dans une page html
```bash
npx playwright --reporter=html
```

## Examples

Utiliser test.only permet de faire jouer cet unique test
```js
  test.only(async ({page}) => {
    await page.goto('https://www.wikipedia.org/');
    await page.locator('strong:has-text("Français")').click();
  });
```

Exemple d'un groupe de tests avec test.beforeEach() qui est joué à chaque début de test
```js
test.describe('description', async () => {
  test.beforeEach(async ({page}) => {
    await page.goto('https://www.wikipedia.org/');
    await page.locator('strong:has-text("Français")').click();
  });

  test('get Raton Laveur', async ({page}) => {
    await page.locator('[placeholder="Rechercher sur Wikipédia"]').click();
    await page.keyboard.type('raton laveur');
    await expect(page.locator('#searchform-suggestions')).toBeVisible();
    await page.keyboard.press('Enter');
    await expect(page.locator('h1').first()).toHaveText(/Raton Laveur/);
  });
});
```

Comment mocker certains appels
```js
test('how to mock', async () => {
  await page.route('**/api/comments*', route => route.fulfill({
    status: 200,
    body: [
      // mocker les informations nécessaires
    ],
  }));
})
```

## Notes

Ask for the playwright config file and add timeout and trace if 2 failures (see grafikart video for the setup)