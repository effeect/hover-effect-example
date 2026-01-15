# Hover Effect Example

![Gif](extra/HoverEffectGif.gif)

A simple component example that showcases the power of just a little css.

The trick is to simple create a wrapper component like so :

```js
import React from "react";
import styles from "./HoverEffect.module.css";

const HoverEffect = ({ children }) => {
  return <div className={styles.hoverEffect}>{children}</div>;
};

export default HoverEffect;
```

And make the CSS do the following :

```css
/* Simple CSS trick to make it look like the button is moving up when hovered */
.hoverEffect {
  transition: transform 0.3s ease;
}

.hoverEffect:hover {
  transform: translateY(-10px);
  /* Uncomment below to have it go sideways instead of up and down*/
  /* transform: translateX(-10px); */
}
```

If you navigate to the example component, you can see how this works :

```jsx
// Example component that uses the HoverEffect
const ExampleComponent = () => {
  return (
    <>
      <div className="title">Buttons with Hover Effect</div>
      <div className="mb-4"></div>
      <div className="buttons is-centered">
        {/* Wrap the component you want to have this effect by simply wrapping it
            - Note that you can achieve the same effect by using the individual CSS
        */}
        <HoverEffect>
          <button class="button is-white">One</button>
        </HoverEffect>
        <HoverEffect>
          <button class="button is-white">Two</button>
        </HoverEffect>
        <HoverEffect>
          <button class="button is-white">Three</button>
        </HoverEffect>
      </div>
      <div className="mb-4"></div>
      <HoverEffect>
        <div className="box is-light">
          <div className="content is-medium">
            <p>This is a paragraph with hover effect</p>
          </div>
        </div>
      </HoverEffect>
    </>
  );
};

export default ExampleComponent;
```

# Many Thanks to the following :

This brief snippet uses the following :

- React (made with create react app)
- Bulma (not needed but used to show what can be done)
- Bulma Button documentation : https://bulma.io/documentation/elements/button/
