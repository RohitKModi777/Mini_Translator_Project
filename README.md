# Language Translator App

A modern, responsive web application that translates text between multiple languages using the MyMemory Translation API. The app features a clean glassmorphism UI/UX with text-to-speech and clipboard functionality.

## Features

- **Multi-language Support**: Translate between numerous world languages.
- **Modern UI**: Attractive gradient background and glassmorphism design.
- **Responsive**: Works seamlessly on desktop and mobile devices.
- **Text-to-Speech**: Listen to the pronunciation of both original and translated text.
- **Copy to Clipboard**: Quickly copy text with a single click.

## How to Use

1.  **Select Languages**: Choose the source language (left) and target language (right) from the dropdown menus.
2.  **Enter Text**: Type or paste the text you want to translate into the left box.
3.  **Translate**: Click the **Translate** button. The translated text will appear in the right box.
4.  **Utilities**:
    - Click the **Speaker Icon** 🔊 to hear the text.
    - Click the **Copy Icon** 📋 to copy the text to your clipboard.

## Technical Details: Copy & Speak Functionality

The core utilities (Copy and Speak) are implemented in `script.js` using standard Web APIs.

### 1. Copy Functionality

The "Copy" feature uses the **Clipboard API**.

```javascript
// Selecting icons via DOM
const icons = document.querySelectorAll('img');

icons.forEach(icon => {
    icon.addEventListener("click", ({target}) => {
        // Check if the clicked icon has the class "copy"
        if(target.classList.contains("copy")) {
            if(target.id == "from") {
                // Copy text from the source textarea
                navigator.clipboard.writeText(fromText.value);
            } else {
                // Copy text from the target textarea
                navigator.clipboard.writeText(toText.value);
            }
        }
    });
});
```

*   **`navigator.clipboard.writeText(text)`**: This asynchronous method writes the specified text string to the system clipboard. It replaces the older `document.execCommand('copy')` method.

### 2. Text-to-Speech (Speak) Functionality

The "Speak" feature uses the **Web Speech API** (specifically, the `SpeechSynthesis` interface).

```javascript
// Inside the same event listener
else {
    let utterance;
    // Check if the speaker icon is for source or target
    if(target.id == "from") {
        // Create a new speech request for source text
        utterance = new SpeechSynthesisUtterance(fromText.value);
        // Set the language (e.g., 'en-US', 'hi-IN')
        utterance.lang = selectTag[0].value; 
    } else {
        // Create a new speech request for target text
        utterance = new SpeechSynthesisUtterance(toText.value);
        utterance.lang = selectTag[1].value;
    }
    // Speak the utterance
    speechSynthesis.speak(utterance);
}
```

*   **`SpeechSynthesisUtterance`**: Represents a speech request. It contains the content the speech service should read and information about how to read it (e.g., language, pitch, volume).
*   **`speechSynthesis.speak(utterance)`**: Adds the utterance to the utterance queue; it will be spoken when any other utterances pending before it have been spoken.
