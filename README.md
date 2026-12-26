# Sliding Login and Sign Up Form

A login and sign up card that slides between its two forms, built with only HTML and CSS. No JavaScript.

**[Live demo](https://binoy2003.github.io/Sliding-Login-and-Sign-Up-Form/)**

## Features

- Smooth sliding switch between Sign up and Login
- Animation done entirely in CSS
- Built-in browser validation for required fields and email format
- Gradient background, rounded card and button hover effect

## How it works

A hidden checkbox (`#chk`) stores which form is open. Both form titles are `<label>` elements linked to it, so clicking a title toggles the checkbox. The CSS `:checked` selector then slides the login panel up or down with `transform` and `transition`.

## Run it locally

```bash
git clone https://github.com/Binoy2003/Sliding-Login-and-Sign-Up-Form.git
cd Sliding-Login-and-Sign-Up-Form
```

Open `index.html` in your browser. There is nothing to install.

## Files

| File | Purpose |
|---|---|
| `index.html` | Form markup |
| `style.css` | Layout, colors and sliding animation |

## Note

This is a front-end design only. The forms are not connected to a backend, so no accounts are created or stored.
