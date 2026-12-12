# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview
This is my solution to the Product preview card component challenge on Frontend Mentor.
### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Desktop Design](./design/desktop-design.jpg)
![Desktop Design Active State ](./design/active-states.jpg)
![Mobile Design  ](./design/mobile-design.jpg)




### Links

- Live Site URL: [live site URL here](https://rahuljauhari2.github.io/product/)



### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

What I learned: "In this project, I learned how to use the <picture> tag for responsive images, how to center elements with Flexbox, and how to use :root variables in CSS."

```html
<picture>
          <source media="(min-width:660px)"
          srcset="./images/image-product-desktop.jpg" >
        <img
          src="./images/image-product-mobile.jpg"
          alt="Gabrielle Essence Eau De Parfum"
        />
        </picture>
```
```css
@media (min-width: 768px) {
    article {
        width: 640px;
        display: grid;
        grid-template-columns: 1fr 1fr ;
    }
    p {
        margin-top: calc(var(--space) * 2 ) ;
    }

}
```



## Author

- Website - [Rahul jauhari](https://rahuljauhari2.github.io/social-links-profile)
- Frontend Mentor - [@RahulJauhari2](https://www.frontendmentor.io/profile/RahulJauhari2)
- Twitter - [@Rahul_jauhari87](https://x.com/Rahul_jauhari87)


T
