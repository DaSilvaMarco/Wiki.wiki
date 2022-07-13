## Rules


Always encapsulate the children class in the parent for no conflict.
HTML : 
```html
<section className="section">
  <div className="background">
  </div>
</section>
```
CSS :
```css
.section {
  width: 100%;
  
  .background {
    background-color: white;
  }
}
```
