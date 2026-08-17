# 🏢 Coworking Space — HTML & CSS Project

A responsive coworking space website built using **HTML and CSS**. This project was created as a hands-on way to strengthen my understanding of CSS layout, positioning, spacing, and visual styling.

## 📌 About the Project

In this project, I built a fictional **coworking space website** from scratch using HTML and CSS.

The main goal was not just to create a webpage, but to understand how different CSS properties work together to create a real-world website layout.

While building the project, I learned and practiced several important CSS concepts, including:

- Margins and spacing
- Padding
- Positioning
- `z-index`
- Flexbox
- Element alignment
- CSS backgrounds and colors
- Borders and border radius
- Shadows
- Image positioning
- Buttons and interactive styling
- Parent-child relationships in CSS

## 🛠️ Technologies Used

- **HTML5** — Used to structure the webpage and organize the different sections.
- **CSS3** — Used for layout, positioning, spacing, colors, typography, and visual design.

## 🎯 What I Learned

### 1. Margin

I learned how `margin` controls the **space outside an element**.

For example:

```css
.container {
    margin: 20px;
}
```

This creates space between the element and the elements surrounding it.

I also learned that margins can be controlled individually:

```css
margin-top
margin-right
margin-bottom
margin-left
```

Understanding margins helped me control the overall spacing and positioning of different sections of the website.

---

### 2. Padding

I learned the difference between **margin and padding**.

- `margin` → space **outside** the element
- `padding` → space **inside** the element

For example:

```css
button {
    padding: 10px 15px;
}
```

This creates space between the button's text and its edges.

---

### 3. Position

One of the most useful concepts I learned was CSS positioning.

I practiced:

```css
position: static;
position: relative;
position: absolute;
position: fixed;
```

For example:

```css
.container {
    position: relative;
}

.button {
    position: absolute;
    right: 0;
}
```

I learned that an absolutely positioned element can be positioned relative to a parent element when the parent has:

```css
position: relative;
```

This was particularly useful for positioning buttons, images, and other elements precisely.

---

### 4. `z-index`

I also learned how `z-index` controls the **stacking order of elements**.

For example:

```css
.popup {
    position: absolute;
    z-index: 10;
}
```

A higher `z-index` generally places an element above another element when they overlap.

This helped me understand how websites can have elements such as popups, overlays, buttons, and floating components appearing above other content.

---

### 5. Flexbox

I used Flexbox to arrange and align elements.

For example:

```css
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

I learned that:

- `justify-content` controls alignment along the **main axis**
- `align-items` controls alignment along the **cross axis**

For a normal row layout, this means:

```text
justify-content → horizontal
align-items     → vertical
```

This made it much easier to create navigation bars and align elements within containers.

---

### 6. Parent and Child Elements

Another important concept I practiced was the relationship between parent and child elements.

For example:

```html
<div class="chatbox-bg">
    <img class="chatbox-img">
</div>
```

Here:

```text
.chatbox-bg
     ↓
Parent
     ↓
.chatbox-img
     ↓
Child
```

I learned how properties such as Flexbox and positioning on the parent can be used to control the position of its children.

For example:

```css
.chatbox-bg {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

This allowed me to center the image inside the circular container.

## 🎨 Other CSS Concepts Practiced

During the project I also worked with:

### Colors

```css
background-color: #dda15e;
color: whitesmoke;
```

### Border Radius

```css
border-radius: 50%;
```

I used this to create circular elements.

### Box Shadow

```css
box-shadow: 1px 1px 5px #999;
```

This helped create depth and make elements visually stand out.

### Buttons

I styled buttons using properties such as:

```css
border: none;
padding: 10px 15px;
font-weight: 700;
cursor: pointer;
```

This helped me understand how basic HTML elements can be transformed into more polished UI components.

## 💡 Key Takeaway

The biggest thing I learned from this project is that **CSS is about understanding how elements interact with each other**.

Rather than memorizing individual properties, I learned to think about:

```text
Parent
  ↓
Layout
  ↓
Spacing
  ↓
Positioning
  ↓
Stacking
  ↓
Visual styling
```

This project gave me practical experience with CSS and helped me understand concepts that are important for building more complex websites and frontend applications.

## 🚀 Future Improvements

Some possible improvements for this project include:

- Make the website fully responsive for mobile devices
- Add JavaScript for interactive features
- Add a booking/reservation system
- Add animations and transitions
- Improve accessibility
- Add more coworking space sections
- Connect the frontend to a backend
- Deploy the website online

## 📚 Conclusion

This coworking space project was an important step in my journey of learning web development.

Instead of only learning CSS concepts theoretically, I applied them while building an actual website. This helped me understand concepts such as **margin, padding, positioning, Flexbox, `z-index`, alignment, and parent-child relationships** in a practical way.

The project also gave me a stronger foundation for moving forward into more advanced frontend technologies such as **JavaScript, React, and responsive web development**.
