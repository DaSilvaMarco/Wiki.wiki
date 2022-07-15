## Rules

Mobile first !

Use [NormalizeCSS](https://necolas.github.io/normalize.css/) (reset the css for all the navigators)

Use sass or scss, encapsulate children in parent (for no conflict), name in kebab-case, name of the component first.
HTML : 
```html
<section className="home-section">
  <div className="home-background">
  </div>
</section>
```
CSS :
```css
.home-section {
  width: 100%;
  
  .home-background {
    background-color: white;
  }
}
```
Import the file in main.scss with is linked in 'index.js'
```css
@import '~${RELATIVE_PATH}';
```
## Responsive
Define width with pixel.
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```
Breakpoints :
```css
sm: up to 640px // => @media (min-width: 640px) {...}
md: from 768px // => @media (min-width: 768px) {...}
lg: from 1024px // => @media (min-width: 1024px) {...}
xl: from 1280px // => @media (min-width: 1280px) {...}
xxl: from 1536px // => @media (min-width: 1536px) {...}
```

Responsive with mixins.
```css
  $phone: 768px;

  @mixin phone {
    @media (min-width: #{$phone - 1px} ) {
      @content;
    }
  }
```

How to use.
```css
    .section {
      background-color: orange;
      height: 80vh;
      width: 100%;

      @include phone {
        background-color: red;
      }
    }
```

## Sass

Install sass.
```bash
npm install -g sass
```

Compile css with scss.
```bash
sass --watch input.scss output.css OR sass --watch repo/file:repo/repo/file
```
Defining variables.
```bash
$font-stack: Helvetica, sans-serif;
$primary-color: #333;
```

## Tailwind
how to install for react:
https://tailwindcss.com/docs/guides/create-react-app


