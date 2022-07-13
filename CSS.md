## Rules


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