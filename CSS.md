## Rules


Always encapsulate the children class in the parent for no conflict. Class names has to be in kebab-case with the name of the component first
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
