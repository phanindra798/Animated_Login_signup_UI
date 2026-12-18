# Animated Login & Signup UI

A login and sign-up card built with plain HTML, CSS and a few lines of JavaScript. No frameworks
and no build step.

## Features

- **Sliding forms.** The login and sign-up forms sit side by side, and the links under each form
  slide between them with a CSS transform.
- **Entrance animation.** The card slides up and scales in on load, and lifts slightly on hover.
- **Frosted card.** A purple gradient background with a blurred, semi-transparent card
  (`backdrop-filter`).
- **Input feedback.** Each field shows a Font Awesome icon, which highlights when the field has
  focus.
- **Button loading state.** Submitting shows a two-second loading animation, then a confirmation
  message.

This is a UI demo only. The forms are not connected to a backend, so nothing is sent or stored.

## Run it

Clone the repository and open `index.html` in a browser:

```sh
git clone https://github.com/phanindra798/Animated_Login_signup_UI.git
cd Animated_Login_signup_UI
```

The icons load from the Font Awesome CDN, so they need an internet connection.

## Files

| File | What it holds |
|---|---|
| `index.html` | Both forms and the script that switches between them |
| `style.css` | Layout, gradient, card styling and the animations |

## License

[MIT](LICENSE)
