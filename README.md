# 3D Pokémon GO Slider

A stunning 3D image slider created using only HTML and CSS, featuring Pokémon characters in an animated circular carousel. This project demonstrates advanced CSS techniques including 3D transformations, animations, and responsive design.

## Domain

Click here <a href="https://sondosalkhawaja.github.io/3D-Image-Slider-2.0/">3D Pokémons</a> to see the full project (Best shown on Desktops).


## Features

- **Pure CSS 3D Animation**: No JavaScript required - uses CSS 3D transforms and keyframe animations
- **Responsive Design**: Adapts to different screen sizes with media queries
- **Circular Carousel**: Pokémon images rotate in a 3D circle with perspective
- **Custom Fonts**: Uses ICA Rubrik and Poppins fonts from CDN
- **Cross-browser Compatible**: Works on modern browsers
- **Performance Optimized**: Smooth animations with CSS hardware acceleration

## Technologies Used

- HTML5
- CSS3 (3D Transforms, Animations, Variables, Flexbox)
- Google Fonts (ICA Rubrik, Poppins)

## Project Structure
```
3D-Image-Slider /
│
├── index.html
├── style.css
├── images/
│ ├── pokemon_1.jpg 
│ ├── pokemon_2.jpg
│ ├── ...
│ ├── pokemon_10.jpg
│ ├── bg.png 
│ ├── model.png 
│ └── favicon.jpeg 
└── README.md 
```

## Setup Instructions

1. Clone or download the project files
2. Ensure all image files are in the <a href="https://github.com/sondosalkhawaja/3D-Image_Slider-2.0/tree/main/images">images</a> directory
3. Open <a href="https://github.com/sondosalkhawaja/3D-Image_Slider-2.0/blob/main/index.html">index.html</a> in a web browser
4. No build process or dependencies required!

## How It Works

The 3D slider uses CSS custom properties (`--quantity` and `--position`) to calculate the positioning of each Pokémon image around a circular path. The `transform-style: preserve-3d` and `perspective` properties create the 3D effect, while the `@keyframes autoRun` animation rotates the entire carousel.

### Key CSS Features:

- **3D Transforms**: `rotateY()`, `translateZ()`, and `perspective()`
- **CSS Variables**: Custom properties for dynamic calculations
- **Keyframe Animations**: Smooth continuous rotation
- **Responsive Breakpoints**: Mobile-first responsive design

## Customization

### Adding More Images

1. Add new `<div class="item">` elements to the slider
2. Update the `--quantity` value on the `.slider` element
3. Add corresponding image files to the <a href="https://github.com/sondosalkhawaja/3D-Image_Slider-2.0/tree/main/images">images</a> directory

### Modifying Animation

Adjust the animation duration in the CSS:
```css
animation: autoRun 20s linear infinite; /* Change 20s to desired duration */
```

### Changing Colors

Modify the color variables in the CSS:
```css
.banner .content h1{
    color: #d11d17; /* Change main text color */
}
```

## Browser Compatibility

- Chrome 36+

- Firefox 16+

- Safari 9+

- Edge 79+

## Credits

<b>Creator</b>: <a href="https://github.com/sondosalkhawaja">Sondos Alkhawaja</a>

<b>Fonts</b>: ICA Rubrik, Poppins (via CDN)

<b>Inspiration</b>: <a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwici_vs8saQAxUFUaQEHa8TFMMQFnoECDUQAQ&url=https%3A%2F%2Fpokemongo.com%2F&usg=AOvVaw1SIFcWSia8-Hn1vIoNT_9P&opi=89978449">Pokémon GO</a>

## License

This project is open source and available under the MIT License.

## Note

Note: This project is for educational purposes and demonstrates advanced CSS techniques. <a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwici_vs8saQAxUFUaQEHa8TFMMQFnoECDoQAQ&url=https%3A%2F%2Fwww.pokemon.com%2Fus&usg=AOvVaw0zPhdZie8jAQ8Vm_qj1rGb&opi=89978449">Pokémon</a> is a trademark of <a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiw6fbF88aQAxX9APsDHd1SDB4QFnoECCAQAQ&url=https%3A%2F%2Fwww.nintendo.com%2Fus%2F%3Fsrsltid%3DAfmBOooRqWWd0XBa4AIiSTtX40fiT99eDtOjeQi8FiEGjXfdB2ABXNNP&usg=AOvVaw0-8pW67H86DyW75-YTJdZS&opi=89978449">Nintendo</a>/Creatures Inc./GAME FREAK inc.
