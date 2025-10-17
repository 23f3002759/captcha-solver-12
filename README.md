# Captcha Solver Frontend
A simple and responsive frontend application designed to facilitate the solving of image-based captchas. This project provides a clean user interface for displaying captcha images and allowing users to input their solutions.

## Features

*   **Dynamic Image Loading:** Displays captcha images either from a URL provided in the query string (`?url=https://.../image.png`) or a default local image (`sample.png`).
*   **User Input Field:** A dedicated input field for entering the captcha solution.
*   **Solution Display:** Shows the entered solution upon submission.
*   **Responsive Design:** Built with Tailwind CSS, ensuring a good user experience across various device sizes.
*   **Single-file HTML:** Easy to deploy and use.

## Usage

To use this application, simply open the `index.html` file in your web browser.

**Default Image:**
If no `url` query parameter is provided, the application will display `sample.png`.
Example: `file:///path/to/your/project/index.html`

**Custom Captcha Image:**
You can specify a custom captcha image by appending a `url` query parameter to the URL in your browser's address bar.
Example: `file:///path/to/your/project/index.html?url=https://example.com/some-captcha-image.png`

Replace `https://example.com/some-captcha-image.png` with the actual URL of your captcha image.

## Local Attachments

This project uses `sample.png` as its default captcha image. Ensure this file is present in the same directory as `index.html` for the default functionality to work correctly.

## Technologies Used

*   HTML5
*   Tailwind CSS (via CDN)
*   JavaScript (vanilla)

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.