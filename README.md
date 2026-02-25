# QR Code Generator

A simple Node.js command-line application that generates QR codes from URLs.

## Project Overview

This project allows users to input a URL via the command line and automatically generates a QR code image. The application stores both the generated QR code image and the original URL for future reference.

## Features

- **Interactive CLI Input**: Uses Inquirer.js to prompt users for URL input
- **QR Code Generation**: Generates QR codes from URLs using the qr-image library
- **Image Output**: Saves the QR code as a PNG image file
- **URL Storage**: Stores the input URL in a text file for reference

## Prerequisites

- Node.js (v12 or higher)
- npm

## Installation

1. Navigate to the project directory:
```bash
cd "QR Code Project"
```

2. Install dependencies:
```bash
npm install
```

## Dependencies

- **inquirer**: ^8.0.0+ - Command line interface for prompting user input
- **qr-image**: Latest version - QR code image generation library

## Usage

Run the application using Node.js:

```bash
node index.js
```

Or using npm (if package.json has a start script):

```bash
npm start
```

### Steps:
1. When prompted, enter a URL (e.g., `https://www.example.com`)
2. The application will generate a QR code image
3. The QR code will be saved as `qr_image.png` in the project directory
4. The URL will be saved in `Url.txt` for reference

## Output Files

- **qr_image.png**: The generated QR code image
- **Url.txt**: The URL that was converted to a QR code

## Project Structure

```
QR Code Project/
├── index.js       # Main application file
├── Url.txt        # Stores the input URL
└── README.md      # Project documentation
```

## Example

Input:
```
? Type your url: https://www.youtube.com/watch?v=tIV90xQ0k6A
```

Output:
```
The file has been saved!
```

This generates:
- `qr_image.png` - A QR code that links to the YouTube video
- `Url.txt` - Contains the URL: `https://www.youtube.com/watch?v=tIV90xQ0k6A`

## Technologies Used

- **Node.js**: JavaScript runtime
- **Inquirer.js**: Interactive CLI prompts
- **qr-image**: QR code generation
- **fs (File System)**: File I/O operations

## Error Handling

The application includes basic error handling for file operations. If an error occurs during file writing, it will be thrown and displayed in the console.

## Future Enhancements

- Add validation for URL format
- Allow users to customize output filename
- Support different image formats (JPEG, SVG, etc.)
- Add batch URL processing
- Web interface for QR code generation

## License

This is an educational project created during an internship.

## Author

Rahul Howale
